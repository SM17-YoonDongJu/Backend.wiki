# 리포트 생성(POST /reports)과 조회 구성 — 왜 이렇게 만들었나

> develop `20758d8` (2026-11-16) 기준

## 한눈에 보기

POST /reports는 저장만 하고 202로 끝나며, 분석 결과는 AI 워커가 DB에 직접 남긴다. Backend는 그 결과를 통보받지 않고, 리포트를 조회할 때마다 기록을 읽어 분석 상태를 판정한다. 이 판정은 목록·받은 제안·상세·폴링 API가 판정 객체 하나를 나눠 쓰도록 짰다.

<p align="center"><img src="images/report-pipeline/overview.png" width="90%" alt="리포트 한 건의 흐름: 저장 트랜잭션, 아웃박스 릴레이, SQS를 거쳐 AI 워커가 결과를 DB에 직접 기록하고, 조회 때 카드를 읽은 뒤 분석 상태를 판정해 응답한다"></p>
<p align="center"><sub>리포트 한 건의 흐름 · 생성 4단계, 조회 3단계</sub></p>

그림의 칸마다 아래 섹션에서 왜 그렇게 만들었는지 설명한다. 코드 위치는 develop `20758d8` 기준이다.

## POST /reports — 저장만 하고 202로 끝낸다

리포트 생성 요청은 사고 정보와 서류 목록을 한 트랜잭션에 저장하고, OCR 작업은 아웃박스 행으로만 남긴 채 202로 끝난다. OCR과 AI 분석은 수십 초에서 수 분이 걸려 요청 안에서 기다릴 수 없기 때문이다.

1. 입력 검증: 사고 유형·사고일이 없거나 서류가 20개를 넘으면 400이다. DB를 건드리기 전에 끝낸다(`ReportCommandService.java:99`, `:107`).
2. 청구 정보 저장: `user_claims`에 넣고, 진단·설명 같은 PII 컬럼은 저장할 때 암호화된다(`:118`).
3. 사건번호 발급: DB 시퀀스 `nextval`로 `yyyyMMdd-NNNNNN`을 만든다. 락이 없어 동시 요청이 서로 기다리지 않는다(`:127`, `CaseNoGenerator.java:37`).
4. 리포트 저장: 상태는 AWAITING\_INSPECTION이고 AI 초안 컬럼은 비어 있다(`:130`, `Report.java:161-170`).
5. 첨부 저장 뒤 OCR 작업 적재: 첨부 행을 먼저 모두 넣고, 그다음 아웃박스 행을 모두 넣는다. 같은 종류 INSERT를 몰아야 JDBC 배치로 묶인다(`:137`, `:150`).
6. 커밋하고 202: 응답에는 리포트 id와 상태만 담긴다(`ReportController.java:57-62`, `ReportCommandService.java:167`).

**이렇게 정한 이유**

- 202 응답: 분석 결과는 조회 쪽의 분석 상태로 확인한다(아래 '분석 상태 판정').
- 시퀀스 사건번호: 예전 당일 카운터는 행 락이 커밋까지 유지돼 같은 날 생성 요청을 한 줄로 세웠다. 시퀀스는 롤백된 번호가 비는 대신 동시 발급을 막지 않는다(`CaseNoGenerator.java` 클래스 주석).
- 검증 먼저: 잘못된 요청이 DB 쓰기와 락을 잡기 전에 끝나게 한다.
- 구간 계측: 사건번호 발급(`report.create.caseno`), 저장 호출(`report.create.persist`), 사건번호 발급부터 커밋까지(`report.create.lock_hold`)를 따로 잰다(`ReportCommandService.java:164-165`).

## 아웃박스 — 요청 때 바로 SQS로 보내지 않는다

OCR 작업 메시지는 요청 안에서 SQS로 보내지 않고, 리포트와 같은 트랜잭션에 아웃박스 행으로 저장한다. 별도 릴레이가 2초마다 그 행을 꺼내 보낸다. DB 저장과 SQS 발행은 서로 다른 시스템이라 한 번에 성공하거나 실패하게 만들 수 없기 때문이다.

**요청 안에서 바로 보내면 생기는 문제**

- 커밋 전에 보내면: 이후 롤백되면 AI가 DB에 없는 리포트를 처리한다.
- 커밋 후에 보내면: 그 사이 서버가 죽거나 SQS 호출이 실패하면 리포트는 영원히 처리 중으로 남고, 다시 보낼 기록도 없다.
- 응답 시간에 SQS 왕복이 섞인다(호출 타임아웃 5초).

<p align="center"><img src="images/report-pipeline/outbox-relay.png" width="90%" alt="아웃박스 릴레이: PENDING 행을 2초마다 5건씩 잠가 SQS로 발행하고, 실패하면 다음 폴링에서 다시 보내며 5회를 넘기면 FAILED로 멈춘다"></p>
<p align="center"><sub>아웃박스 릴레이 · 발행 성공, 재시도, 중단</sub></p>

릴레이는 2초마다 PENDING 행을 5건씩 잠가 보내고, 실패한 행은 다음 폴링에서 다시 보낸다. 5번을 넘기면 FAILED로 빼 두고 자동 재시도를 멈춘다.

**릴레이가 하는 일**

- 적재: `OcrJobOutboxPortImpl.java:39-43`는 아웃박스 테이블에 INSERT만 한다.
- 폴링: `OutboxRelay.java:91`이 이전 실행이 끝나고 2초 뒤 다시 돈다. 한 번에 PENDING 5건을 `FOR UPDATE SKIP LOCKED`로 잠가 가져온다(`OcrOutboxRepository.java:18-22`).
- 발행: 보내면 SENT로 바꾼다. 실패하면 시도 횟수를 올려 다음 폴링에서 다시 보내고, 5번을 넘기면 FAILED로 빼 둔다(`OutboxRelay.java:45`, `:103-113`).
- 중복과 재시도: 인스턴스가 여러 개여도 잠긴 행은 건너뛰어 같은 행을 동시에 보내지 않는다. 발행 중에 죽으면 잠금이 풀려 다음 폴링이 다시 보낸다. 그래서 같은 메시지가 두 번 갈 수 있고, 받는 AI 워커가 중복을 걸러야 한다(`OutboxRelay.java:24-26`).

**대가**

- 202 뒤 실제 발행까지 보통 2초 안쪽이고, 적체되면 길어진다(`outbox.relay.latency`).
- 2초에 5건이라 초당 약 2.5건이 상한이다. 그보다 빨리 만들면 PENDING이 쌓인다(`outbox_events{status="PENDING"}`).
- 보낼 게 없어도 2초마다 DB 조회가 나간다. 2초라는 값 자체의 근거는 코드에 적혀 있지 않다.

## AI 파이프라인이 결과를 남기는 곳

OCR과 리포트 생성은 Backend 밖의 AI 워커가 하고, 끝났다는 신호를 Backend에 보내지 않는다. 결과는 종류마다 다른 곳에 직접 기록되고, Backend는 조회할 때 그곳을 읽는다.

| 결과 | 기록되는 곳 | Backend가 읽는 방법 |
| --- | --- | --- |
| 분석 성공 | `reports`의 AI 초안 컬럼(`applicable_guarantees` 등). AI 워커가 SQL로 직접 갱신하고 Backend 엔티티에는 쓰기 경로가 없다(`K6ScenarioSeedWriter.java:333` 주석) | `Report.isAiDraftGenerated()`(`Report.java:243-245`) |
| 입력 차단·LLM 거절 | `reports.status = BLOCKED` | 상태 값 |
| OCR 품질 미달 | `reports.status = NEEDS_REUPLOAD`, 사유는 `ai.claim_readiness`, 문서는 `ai.ocr_results` | 상태 값 + 사유·문서 조회 |
| OCR 확정 실패 | `ai.ocr_job_failures`의 terminal 행 | `OcrJobFailureView`(`OcrJobFailureView.java:43-53`) |
| 리포트 생성 확정 실패 | `ai.report_job_failures`의 terminal 행 | `ReportJobFailureView`(`ReportJobFailureView.java:43-51`) |
| 일시 실패 | 같은 저널의 terminal이 아닌 행 | 읽지 않는다(처리 중으로 보임) |

Backend에는 이 결과를 받는 소비자가 없다(SQS·Kafka 리스너 0개). 그래서 목록·상세는 조회할 때마다 분석 상태를 판정하고, 실패 알림도 60초 간격 스윕이 저널을 읽어 보낸다(`ReportAnalysisFailureNotificationSweeper.java:132`, `ReportBlockedNotificationSweeper.java:63`, `ReportNeedsReuploadNotificationSweeper.java:68`). `ai` 스키마는 AI 팀 소유라 Backend는 SELECT 권한만 받아 읽는다.

## 분석 상태 판정 — 저장하지 않고 조회할 때마다 판정한다

분석 상태(PROCESSING·COMPLETED·FAILED·BLOCKED·NEEDS\_REUPLOAD)는 DB 컬럼이 아니다. 조회할 때마다 `ReportAnalysis.of`가 위 기록들로 판정하는 파생값이다(`ReportAnalysis.java:147-175`). 응답 카드에는 `analysis_state`·`analysis_failure_reason`·`analysis_failure_message`로 나간다.

<p align="center"><img src="images/report-pipeline/analysis-state-order.png" width="90%" alt="분석 상태 판정 순서: BLOCKED, NEEDS_REUPLOAD, AI 초안(COMPLETED), OCR 확정 실패(FAILED), 생성 확정 실패(FAILED) 순으로 보고 어디에도 걸리지 않으면 PROCESSING"></p>
<p align="center"><sub>분석 상태 판정 순서 · 조건 5개</sub></p>

상태 컬럼 두 가지를 먼저 보고, 그다음 AI 초안, 마지막으로 두 실패 저널을 본다. 어느 것에도 걸리지 않으면 PROCESSING이다.

**저장하지 않는 이유**

- 완료 신호가 오지 않아 저장할 시점이 없다.
- FAILED도 굳은 상태가 아니다. 워커가 회복하면 저널 행을 지워 같은 리포트가 COMPLETED로 바뀐다(`ReportAnalysis.java:50-52`).

**순서를 이렇게 정한 이유**

- 상태 컬럼(BLOCKED·NEEDS\_REUPLOAD)을 가장 먼저 본다. AI가 명시적으로 쓴 최신 신호이고, 품질 미달 리포트가 저널 기반 실패 알림과 중복되지 않게 한다(`:43-48`).
- AI 초안을 저널보다 먼저 본다. 실패 행이 지워지지 않고 남아도 성공한 리포트가 실패로 보이지 않게 한다(`:29-31`).
- OCR 실패를 생성 실패보다 먼저 본다. AI 쪽과 맞춘 계약이고, OCR 쪽이 실패 문서와 사유까지 특정하기 때문이다(`:40-41`).
- 판정은 리포트 단위다. 서류가 다 처리되지 않으면 리포트 생성이 시작되지 않아, 일부 서류만 성공한 상태는 의미가 없다(`:54-55`).

## GET /reports — 카드를 조회한 뒤 분석 상태를 한 번에 붙인다

목록은 카드 쿼리 2개로 페이지를 만든 뒤, 그 페이지에 나온 리포트들의 분석 상태를 별도 트랜잭션에서 한 번에 판정해 카드에 붙인다. 요청 하나에 쿼리 5개와 트랜잭션 4개가 쓰인다. 받은 제안 목록과 상세도 이 판정 경로를 그대로 쓴다(다음 섹션).

<p align="center"><img src="images/report-pipeline/get-reports-transactions.png" width="90%" alt="GET /reports 트랜잭션 구간: 바깥 조회 트랜잭션 ① 안에서 resolveAll ②를 열고, 그 안에서 저널 리더 ③을 열어 커넥션 3개가 겹친다"></p>
<p align="center"><sub>GET /reports 트랜잭션 구간 · 커넥션 ①②③</sub></p>

음영 구간에서는 ①을 쥔 채 ②를, ②를 쥔 채 ③을 잡고 있어 요청 하나가 커넥션 3개를 동시에 쓴다. ③은 저널마다 따로 잡았다가 바로 놓는다.

**흐름**

1. 바깥 조회 트랜잭션(`ReportQueryService.java:41`)에서 카드 쿼리와 count 쿼리를 보낸다(`ReportRepositoryImpl.java:210-235`). 목록은 제안 단위로 펼쳐져, 제안이 10개인 리포트는 카드가 10장이다.
2. `analyses`가 카드에서 리포트 id를 뽑아 `resolveAll`에 넘긴다(`ReportQueryService.java:94-119`).
3. `resolveAll`은 새 트랜잭션에서 중복을 지우고 리포트를 다시 읽는다. 카드 행에 AI 초안 컬럼이 없어서다(`ReportAnalysisResolver.java:135-144`).
4. 저널 2종을 대상 리포트 전체에 대해 `IN` 쿼리로 한 번씩 읽는다. 각각 또 다른 새 트랜잭션이다(`:150-151`, `TerminalFailureJournalReader.java:65-80`).
5. 리포트마다 맵에서 자기 몫을 꺼내 판정하고 맵으로 돌려준다. 이 단계는 DB를 쓰지 않는다(`ReportAnalysisResolver.java:155-164`).
6. 카드마다 판정 결과를 붙인다. 맵에 없는 리포트는 PROCESSING으로 나간다(`ReportCardListResponse.java:31-35`, `ReportResponseSupport.java:51-53`).

**이렇게 짠 이유**

- 카드 쿼리에 저널을 조인하지 않는다. 실패 문서가 N건이면 카드가 N장으로 복제되고, 다른 팀 스키마의 실패가 목록 쿼리 전체를 깨뜨린다.
- 일괄 조회 후 리포트 id별 맵으로 나눈다. 리포트마다 저널을 조회하는 N+1을 피해, 리포트가 10건이어도 저널 쿼리는 종류별 1번이다.
- 판정을 새 트랜잭션에서 한다. 같은 트랜잭션에서 저널 조회 실패를 잡으면 트랜잭션이 롤백 전용으로 표시돼 커밋할 때 목록 전체가 실패한다(`ReportQueryService.java:108-109`).
- 판정과 저널 조회를 별도 빈에 둔다. 같은 클래스 안의 호출은 Spring 프록시를 거치지 않아 `@Transactional`이 적용되지 않기 때문이다(`TerminalFailureJournalReader.java:29-32`, `ReportAnalysisResolver.java:38-39`).
- 판정을 리포트 id 묶음을 받는 메서드 하나로 뺐다. 받은 제안 목록과 상세(1건)도 같은 메서드를 쓰게 하려는 것이다(`ReportQueryService.java:66`, `:89`). 폴링만 따로 가는 이유는 아래 '이 구조를 쓸 수밖에 없었던 이유'에 있다.

## 조회 API들이 판정을 나눠 쓰는 구조

`ReportAnalysisResolver`를 쓰는 곳은 다섯 곳이고, 판정 규칙(`ReportAnalysis.of`)도 하나만 둔다. 내 리포트 목록·받은 제안 목록·상세는 `resolveAll`을 통째로 쓰고, 폴링과 재업로드 푸시는 같은 객체의 조각 조회만 골라 쓴다.

<p align="center"><img src="images/report-pipeline/resolver-sharing.png" width="90%" alt="ReportAnalysisResolver를 쓰는 다섯 곳: 내 리포트 목록·받은 제안 목록·상세는 resolveAll을 통째로, 폴링과 재업로드 푸시는 조각 조회만 쓴다"></p>
<p align="center"><sub>Resolver를 나눠 쓰는 다섯 곳 · resolveAll 3곳, 조각 조회 2곳</sub></p>

강조한 선이 `resolveAll`을 통째로 쓰는 경로다. 서비스가 바깥 트랜잭션 ①을 쥔 채 ②를 열고, 리더가 그 안에서 ③을 연다.

| 쓰는 곳 | 진입 | Resolver에서 쓰는 것 | 조회가 실패하면 |
| --- | --- | --- | --- |
| 내 리포트 목록 `GET /reports` | `ReportController.java:68-76` → `ReportQueryService.java:53-58` | `resolveAll`(페이지의 리포트 묶음) | 200. 못 읽은 저널에 기대는 FAILED만 PROCESSING으로 보인다 |
| 받은 제안 목록 `GET /me/received-proposals` | `ReportController.java:82-89` → `ReportQueryService.java:63-67` | `resolveAll`(페이지의 리포트 묶음) | 위와 같다 |
| 리포트 상세 `GET /reports/{id}` | `ReportController.java:94-100` → `ReportQueryService.java:75-91` | `resolveAll`(1건) | 위와 같다 |
| 분석 상태 폴링 `GET /reports/{id}/analysis-status` | `ReportController.java:108-114` → `ReportAnalysisStatusQueryService.java:78-99` | 생성 저널(엄격)·품질 미달 문서·재업로드 사유 조회. 판정은 서비스가 `ReportAnalysis.of`를 직접 부른다 | OCR 저널은 500. 생성 저널은 테이블이 없을 때만 PROCESSING으로 낮추고, 그 밖은 500 |
| 재업로드 푸시(NEEDS\_REUPLOAD 이벤트) | `ReportNotificationListener.java:126-160` | 재업로드 사유 조회만 | 사유 없이 일반 문구로 보낸다 |

`resolveAll`을 쓰는 세 API는 요청 하나가 커넥션을 최대 3개(①②③) 쥐고, 폴링은 바깥 트랜잭션에 리더 하나가 더해져 최대 2개다. 실패 알림 스윕은 Resolver를 거치지 않지만 같은 판정 규칙을 부르고(`ReportAnalysisFailureNotificationSweeper.java:263`), 같은 이름의 degrade 카운터를 함께 센다(`:129`).

## 이 구조를 쓸 수밖에 없었던 이유

세 가지 제약이 겹쳐 지금 모양이 됐다. 분석 상태는 저장할 수 없고, 판정 입력은 다른 팀 테이블에 흩어져 있으며, 서비스는 다른 서비스를 부를 수 없다.

1. **저장할 수 없어서, 상태를 보여 주는 API마다 다시 판정해야 한다.** AI 워커는 끝났다는 신호를 보내지 않고, FAILED도 워커가 회복하면 저널 행이 지워져 COMPLETED로 바뀐다(`ReportAnalysis.java:50-52`). API마다 판정을 따로 짜면 AI 쪽과 맞춘 판정 순서(`:40-41`)가 API마다 어긋날 수 있어, 규칙은 `ReportAnalysis.of` 한 곳에만 둔다. 재업로드 푸시도 조회 API와 같은 사유 조회를 써서 푸시 문구와 응답 문구가 어긋나지 않는다(`ReportAnalysisResolver.java:255-257`).
2. **판정 입력이 다른 팀 테이블 네 곳에 흩어져 있고, 저마다 따로 실패한다.** `ai.ocr_job_failures`·`ai.report_job_failures`·`ai.ocr_results`·`ai.claim_readiness`는 AI 쪽 마이그레이션과 GRANT 적용 시점이 환경마다 달라, 테이블이 없거나 못 읽을 수 있다. 실패를 낮추는(degrade) 방법과 그 횟수를 세는 카운터를 한 객체에 모아, 세 API가 같은 상황에서 같은 답을 내게 했다(`ReportAnalysisResolver.java:41-46`, `:167-196`).
3. **카드 쿼리에 붙일 수 없어서, 리포트 id 묶음으로 따로 판정한다.** 저널을 카드 쿼리에 조인하면 실패 문서 수만큼 카드 행이 복제된다(`ReportAnalysisResolver.java:108-111`). 그래서 페이지를 먼저 만들고 그 리포트 id 묶음을 넘기는 방식이 됐고, `resolveAll`이 id 묶음을 받으니 카드가 최대 100장인 목록 페이지와 1건뿐인 상세가 같은 메서드를 쓴다(`ReportQueryService.java:89`, `:94-96`).
4. **실패를 가두려면 새 트랜잭션이 필요하고, 새 트랜잭션은 별도 빈에서만 열린다.** PostgreSQL은 트랜잭션 안에서 문장 하나가 실패하면 그 뒤 문장을 모두 거부하고, Spring은 그 트랜잭션을 롤백 전용으로 표시해 커밋할 때 목록 전체가 실패한다(`TerminalFailureJournalReader.java:28-32`, `ReportAnalysisResolver.java:118-121`). 그래서 판정과 저널 조회를 `REQUIRES_NEW`로 여는데, 같은 클래스 안의 호출은 Spring 프록시를 거치지 않아 `@Transactional`이 적용되지 않는다. 어느 서비스가 부르든 이 격리가 걸리려면 판정이 별도 빈에 있어야 한다(`ReportAnalysisResolver.java:38-39`).
5. **서비스는 다른 서비스를 부를 수 없다.** `resolveAll`은 처음(2026-08-15, `23da35d`) `ReportAnalysisStatusQueryService` 안에 있었고, `ReportQueryService`가 그 서비스를 불렀다. 레이어 규칙이 이름이 Service로 끝나는 클래스에 대한 의존을 막고 공통 로직은 전용 협력 객체로 내리게 해서(`LayerArchitectureTest.java:34-51`), 2026-10-29 `109bddf`에서 `@Component`인 `ReportAnalysisResolver`로 떼어냈다.
6. **폴링은 같은 규칙을 쓰되 실패 정책이 달라야 한다.** 목록·상세는 저널을 못 읽어도 200으로 버티지만, 분석 상태만 내려주는 폴링이 그렇게 하면 실패를 모른 채 계속 "처리 중"이라고 답하게 된다(`ReportAnalysisStatusQueryService.java:62-72`). 그래서 폴링은 `resolveAll` 대신 조각 메서드를 골라 쓰고, 생성 저널은 테이블이 없을 때만 낮추는 별도 메서드로 읽는다(`ReportAnalysisResolver.java:205-215`). Resolver가 묶음 판정 말고 조각 메서드도 공개하는 이유다.

나눠 쓰는 대가로 커넥션 3개 중첩도 세 API가 함께 진다(아래 '비용과 알려진 한계').

## 실패 처리 — 목록은 무너지지 않게, 대신 실패가 가려진다

목록과 상세는 가용성을 우선해, 저널을 못 읽어도 200으로 응답한다. 그 대가로 그 저널에 기대는 FAILED가 PROCESSING으로 가려진다.

| 실패 | 잡는 곳 | 응답 |
| --- | --- | --- |
| 저널 하나를 못 읽거나 그 커넥션을 못 얻음 | `ReportAnalysisResolver.java:175`, `:192` | 200. 그 저널에 기대는 FAILED만 PROCESSING으로 보인다 |
| 품질 미달 문서나 재업로드 사유를 못 읽음 | 각 조회 메서드 안 | 200. 문서 특정과 사유별 문구만 빠진다 |
| `resolveAll` 안의 DB 오류(리포트 재조회 실패 등) | `ReportQueryService.java:114` | 200. 페이지 전체가 PROCESSING |
| `resolveAll`을 시작할 커넥션을 못 얻음 | 없음 | 500(`GlobalExceptionHandler.java:171`) |
| 바깥 조회 트랜잭션의 커넥션을 못 얻음 | 없음 | 500 |

가려진 실패는 응답에서 보이지 않아, 카운터 `analysis_journal_degraded_total{journal}`과 `analysis_reupload_reason_degraded_total{cause}`로만 드러난다(`ReportAnalysisResolver.java:41-46`). 폴링 API(`analysis-status`)는 반대로 OCR 저널을 못 읽으면 500을 낸다. 실패를 모르면서 "처리 중"이라고 답하지 않기 위해서다(`ReportAnalysisStatusQueryService.java` 메서드 주석).

## 비용과 알려진 한계

이 구조의 가장 큰 대가는 `resolveAll`을 쓰는 세 API(내 리포트 목록·받은 제안 목록·상세)의 요청 하나가 DB 커넥션을 최대 3개까지 동시에 점유한다는 점이다. 웹 FE는 분석 중인 리포트의 상세를 5초마다 다시 불러(Frontend `use-report-detail.ts:8`, `:19-20`), 이 폴링도 같은 경로를 탄다.

- 커넥션 중첩: 바깥 트랜잭션(①)을 쥔 채 `resolveAll`(②)을, ②를 쥔 채 저널 리더(③)를 연다. 새 트랜잭션은 바깥 커넥션을 풀에 돌려주지 않고 잠시 멈춰 둘 뿐이다(Spring 동작, `application.yml:31-35` 주석).
- 교착 가능성: 풀이 15개(`application.yml:36`)라 동시 요청이 8개를 넘으면 서로 다음 커넥션을 기다리는 교착이 가능하다. 30초 타임아웃(`:38`)으로만 풀리며, 2026-11-11 dev k6 부하 측정의 HikariCP 지표에서 `active=15, idle=0, waiting=206`으로 재현됐다.
- 판정에 안 쓰여도 저널은 매번 읽는다: AI 초안이 있는 리포트는 COMPLETED로 끝나지만, 저널 2종 조회와 그 커넥션 획득은 판정 전에 일괄로 일어난다(`ReportAnalysisResolver.java:150-151`).
- 리포트 재조회: 판정에 AI 초안 컬럼이 필요해 리포트를 엔티티로 다시 읽고, 그때 암호화된 `question`도 복호화된다(`Report.java:121-123`).
- 아웃박스 처리량: 초당 약 2.5건이 상한이라, 리포트 생성이 몰리면 OCR 시작이 그만큼 밀린다.
- 실패 알림 지연: 스윕이 60초 간격이라 확정 실패 알림은 최대 1분쯤 늦게 나간다.
- 관측 공백: 아웃박스 적체 게이지가 메트릭 수집 때마다 DB를 조회한다(`OutboxRelay.java:83`). 풀이 막히면 수집 자체가 실패해 하필 장애 구간의 지표가 빈다.

## 코드 위치 모음

경로는 `src/main/java/com/soma/backend/` 기준이고, 줄 번호는 develop `20758d8`(dev 배포본) 기준이다.

| 단계 | 위치 |
| --- | --- |
| 리포트 생성 진입 | `domain/report/controller/ReportController.java:57-63` |
| 생성 트랜잭션 | `domain/report/service/ReportCommandService.java:97-167` |
| 사건번호 시퀀스 | `domain/report/service/CaseNoGenerator.java:37`, `domain/report/repository/ReportRepository.java:62` |
| 아웃박스 적재 | `infra/sqs/OcrJobOutboxPortImpl.java:39-43` |
| 아웃박스 릴레이 | `infra/sqs/OutboxRelay.java:91-113`, `infra/outbox/OcrOutboxRepository.java:18-22` |
| 목록 진입 | `domain/report/controller/ReportController.java:68-76` |
| 목록 조회 서비스 | `domain/report/service/ReportQueryService.java:41`, `:53-58`, `:94-119` |
| 받은 제안 목록·상세 | `domain/report/controller/ReportController.java:82-100`, `domain/report/service/ReportQueryService.java:63-91` |
| 분석 상태 폴링 | `domain/report/controller/ReportController.java:108-114`, `domain/report/service/ReportAnalysisStatusQueryService.java:78-99` |
| 카드 쿼리 | `domain/report/repository/ReportRepositoryImpl.java:198-238` |
| 일괄 판정 | `domain/report/service/ReportAnalysisResolver.java:135-196` |
| 조각 조회(폴링·푸시용) | `domain/report/service/ReportAnalysisResolver.java:205-302` |
| 저널 리더 | `domain/report/service/TerminalFailureJournalReader.java:65-80` |
| 문서·사유 리더 | `domain/report/service/NeedsReuploadDocumentReader.java:39-40`, `domain/report/service/ClaimReadinessReader.java:60-61` |
| 저널 뷰 | `domain/report/entity/OcrJobFailureView.java:43-53`, `domain/report/entity/ReportJobFailureView.java:43-51` |
| 판정 규칙 | `domain/report/entity/ReportAnalysis.java:147-175` |
| 카드 응답 조립 | `domain/report/dto/ReportCardListResponse.java:31-35`, `:80-97`, `domain/report/dto/ReportResponseSupport.java:51-53` |
| 재업로드 푸시 | `domain/notification/service/ReportNotificationListener.java:126-160` |
| 커넥션 풀 설정 | `src/main/resources/application.yml:36-38` |
| 서비스 간 호출 금지 규칙 | `src/test/java/com/soma/backend/architecture/LayerArchitectureTest.java:34-51` |

## 관련 사례 기록

- [AI 워커가 남긴 상태를 소비하지 않아 리포트가 무음으로 멈춤](AI-워커가-남긴-상태를-소비하지-않아-리포트가-무음으로-멈춤): 분석 상태를 조회할 때마다 파생하게 된 계기
- [회원 탈퇴의 dual-write를 트랜잭셔널 아웃박스로 해결](회원-탈퇴의-dual-write를-트랜잭셔널-아웃박스로-해결): 같은 아웃박스 패턴을 회원 탈퇴에 쓴 기록
- [OCR 트리거 브로커를 Kafka에서 MSK를 거쳐 SQS로 전환](OCR-트리거-브로커를-Kafka에서-MSK를-거쳐-SQS로-전환): 아웃박스 발행 대상이 SQS가 된 경위
- [사건번호 발급 락 경합으로 처리량 붕괴](사건번호-발급-락-경합으로-처리량-붕괴): 당일 카운터를 DB 시퀀스로 바꾼 경위
- [HikariCP 풀 확대로는 풀리지 않은 RDS CPU 한계](HikariCP-풀-확대로는-풀리지-않은-RDS-CPU-한계): 커넥션 풀을 15개로 둔 근거
