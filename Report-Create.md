# 리포트 생성(POST /reports) 구성 — 왜 이렇게 만들었나

> develop `20758d8` (2026-11-16) 기준

## 한눈에 보기

POST /reports는 사고 정보와 서류를 저장하고 OCR 작업을 아웃박스 행으로만 남긴 채 202로 끝난다. 분석 결과는 AI 워커가 DB에 직접 남기며, 그 결과를 읽어 분석 상태를 판정하는 쪽(그림 아래쪽 줄)은 [리포트 조회 구성](Report-Read)에 정리했다.

<p align="center"><img src="images/report-create/overview.png" width="90%" alt="리포트 한 건의 흐름: 저장 트랜잭션, 아웃박스 릴레이, SQS를 거쳐 AI 워커가 결과를 DB에 직접 기록하고, 조회 때 카드를 읽은 뒤 분석 상태를 판정해 응답한다"></p>
<p align="center"><sub>리포트 한 건의 흐름 · 생성 4단계, 조회 3단계</sub></p>

코드 위치는 develop `20758d8` 기준이다.

## POST /reports — 저장만 하고 202로 끝낸다

리포트 생성 요청은 사고 정보와 서류 목록을 한 트랜잭션에 저장하고, OCR 작업은 아웃박스 행으로만 남긴 채 202로 끝난다. OCR과 AI 분석은 수십 초에서 수 분이 걸려 요청 안에서 기다릴 수 없기 때문이다.

1. 입력 검증: 사고 유형·사고일이 없거나 서류가 20개를 넘으면 400이다. DB를 건드리기 전에 끝낸다(`ReportCommandService.java:99`, `:107`).
2. 청구 정보 저장: `user_claims`에 넣고, 진단·설명 같은 PII 컬럼은 저장할 때 암호화된다(`:118`).
3. 사건번호 발급: DB 시퀀스 `nextval`로 `yyyyMMdd-NNNNNN`을 만든다. 락이 없어 동시 요청이 서로 기다리지 않는다(`:127`, `CaseNoGenerator.java:37`).
4. 리포트 저장: 상태는 AWAITING\_INSPECTION이고 AI 초안 컬럼은 비어 있다(`:130`, `Report.java:161-170`).
5. 첨부 저장 뒤 OCR 작업 적재: 첨부 행을 먼저 모두 넣고, 그다음 아웃박스 행을 모두 넣는다. 같은 종류 INSERT를 몰아야 JDBC 배치로 묶인다(`:137`, `:150`).
6. 커밋하고 202: 응답에는 리포트 id와 상태만 담긴다(`ReportController.java:57-62`, `ReportCommandService.java:167`).

**이렇게 정한 이유**

- 202 응답: 분석 결과는 조회 쪽의 분석 상태로 확인한다([리포트 조회 구성](Report-Read)의 '분석 상태 판정').
- 시퀀스 사건번호: 예전 당일 카운터는 행 락이 커밋까지 유지돼 같은 날 생성 요청을 한 줄로 세웠다. 시퀀스는 롤백된 번호가 비는 대신 동시 발급을 막지 않는다(`CaseNoGenerator.java` 클래스 주석).
- 검증 먼저: 잘못된 요청이 DB 쓰기와 락을 잡기 전에 끝나게 한다.
- 구간 계측: 사건번호 발급(`report.create.caseno`), 저장 호출(`report.create.persist`), 사건번호 발급부터 커밋까지(`report.create.lock_hold`)를 따로 잰다(`ReportCommandService.java:164-165`).

## 아웃박스 — 요청 때 바로 SQS로 보내지 않는다

OCR 작업 메시지는 요청 안에서 SQS로 보내지 않고, 리포트와 같은 트랜잭션에 아웃박스 행으로 저장한다. 별도 릴레이가 2초마다 그 행을 꺼내 보낸다. DB 저장과 SQS 발행은 서로 다른 시스템이라 한 번에 성공하거나 실패하게 만들 수 없기 때문이다.

**요청 안에서 바로 보내면 생기는 문제**

- 커밋 전에 보내면: 이후 롤백되면 AI가 DB에 없는 리포트를 처리한다.
- 커밋 후에 보내면: 그 사이 서버가 죽거나 SQS 호출이 실패하면 리포트는 영원히 처리 중으로 남고, 다시 보낼 기록도 없다.
- 응답 시간에 SQS 왕복이 섞인다(호출 타임아웃 5초).

<p align="center"><img src="images/report-create/outbox-relay.png" width="90%" alt="아웃박스 릴레이: PENDING 행을 2초마다 5건씩 잠가 SQS로 발행하고, 실패하면 다음 폴링에서 다시 보내며 5회를 넘기면 FAILED로 멈춘다"></p>
<p align="center"><sub>아웃박스 릴레이 · 발행 성공, 재시도, 중단</sub></p>

릴레이는 2초마다 PENDING 행을 5건씩 잠가 보내고, 실패한 행은 다음 폴링에서 다시 보낸다. 5번을 넘기면 FAILED로 빼 두고 자동 재시도를 멈춘다.

**릴레이가 하는 일**

- 적재: `OcrJobOutboxPortImpl.java:39-43`는 아웃박스 테이블에 INSERT만 한다.
- 폴링: `OutboxRelay.java:91`이 이전 실행이 끝나고 2초 뒤 다시 돈다. 한 번에 PENDING 5건을 `FOR UPDATE SKIP LOCKED`로 잠가 가져온다(`OcrOutboxRepository.java:18-22`).
- 발행: 보내면 SENT로 바꾼다. 실패하면 시도 횟수를 올려 다음 폴링에서 다시 보내고, 5번을 넘기면 FAILED로 빼 둔다(`OutboxRelay.java:45`, `:103-113`).
- 중복과 재시도: 인스턴스가 여러 개여도 잠긴 행은 건너뛰어 같은 행을 동시에 보내지 않는다. 발행 중에 죽으면 잠금이 풀려 다음 폴링이 다시 보낸다. 그래서 같은 메시지가 두 번 갈 수 있고, 받는 AI 워커가 중복을 걸러야 한다(`OutboxRelay.java:24-26`).

**대가**

- 202 뒤 실제 발행까지 보통 2초 안쪽이고, 적체되면 길어진다(`outbox.relay.latency`).
- 2초에 5건이라 초당 약 2.5건이 상한이다. 그보다 빨리 만들면 PENDING이 쌓이고, 그만큼 OCR 시작이 밀린다(`outbox_events{status="PENDING"}`).
- 보낼 게 없어도 2초마다 DB 조회가 나간다. 2초라는 값 자체의 근거는 코드에 적혀 있지 않다.

## 코드 위치 모음

경로는 `src/main/java/com/soma/backend/` 기준이고, 줄 번호는 develop `20758d8`(dev 배포본) 기준이다.

| 단계 | 위치 |
| --- | --- |
| 리포트 생성 진입 | `domain/report/controller/ReportController.java:57-63` |
| 생성 트랜잭션 | `domain/report/service/ReportCommandService.java:97-167` |
| 사건번호 시퀀스 | `domain/report/service/CaseNoGenerator.java:37`, `domain/report/repository/ReportRepository.java:62` |
| 아웃박스 적재 | `infra/sqs/OcrJobOutboxPortImpl.java:39-43` |
| 아웃박스 릴레이 | `infra/sqs/OutboxRelay.java:91-113`, `infra/outbox/OcrOutboxRepository.java:18-22` |

## 관련 사례 기록

- [회원 탈퇴의 dual-write를 트랜잭셔널 아웃박스로 해결](회원-탈퇴의-dual-write를-트랜잭셔널-아웃박스로-해결): 같은 아웃박스 패턴을 회원 탈퇴에 쓴 기록
- [OCR 트리거 브로커를 Kafka에서 MSK를 거쳐 SQS로 전환](OCR-트리거-브로커를-Kafka에서-MSK를-거쳐-SQS로-전환): 아웃박스 발행 대상이 SQS가 된 경위
- [사건번호 발급 락 경합으로 처리량 붕괴](사건번호-발급-락-경합으로-처리량-붕괴): 당일 카운터를 DB 시퀀스로 바꾼 경위
