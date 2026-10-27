# AI 워커가 남긴 상태를 소비하지 않아 리포트가 무음으로 멈춤

| 기간 | 2026-08-15 ~ 08-16 (KST) |
|---|---|
| 상태 | 해결 (develop 반영. prod 반영은 9절 참고) |
| 유형 | 버그 (무음 실패) |
| 근거 | PR #247 · #248 · 이슈 #250 · PR #251 · Flyway V41~V43 · 관련 PR #249 (V43 번호 충돌) |
| 영향 | OCR 확정 실패, 입력 가드레일 차단, OCR 품질 미달인 리포트의 사용자가 "처리 중" 화면만 보며 무기한 기다렸다. 알림도 없었다. 해당 리포트 건수와 기간은 기록 없음 |

> 세 문장 요약: AI 워커는 분석 실패를 자기 실패 저널(`ai.ocr_job_failures`)에 남기거나 `reports.status`를 `BLOCKED`·`NEEDS_REUPLOAD`로 직접 바꿨지만, 백엔드는 그 신호를 읽지 않아 리포트가 이전 상태에 조용히 멈춰 있었다. 원인은 비동기 파이프라인의 실패 경로가 백엔드 계약에 들어 있지 않았다는 것이고, `reports.status`에는 DB 제약이 없어 백엔드가 모르는 값이 들어오면 오히려 조회가 500으로 깨질 수 있었다. 분석 상태를 매 조회마다 파생해 `GET /reports/{reportId}/analysis-status`와 목록·상세에 노출하고, 상태별 스윕 스케줄러가 리포트당 한 번 인앱 알림과 FCM 푸시를 보내도록 했다.

|  | 전 | 후 |
|---|---|---|
| 사용자가 볼 수 있는 분석 상태 | 사실상 처리 중뿐 (실패 신호 미소비) | 5가지: `PROCESSING` · `COMPLETED` · `FAILED` · `BLOCKED` · `NEEDS_REUPLOAD` |
| 실패·차단·재업로드 알림 | 없음 | 리포트당 1회. 스윕 기본 간격 60초, 배치 100건 |
| `reports.status`에 `BLOCKED`·`NEEDS_REUPLOAD`가 들어올 때 | Java enum에 없어 `Enum.valueOf` 실패 위험 (목록·상세 500) | enum에 종료 상태로 정의 |
| 저널 조회가 실패할 때 `BLOCKED`·`NEEDS_REUPLOAD` 표시 | PR #251 첫 커밋: `PROCESSING`으로 묻힘 | 유지됨. `FAILED`만 `PROCESSING`으로 낮아짐 |

## 1. 증상과 영향

- 리포트 생성(`POST /reports`)은 202로 끝나고 분석은 AI 워커가 비동기로 한다. 분석이 실패하면 워커는 두 가지 흔적을 남겼다.
  - OCR·AI 확정 실패: AI 소유 스키마의 실패 저널 `ai.ocr_job_failures`에 기록. 백엔드는 이 테이블을 읽지 않았다(PR #247).
  - 입력 가드레일 차단: 워커가 원시 SQL로 `reports.status = 'BLOCKED'`. 가드레일이 OCR 이전에 막으므로 저널에는 흔적이 없다.
  - OCR 품질 미달(신뢰도 낮음 + 이름·도메인 정보 미검출, 흐린 사진 등): 워커가 리포트 생성을 건너뛰고 `core.reports`에는 아무것도 갱신하지 않았다. 리포트는 주로 `AWAITING_INSPECTION`에 무기한 머물렀다(#250). 워커 쪽은 이 경우에도 `NEEDS_REUPLOAD`를 쓰는 변경을 준비하고 있었다.
- 사용자는 계속 처리 중 화면만 봤고, 앱을 닫은 사용자에게는 아무 알림도 가지 않았다.
- 숨은 위험도 있었다. `BLOCKED`는 백엔드 `ReportStatus` enum에 없었다. 워커가 실제로 그 값을 쓰면 Hibernate가 enum 변환에 실패해 해당 사용자의 리포트 목록·상세 전체가 500이 될 수 있었다(PR #247). 실제 500 발생 기록은 없다.
- 영향받은 리포트 수와 무음 정지가 시작된 시점은 기록 없음.

## 2. 타임라인

| 일시 (KST) | 사건 |
|---|---|
| 08-15 01:23 ~ 01:27 | PR #247 작성·머지. 분석 상태 노출, `ReportStatus.BLOCKED`, 실패·차단 스윕러 2종, V41·V42, HikariCP 풀 10→15 |
| 08-15 11:48 | PR #248 머지. 문서 스키마 snake_case 정정과 함께 리포트 생성 응답의 `status` 매핑 통일 |
| 08-16 12:34 | 이슈 #250 등록. 워커 측이 OCR 품질 미달 무음 정지를 신고, `BLOCKED`와 같은 방식으로 해결하기로 함 |
| 08-16 12:40 | PR #251 작성 (`NEEDS_REUPLOAD`, V43, 스윕러 3번째) |
| 08-16 12:44 | 코드 리뷰 봇 지적: 저널 조회가 실패하면 목록·상세가 `NEEDS_REUPLOAD`까지 `PROCESSING`으로 낮춰 무음 정지를 다시 만든다. 같은 리뷰에서 V43이 열린 PR #249와 번호가 겹친다는 지적 |
| 08-16 13:02 | 수정 커밋 `9a94476`. 저널 조회를 별도 Bean(`TerminalFailureJournalReader`)의 `REQUIRES_NEW`로 격리 |
| 08-16 14:36 | `e8f45a2`. 청구 단위 판정으로 걸린 `NEEDS_REUPLOAD`는 저널로 문서를 특정해 안내 |
| 08-16 15:58 | PR #251 머지 |
| 09-02 | PR #249가 마이그레이션을 `V44__chatroom_report_review_unique.sql`로 재번호해 머지 |

## 3. 측정과 가설

### 가설 1: 분석 상태는 저장하지 말고 조회 때마다 파생해야 한다 (채택)

- **질문**: 실패 상태를 백엔드 컬럼에 복사해 둘까, 매번 계산할까.
- **판단 근거**: 워커는 실패에서 회복하면 저널 행을 지운다. 상태를 저장해 두면 그 회복을 놓친다(레포 문서 "API 설계 노트").
- **결과**: `ReportAnalysis.of(report, failures)`가 `reports`와 저널로 매번 판정한다. 우선순위는 `BLOCKED` > `NEEDS_REUPLOAD` > AI 초안 있음(`COMPLETED`) > 확정 실패(`FAILED`) > `PROCESSING`. `NEEDS_REUPLOAD`를 초안 검사보다 앞에 둔 것은 "초안이 있는데 재업로드가 필요하다"는 모순 노출과, 저널 기반 실패 스윕과의 중복 알림을 같은 순서 하나로 막기 위해서다(PR #251).
- 대표 실패 사유가 여러 개면 우선순위로 하나를 고른다. 재업로드로 해결되는 사유는 가장 낮게 두어, 소용없는 재업로드를 권하지 않는다. 테스트: 마스킹 잔류와 파일 손상이 섞이면 대표 사유는 마스킹 잔류, 재업로드 안내 없음(PR #247).

### 가설 2: 남의 팀 스키마 조회가 실패해도 목록·상세는 살아야 한다 (맞음, 그러나 첫 구현이 틀림)

- **질문**: `ai.ocr_job_failures`에 대한 GRANT가 아직 없거나 테이블이 없으면 어떻게 되나.
- **예측**: 호출자 트랜잭션 안에서 그 예외를 잡기만 하면, Hibernate가 세션을 rollback-only로 표시해 커밋 시점에 `UnexpectedRollbackException`이 터진다. 즉 degrade가 무의미해지고 목록·상세가 통째로 500이 된다.
- **실험 1 (PR #247)**: 분석 판정 전체(`resolveAll`)를 별도 서비스의 `REQUIRES_NEW` 트랜잭션으로 떼고, 호출자가 예외를 잡아 `PROCESSING`으로 낮췄다.
  - 결과: 저널 조회가 실패해도 목록·상세는 200 + `PROCESSING`, 전용 엔드포인트만 500. 예측대로 동작했다.
  - 대가: 요청 하나가 커넥션을 두 개 잡을 수 있어 HikariCP 풀을 10에서 15로 늘렸다.
- **실험 2 (PR #251 첫 커밋)**: 같은 구조에 `NEEDS_REUPLOAD`를 얹었다.
  - 결과: 틀렸다. 저널 조회가 실패하면 판정 전체가 버려지므로, 저널이 전혀 필요 없는 `BLOCKED`·`NEEDS_REUPLOAD`까지 `PROCESSING`으로 묻혔다. degrade 상황에서 이번 기능이 없애려던 무음 정지가 그대로 재현됐다. 테스트(`AnalysisStatusDegradeIntegrationTest`)도 그 동작을 고정하고 있었다. 리뷰 지적으로 발견했다.
- **실험 3 (수정 과정)**: 저널 조회만 따로 격리하려다 두 번 실패했다(팀 개발 규칙 문서 변경 이력 2026-08-16).
  - 같은 클래스 안 메서드에 `REQUIRES_NEW`를 붙여 `this`로 호출했더니 새 트랜잭션이 열리지 않았다. Spring AOP 프록시는 외부에서 들어오는 호출만 가로채므로 자가 호출(self-invocation)에는 `@Transactional`이 적용되지 않는다.
  - 격리된 메서드 안에서 try/catch로 예외를 삼켰더니 커밋이 실패했다. PostgreSQL은 트랜잭션 안에서 문장 하나가 실패하면 롤백 전까지 이후 모든 문장을 "current transaction is aborted"로 거부한다. Spring은 메서드가 정상 종료했다고 보고 커밋하려 들지만 세션은 이미 aborted 상태다.
- **결과**: 저널 조회를 별도 Bean `TerminalFailureJournalReader`의 `REQUIRES_NEW`로 옮기고, 예외는 그 안에서 삼키지 않고 던지게 했다. 호출자는 호출이 끝난 뒤 자기 트랜잭션 쪽에서 `DataAccessException`을 잡아 빈 실패 목록으로 진행한다. 실패한 트랜잭션은 이미 롤백까지 끝난 별개 트랜잭션이라 호출자 트랜잭션은 오염되지 않는다.

```java
private Map<UUID, List<OcrJobFailureView>> terminalFailuresOrEmpty(List<UUID> targets) {
  try {
    return terminalFailureJournalReader.findTerminalFailures(targets); // 별도 Bean, REQUIRES_NEW
  } catch (DataAccessException ex) {
    log.warn("확정 실패 저널 조회 실패 — FAILED 판정만 PROCESSING으로 degrade한다 ...");
    return Map.of(); // BLOCKED·NEEDS_REUPLOAD는 reports.status만으로 판정된다
  }
}
```

### 가설 3: 알림은 조회 시점이 아니라 스윕으로 보내야 한다 (채택)

- 조회할 때 알림을 끼워 넣으면 앱을 닫아 둔 사용자는 알 수 없다. 그래서 상태별 스케줄러 3종이 대상을 찾아 인앱 알림과 FCM 푸시를 보낸다. 리포트마다 `*_notified_at` 컬럼을 단방향 가드(null → 시각)로 둬 한 번만 보낸다.
- 테스트: 스윕을 연속 실행해도 리포트당 알림 1건, 저널에 확정 실패 행이 공존해도 `NEEDS_REUPLOAD`는 실패 알림과 중복되지 않는다(PR #247, #251).

## 4. 원인

- **근본 원인**: 비동기 분석 파이프라인의 실패 경로가 백엔드와의 계약에 들어 있지 않았다. 워커는 실패를 자기 스키마나 `reports.status`에 남겼지만, 백엔드에는 그 신호를 읽어 사용자에게 전달하는 소비자가 없었다.
- **겹친 약점**: `reports.status`는 `varchar(30)`이고 CHECK 제약도 PostgreSQL enum도 없다. 허용 값은 Java `ReportStatus`에서만 정해진다. 그래서 워커가 새 값을 쓰는 것을 DB는 막지 않고, 백엔드는 모르는 값을 만나면 조회 단계에서 깨진다(PR #251).
- **트리거**: 워커가 OCR 실패 저널을 기록하기 시작한 것(PR #247 개요), 그리고 OCR 품질 게이트를 도입하면서 생성을 건너뛰게 된 것(#250).

## 5. 검토한 선택지

결정 요인: (1) 사용자가 멈춘 리포트를 알아야 한다, (2) 남의 팀 스키마 장애가 백엔드 주요 화면을 깨뜨리지 않는다, (3) 크로스팀 경계(권한)를 넓히지 않는다, (4) 알림은 한 번만 보낸다.

| 선택지 | 장점 | 단점 | 채택 |
|---|---|---|---|
| 분석 상태를 백엔드 컬럼에 저장 | 조회가 단순 | 워커가 저널 행을 지워 회복해도 반영되지 않음 | 아니오 |
| 조회 때마다 파생 | 회복을 그대로 반영 | 조회마다 저널 배치 조회가 붙음. 카드 쿼리에 조인하지 않고 배치 조회로 붙여 행 복제를 피함 | 예 |
| `ai.ocr_job_failures`를 `@Table` 엔티티로 매핑 | 일반적 | GRANT가 없으면 기동·검증에 묶임 | 아니오. `@Subselect` 읽기 전용 엔티티로 매핑해 권한 없이도 부팅 가능 |
| `NEEDS_REUPLOAD`를 기존 `BLOCKED` 스윕러에 합침 | 클래스 하나 | 조회가 파생 쿼리라 가드 컬럼명이 메서드 이름에 박혀 있어 파라미터화가 안 됨 | 아니오. 별도 스윕러 |
| 문서 단위 상세를 `ai.ocr_results`로 조회 | 어느 문서가 문제인지 안내 | `core.ocr_results`라는 같은 이름 테이블이 이미 있어 스키마를 빼먹으면 엉뚱한 테이블을 읽음. GRANT도 미검증 | 보류. 저널에 흔적이 남는 청구 단위 경우만 저널로 문서 특정(`e8f45a2`) |
| 스윕러에 `@Version`·행 잠금 추가 (리뷰 지적) | 다중 인스턴스 동시 실행 대비 | 현재 배포가 단일 인스턴스 | 이번 범위에서 반영하지 않음 |
| 새 상태값을 DB CHECK 제약으로 강제 | DB가 값 목록을 지킴 | 워커가 새 값을 쓸 때마다 양쪽 마이그레이션 조율 필요. PR에서 검토한 기록 없음 | 아니오 (배포 순서 규칙으로 대신) |

배포 순서 규칙: 새 상태값은 **백엔드가 먼저** 배포한다. 역순이면 워커가 쓴 값을 백엔드가 모르는 상태가 돼 리포트 목록·상세 전체가 500이 된다. PR #251 시점에 워커 측이 `NEEDS_REUPLOAD` 쓰기를 프로덕션에 아직 배포하지 않았음을 확인했다.

## 6. 조치

| PR | 내용 |
|---|---|
| #247 | `GET /reports/{reportId}/analysis-status`(소유자 전용, 실패 문서 파일명이 실리는 유일한 응답), 목록·상세에 평면 3필드(`analysis_state`, `analysis_failure_reason`, `analysis_failure_message`) |
| #247 | `OcrJobFailureView`(`@Subselect`), `ReportAnalysis`·`AnalysisState`·`AnalysisFailureReason` 값 객체, `ReportStatus.BLOCKED` |
| #247 | `AnalysisFailureNotificationSweeper`·`BlockedReportNotificationSweeper`, V41 `analysis_failure_notified_at`·V42 `blocked_notified_at` (`reports` 컬럼 추가만, `ai` 스키마는 건드리지 않음) |
| #247 | HikariCP `maximum-pool-size` 10 → 15 (`REQUIRES_NEW`가 커넥션을 하나 더 잡음) |
| #248 | 리포트 생성 응답 `status`를 목록·상세와 같은 고객용 매핑으로 통일 |
| #251 | `ReportStatus.NEEDS_REUPLOAD`, `AnalysisState` 5번째 값, `NeedsReuploadNotificationSweeper`, V43 `needs_reupload_notified_at`, 알림 타입 `REPORT_NEEDS_REUPLOAD` |
| #251 | 저널 조회 조건에서 `BLOCKED`·`NEEDS_REUPLOAD` 제외. 통지되지 않는 행이 배치 슬롯을 차지해 진짜 실패 통지가 밀리는 것을 막음 |
| #251 (`9a94476`) | `TerminalFailureJournalReader`로 저널 조회만 격리, `FAILED`만 degrade |
| #251 (`e8f45a2`) | 청구 단위 `NEEDS_REUPLOAD`는 저널로 문서를 특정해 "업로드하신 [문서명]" 문구로 안내, 특정 못 하면 일반 문구 |
| #249 | V43 충돌로 자기 마이그레이션을 V44로 재번호 (먼저 머지된 #251의 번호 유지) |

알림 타입 이름은 워커 측 제안 원문(`NEEDS_REUPLOAD`)에서 형제 값(`ANALYSIS_FAILED`, `REPORT_BLOCKED`)과 맞춰 `REPORT_NEEDS_REUPLOAD`로 배포 전에 바꿨다. `reports.status`에 저장되는 문자열은 그대로 `NEEDS_REUPLOAD`다.

## 7. 검증

| 검증 | 결과 | 출처 |
|---|---|---|
| 혼합 실패 사유의 대표 사유 | 마스킹 잔류로 고정, 재업로드 안내 없음 | PR #247 |
| 저널 조회 실패 시 | 목록·상세 200, 전용 엔드포인트 500 (#247). #251 이후 `BLOCKED`·`NEEDS_REUPLOAD`는 유지, `FAILED`만 `PROCESSING` | PR #247, `9a94476` |
| 스윕 연속 실행 | 리포트당 알림 1건 | PR #247, #251 |
| AI 초안이 있어도 `NEEDS_REUPLOAD` 우선 | 통과 | PR #251 |
| 저널 확정 실패 행 공존 시 중복 알림 | 없음 (`isFailed()` false 고정) | PR #251 |
| `NEEDS_REUPLOAD`에서 검수 착수·채택·미채택·재채택 전이 | 전부 차단 | PR #251 |
| 전체 테스트 | 통과. 기존 무관 실패 1건(`NativeTraceIdInStructuredLogTest`) 제외 | PR #247, #251 |

운영에서 실제로 멈춘 리포트가 알림을 받았는지, 알림까지 걸린 시간은 측정하지 않음. 2026-10-27 기준 이 변경들은 develop에만 있고 `main`(마지막 태그 `v1.0.1`, 2026-08-08)에는 들어가지 않았다. prod 반영 후 스윕러 로그·알림 발송 건수로 확인할 계획이다.

## 8. 회고

**잘된 점**
- `BLOCKED`(#247)에서 만든 구조(파생 판정 + 상태별 스윕 + 통지 시각 가드)를 `NEEDS_REUPLOAD`(#251)에 거의 그대로 재사용해 하루 안에 끝냈다.
- `reports.status`에 DB 제약이 없다는 사실을 확인하고, 마이그레이션이 아니라 배포 순서가 진짜 전제 조건이라는 것을 PR에 명시해 크로스팀으로 맞췄다.
- 다른 팀 스키마는 `@Subselect`와 `REQUIRES_NEW`로 묶어, 권한이 아직 없어도 백엔드 주요 화면이 깨지지 않게 했다.

**아쉬운 점**
- 첫 구현은 degrade를 "판정 전체 버리기"로 만들어 기능의 목적을 스스로 무너뜨렸고, 테스트가 그 동작을 맞다고 고정하고 있었다. 리뷰가 잡기 전까지 몰랐다.
- 트랜잭션 격리를 고치며 자가 호출과 aborted 트랜잭션이라는 두 함정에 차례로 걸렸다. Spring 프록시와 PostgreSQL 트랜잭션 의미를 미리 알았다면 한 번에 끝났을 일이다.
- 마이그레이션 번호를 develop 기준으로만 잡아 열린 PR과 V43이 겹쳤다.
- 무음 정지로 실제로 몇 건의 리포트가 멈췄는지 남기지 않았다.

**운이 좋았던 점**
- 워커 측이 `NEEDS_REUPLOAD` 쓰기를 아직 프로덕션에 배포하지 않아, 백엔드가 먼저 나가는 순서를 지킬 수 있었다.
- V43 충돌은 둘 중 하나가 아직 열린 PR일 때 리뷰에서 드러났다. 둘 다 머지된 뒤였다면 버전 중복으로 기동이 실패했을 것이다.

**다음에 한다면**
- 비동기 작업을 설계할 때 실패 경로(어디에 남기고, 누가 읽고, 사용자에게 어떻게 알리나)를 성공 경로와 같은 계약으로 정한다.
- degrade 테스트는 "무엇이 살아남아야 하는가"를 단언한다.
- 새 마이그레이션 번호는 열린 PR의 파일명까지 보고 잡는다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| prod 배포 시 순서 보장: 백엔드(V41~V43 포함) 먼저, 워커의 `NEEDS_REUPLOAD` 쓰기는 그 뒤 | 예방 | 진행 중 (`main` 미반영) | #250 |
| `ai.ocr_job_failures` SELECT 권한이 prod에도 적용됐는지 확인 | 완화 | 기록 없음 | PR #247 참고 |
| 문서 단위 상세(`ai.ocr_results` 연동). `failed_documents`는 청구 단위 경우 외에는 빈 배열 | 개선 | 미착수 | 이슈 없음 |
| 다중 인스턴스 전환 시 스윕러 동시 실행 대비(`@Version`·행 잠금) | 예방 | 보류 (단일 인스턴스 전제) | 이슈 없음 |
| 마이그레이션 버전 중복을 작성 시점에 막는 자동 검사. 로컬에 이미 있는 번호만 검사하므로 열린 PR끼리의 충돌은 여전히 사람이 확인해야 한다 | 예방 | 부분 완료 (PR #299) | — |

## 참고

- PR #247, #248, #249, #251 / 이슈 #250
- 커밋 `23da35d`, `eaf733f`, `9a94476`, `e8f45a2`
- `src/main/resources/db/migration/V41__reports_analysis_failure_notified_at.sql`, `V42__reports_blocked_notified_at.sql`, `V43__reports_needs_reupload_notified_at.sql`
- 레포 문서 "API 설계 노트"(분석 처리 상태 노출), "비동기와 아웃박스"(알림 스윕, 배포 순서), "데이터베이스와 마이그레이션"(번호 충돌 규칙)
- 관련 위키: [결정 로그](Decision-Log), [트러블슈팅 색인](Troubleshooting-Index), [스키마 미지정 마이그레이션이 배포를 깨뜨려 core 스키마로 통일](스키마-미지정-마이그레이션이-배포를-깨뜨려-core-스키마로-통일)
