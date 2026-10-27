# 스키마 미지정 마이그레이션이 배포를 깨뜨려 core 스키마로 통일

| 기간 | 2026-08-11 ~ 08-13 (자동 검사 추가는 09-10) |
|---|---|
| 상태 | 해결 (prod `public` 권한 회수 #245, CI 검사 #242는 진행 중) |
| 유형 | 장애 · 전환 |
| 근거 | 이슈 #221 · #223 · #242 · #243 · #244 · #245 · PR #222 · #224 · #227 · #238 · #246 · #299 |
| 영향 | dev 앱이 크래시루프에 빠져 배포가 멈췄다(PR 머지 시각 기준 약 1시간). prod는 영향 없음. 잠재 영향: 레포 마이그레이션만으로는 새 환경을 세울 수 없었다 |

> 세 문장 요약: PII 암호화용 `V33`이 스키마를 적지 않은 `CREATE TABLE`이라 `public`에 만들려다 `public` `CREATE` 권한이 없는 dev에서 배포가 실패했다. 수습하며 더 파 보니 진짜 약점은 권한이 아니라 "마이그레이션은 `public`에 만들고 앱은 `core`에서 찾는다"는 스키마 배치 어긋남이었고, 앱이 동작하는 이유가 레포 밖의 DB 롤 `search_path` 설정 하나에 걸려 있었다. `V35`로 급한 불을 끈 뒤 `V40`으로 잔여 테이블을 `core`로 모으고 JDBC URL에 `currentSchema=core,public`을 고정해, 빈 DB에서도 레포만으로 앱이 뜨게 만들었다.

|  | 전 | 후 |
|---|---|---|
| 빈 DB + 레포 마이그레이션만으로 앱 기동 | 실패, 3회 중 3회 (`Schema validation: missing table [adjuster_application_documents]`) | 성공, 최종 배치 `core` 28 / `public` 1 (#246) |
| 앱이 `core`를 찾는 근거 | DB 롤의 `search_path` (레포 밖 상태) | JDBC URL `currentSchema=core,public` (레포 안) |
| `search_path`에서 `core`를 뺀 롤로 `EncryptionKeyStore` SQL 실행 | `relation "encryption_keys" does not exist` (#243) | URL로 고정되어 롤 설정과 무관 (#246) |
| 환경 간 `public` `CREATE` 권한 (`has_schema_privilege`) | dev `f` / prod `t` | 변경 없음 (#245 진행 중) |

## 1. 증상과 영향

- 2026-08-11 PII 컬럼 암호화(#221, PR #222)가 develop에 머지된 뒤 dev 앱이 기동하지 않았다. `V33`(키 메타 테이블 `encryption_keys` 생성)이 `permission denied for schema public`으로 실패했고, Flyway가 롤백하면서 Spring 컨텍스트 부트스트랩 자체가 깨져 크래시루프에 빠졌다(#223).
- 영향 범위는 dev였다. prod는 당시 V32였고 이 변경이 들어간 릴리즈가 나가지 않았다(#245 댓글: "prod은 아직 V32").
- 지속 시간: PR #222 머지(08-11 23:57 KST)부터 수정 PR #224 머지(08-12 00:54 KST)까지 약 1시간이다. 수정 후 dev가 실제로 복구된 시각은 기록 없음.
- 수습 이후 조사에서 잠재 영향이 더 컸다는 것이 드러났다. 레포 마이그레이션만으로 빈 DB를 세우면 운영과 다른 스키마 배치가 되고 앱이 기동하지 못했다. 재해복구·신규 스테이징이 막혀 있었다는 뜻이다(#242, #244).

## 2. 타임라인

시각은 KST.

| 일시 | 사건 |
|---|---|
| 08-11 23:57 | PR #222(PII 암호화, V33·V34 포함) develop 머지 |
| 08-11 이후 | dev 크래시루프, `V33`이 `public` 권한 부족으로 실패 |
| 08-12 00:43 | 이슈 #223 등록. 원인: 스키마 미지정 `CREATE TABLE` + PG15+의 `public` `CREATE` 기본 회수 |
| 08-12 00:54 | PR #224 머지. Flyway `schemas: core, public` / `default-schema: public`, `V35`로 `encryption_keys`를 `core`로 이관. 배포 시 dev·prod에 임시 `GRANT CREATE ON SCHEMA public` 후 회수하기로 함 |
| 08-12 09:40 | PR #227 머지. "새 테이블은 `CREATE TABLE core.테이블명`" 규칙을 팀 개발 규칙 문서에 명문화 |
| 08-13 01:01 | PR #238(OCR 아웃박스 클래스 리네임) 작성. 테이블 리네임 마이그레이션을 넣었다가 권한 실측 후 철회 (3절 가설 2) |
| 08-13 01:32 | 이슈 #242(마이그레이션은 `public`, 앱은 `core`) · #243(`EncryptionKeyStore`가 롤 설정에 의존) 등록 |
| 08-13 04:05 | 이슈 #244(스키마 배치 정리) · #245(prod `public` 권한 회수) 등록. #243에 dev·prod 실측 결과 댓글 |
| 08-13 13:58 | PR #246 작성(V40 + `currentSchema`). #245에 "회수는 #246 배포·안정 후" 댓글 |
| 08-13 20:57 · 20:58 | PR #238, #246 develop 머지 |
| 09-10 | PR #299 머지. 마이그레이션 작성 시점의 자동 검사 추가 (6절) |

## 3. 측정과 가설

### 가설 1: 권한만 문제다 (부분적으로 맞음)

- **질문**: 왜 `V33`만 실패했나.
- **가설**: 앱 DB 롤에 `public` `CREATE` 권한이 없어서다. `core`에는 권한이 있으니 `core`로 옮기면 된다.
- **예측**: `public`에서 한 번 성공시킨 뒤 `core`로 옮기면 dev가 뜬다.
- **실험**: 배포 시 임시로 `public` `CREATE`를 열어 V33·V34를 통과시키고 `V35`(`ALTER TABLE public.encryption_keys SET SCHEMA core`)로 옮겼다. 로컬에서 V1~V35를 새로 적용해 `encryption_keys`는 `core`, `flyway_schema_history`는 `public`에 남는 것을 확인했다(#224).
- **결과**: dev는 살아났다. 다만 함께 검토한 `default-schema: core`는 기존 `flyway_schema_history`(`public`)를 못 찾아 V1부터 전부 `core`에 중복 생성돼 폐기했다(#223 참고). 이때 `EncryptionKeyStore`는 "롤 `search_path`가 `core, public`이라 수정 불필요"로 두었는데, 이것이 뒤에 #243이 된다.

### 가설 2: `public`의 테이블은 `RENAME`할 수 없으니 아웃박스 테이블 리네임은 배포를 깨뜨린다 (틀림)

- **질문**: OCR 아웃박스 테이블 `kafka_outbox_events`를 `ocr_outbox_events`로 바꾸는 마이그레이션이 안전한가(#238).
- **가설**: 처음에는 "기존 테이블 ALTER는 스키마 미지정이어도 문제없다"는 기존 규칙을 근거로 안전하다고 봤다. 이어서 권한을 실측하고 나서는 반대로 "`RENAME TO`도 대상 스키마 `CREATE` 권한이 필요하니 `public` 권한 없는 dev에서 막힌다"고 판단했다.
- **실험**: 테스트 프로파일은 `ddl-auto: create-drop` + `flyway.enabled: false`라 마이그레이션·권한이 자동으로 전혀 검증되지 않는다. 그래서 로컬 PostgreSQL 16에 `public` 권한을 회수한 롤을 만들어 DDL별로 직접 실행했다. 결과가 아래 매트릭스다.

| DDL | `public` CREATE 권한 없을 때 |
|---|---|
| `CREATE TABLE` · `CREATE INDEX` | 실패 |
| `ALTER TABLE ... RENAME TO` · `ALTER INDEX ... RENAME TO` | 실패 |
| `ALTER TABLE ... ADD CONSTRAINT ... UNIQUE` (내부적으로 인덱스 생성) | 실패 |
| `CREATE SCHEMA` (데이터베이스 `CREATE` 권한 필요) | 실패 |
| `ADD`/`DROP COLUMN` · `RENAME COLUMN` · `RENAME CONSTRAINT` · `DROP CONSTRAINT` · `ALTER COLUMN TYPE` · `SET NOT NULL` · `COMMENT ON` | 통과 |
| `ALTER TABLE ... SET SCHEMA core` 후 `core` 안에서 `RENAME` | 통과 (`core`에는 권한 있음) |

- **결과**: 매트릭스 자체는 맞았지만 판단은 틀렸다. dev·prod를 직접 확인하니 그 테이블은 이미 `core`에 있었고 `core`에는 권한이 있어 리네임은 통과했을 것이다. **테이블이 어느 스키마에 있는지 확인하지 않고 권한만 본 오판**이었다. 리네임 마이그레이션은 철회했고(클래스만 `OcrOutbox*`로 정리), 기존 규칙 문구가 "이름 해석"과 "권한"을 구분하지 않았다는 점을 같이 고쳤다.
- 이 오판을 바로잡으려고 운영 DB를 들여다본 것이 가설 3으로 이어졌다.

### 가설 3: 운영 DB와 레포 마이그레이션이 서로 다른 배치를 만든다 (맞음)

- **질문**: 테이블이 이미 `core`에 있다면 레포 마이그레이션은 어디에 만드는가.
- **가설**: 레포 마이그레이션은 `public`에 만들고, 운영은 `core`에 있다. 지금 굴러가는 건 롤 `search_path`가 `core` 우선이어서다.
- **예측**: 빈 DB에 레포 마이그레이션만 적용하고 `search_path`가 `core, public`인 롤로 앱을 띄우면 테이블을 못 찾아 실패한다.
- **실험**: dev·prod 실측과 로컬 재현(#242).
  - dev·prod 모두 앱 테이블은 `core`, `public`에는 `flyway_schema_history`만 있다. dev 27개, prod 26개(V33~V39 미적용분 차이).
  - 롤 `search_path`는 양쪽 다 `core, public`, 기동 로그는 `Default catalog/schema: <db>/core`.
  - Flyway는 `default-schema: public` 때문에 `public`을 앞에 둔 `search_path`로 마이그레이션을 실행한다.
  - 로컬 재현: 빈 DB → 테이블이 `public`에 생김 → 앱 기동 시 `missing table [adjuster_application_documents]`, 3회 모두 동일.
- **결과**: 맞았다. 그리고 **권한이 열려 있는 쪽이 더 위험하다**는 것이 드러났다. prod(`t`)에서는 스키마 미지정 `CREATE TABLE`이 조용히 성공한 뒤 부팅 단계에서 죽고, dev(`f`)에서는 마이그레이션 단계에서 먼저 막힌다.
- 같은 이슈에서 처음 적은 "prod 릴리즈에서 V33·V38이 권한에 막힌다"는 주장은 틀렸다고 정정했다. prod은 권한이 있고 대상 테이블도 `core`에 있어 V33~V39는 통과한다(#242 본문).

### 가설 4: 원시 JDBC도 같은 롤 설정에 기대고 있다 (맞음)

- `EncryptionKeyStore`의 SQL 3건은 스키마를 적지 않는다. `encryption_keys`는 JPA 엔티티가 아니라 `validate` 대상도 아니어서 기동은 통과하고, PII 복호화가 실제로 호출되는 런타임에 500으로 터진다. local·dev·test는 raw 키 경로라 이 DAO를 호출하지 않아 로컬·CI에서 재현되지 않는 종류다.
- `search_path`에서 `core`를 뺀 롤로 쿼리를 실행해 `relation "encryption_keys" does not exist`를 재현했다(#243). 처음 적은 "prod에서만 발현"은 "롤 설정이 바뀌면 어느 환경이든 깨진다"로 정정했다.

## 4. 원인

- **근본 원인**: 운영 DB의 스키마 배치(`core`)가 레포 마이그레이션이 만드는 배치(`public`)와 달랐고, 그 차이를 메우는 것이 레포 밖의 DB 롤 `search_path` 설정 하나였다. 운영 DB를 `core`/`ai`/`corpus`로 나누는 작업은 레포 마이그레이션 밖에서 이뤄졌고, #244는 현재 배치가 "#223 수습 과정에서 테이블을 `core`로 옮겼기 때문으로 보인다"고 적었다. 이관 경위의 1차 기록은 이 사례를 쓰며 확인하지 못했다.
- **트리거**: 새 테이블을 만드는 첫 마이그레이션(`V33`)이 스키마 미지정이었고, dev의 앱 롤에는 `public` `CREATE` 권한이 없었다(PostgreSQL 15부터 `PUBLIC` 롤에서 기본 회수).
- **왜 미리 못 잡았나**:
  1. 왜 dev 배포에서야 알았나 → 테스트 프로파일이 `create-drop` + Flyway 비활성이라 마이그레이션이 자동으로 검증되지 않는다.
  2. 왜 로컬에서도 안 보였나 → 로컬 DB는 권한·스키마 배치가 운영과 달랐다.
  3. 왜 배치 차이가 그동안 안 드러났나 → 그 전까지 새 테이블 마이그레이션이 없었고, 기존 테이블은 `search_path`가 찾아줬다.
  4. 왜 `search_path`에 기댄 것이 문제인가 → 롤 재생성·RDS 복원·유저 교체로 사라지는 레포 밖 상태다.
  5. 왜 dev와 prod가 다르게 실패하나 → 두 환경의 `public` 권한이 달랐다(dev `f`, prod `t`).

## 5. 검토한 선택지

결정 요인: (1) 빈 DB + 레포만으로 앱이 떠야 한다, (2) 앱 동작이 DB 롤 설정에 의존하지 않아야 한다, (3) 이미 적용된 마이그레이션은 체크섬 때문에 고칠 수 없다, (4) `public` 권한이 없는 dev에서도 통과해야 한다.

| 선택지 | 장점 | 단점 / 실험 결과 | 채택 |
|---|---|---|---|
| `V33`을 직접 수정 | 원인 지점을 고침 | 이미 develop에 머지된 파일이라 체크섬 불일치로 기동 실패 | 아니오 |
| Flyway `default-schema: core` | 신규 마이그레이션이 자동으로 `core`로 감 | 로컬 실측: 기존 이력(`public`)을 못 찾아 V1부터 `core`에 중복 생성(#223). 신규 환경에서 V33이 `core`에 만들어져 V35가 대상을 못 찾음(#246) | 아니오 |
| 전부 `public`으로 되돌리기 | `core` 도입 전 상태로 단순화 | 운영 현실(`core`/`ai`/`corpus` 소유권 분리)과 반대 방향 | 아니오 (#244 후보) |
| `hibernate.default_schema`만 지정 | Hibernate 쪽 해석은 고정됨 | 원시 JDBC(`EncryptionKeyStore`)는 여전히 롤 설정에 의존 | 아니오 |
| `V40`으로 `public` 잔여 테이블·시퀀스를 `core`로 이관 + JDBC URL `currentSchema=core,public` | 모든 환경이 같은 배치. Hibernate와 원시 JDBC 둘 다 고정. `SET SCHEMA`는 대상 스키마 권한만 요구해 dev 통과. `core`가 없으면 `public`으로 폴백 | 완전히 빈 DB를 세울 때는 V1~V33이 `public`에 만들기 때문에 최초 1회 `public` `CREATE` 권한이 필요 | 예 (#246) |

아웃박스 테이블 리네임도 같은 맥락에서 보류했다. `core`로 옮긴 뒤 그 안에서 리네임하면 권한은 피하지만, 아웃박스 하나 때문에 배치를 건드리는 건 과하다고 봤다(#238). 이후 클래스명 정리로 오해 소지가 해소돼 테이블은 그대로 두기로 했다(#246).

## 6. 조치

| 이슈 / PR | 내용 |
|---|---|
| #223 / PR #224 | Flyway `schemas: core, public`, `default-schema: public`(이력 테이블 위치 고정). `V35`로 `encryption_keys`를 `core`로 이관. 배포 시 임시 `GRANT` 후 회수 |
| #223 / PR #227 | "새 테이블은 `CREATE TABLE core.테이블명`" 규칙과 근거를 팀 개발 규칙 문서에 명문화 |
| #208 / PR #238 | 테이블 리네임 철회, 클래스만 `OcrOutbox*`로 정리. 규칙에 DDL 권한 매트릭스 추가, "이름 해석 ≠ 권한" 구분 |
| #244 · #243 / PR #246 | `V40__move_public_tables_to_core.sql`(멱등, `flyway_schema_history` 제외). datasource URL에 `?currentSchema=core,public` |
| PR #299 | 마이그레이션 파일을 작성하는 시점에 동작하는 자동 검사 두 가지 추가. ① 새 마이그레이션의 `CREATE TABLE`/`CREATE INDEX`/`RENAME`/`ADD CONSTRAINT UNIQUE`에 `core.` 접두어가 없으면 경고(차단은 아님). ② 로컬에 이미 있는 `V{n}` 번호로 새 마이그레이션을 만들면 막음 |

`V40` 핵심 발췌:

```sql
FOR obj IN
  SELECT tablename FROM pg_tables
  WHERE schemaname = 'public'
    AND tablename <> 'flyway_schema_history'
LOOP
  EXECUTE format('ALTER TABLE public.%I SET SCHEMA core', obj.tablename);
END LOOP;
```

## 7. 검증

로컬 PostgreSQL 16에 세 환경을 재현해 마이그레이션부터 앱 기동까지 확인했다(#246).

| # | 시나리오 | 결과 |
|---|---|---|
| 1 | 신규 환경: 빈 DB → V1~V40, 롤에 `search_path` 설정 없음 | 기동 성공, `Default catalog/schema: <db>/core`, 최종 배치 `core` 28 / `public` 1. 같은 조건에서 변경 전에는 3회 모두 실패 |
| 2 | prod 릴리즈 리허설: V32 + 테이블 `core` + `public` CREATE 있음 | V33~V40 적용 후 기동 성공 |
| 3 | dev 조건: V39 + 테이블 `core` + `public` CREATE 없음 | V40 통과, 기동 성공 |
| 4 | V40 멱등성 | 두 번 실행해도 안전 |

자동 검사(PR #299)는 실제 입력 예시로 확인했다: `core.` 미명시 DDL 경고, `CREATE TABLE IF NOT EXISTS core.foo` 같은 형태에서 오탐 없음, 로컬 버전 중복 시 차단.

prod 반영 상태: 2026-10-27 기준 `main`의 마지막 태그는 `v1.0.1`(2026-08-08)이고 PR #246 커밋은 `main`에 들어가지 않았다. prod에서 V33~V40을 실제로 적용한 결과는 측정하지 않음. 계획은 시나리오 2(리허설)와 같은 순서로 적용한 뒤 #245로 권한을 회수하는 것이다.

## 8. 회고

**잘된 점**
- 이미 적용된 `V33`을 고치지 않고 `V35`로 옮겨, 체크섬을 깨뜨리지 않고 한 시간 안에 dev를 살렸다.
- 자동 테스트가 마이그레이션을 검증하지 않는다는 걸 알고, 권한을 회수한 롤을 직접 만들어 DDL별로 실측했다. 그 매트릭스가 이후 규칙의 근거가 됐다.
- 틀린 판단(가설 2, #242 초안의 "V33·V38이 막힌다")을 지우지 않고 이슈 본문에 정정으로 남겼다.

**아쉬운 점**
- 첫 수습(#224)에서 "`search_path`가 찾아주니 `EncryptionKeyStore`는 수정 불필요"로 넘어갔다. 그 판단이 레포 밖 상태에 기대는 것임을 하루 뒤에야 별도 이슈로 꺼냈다.
- 테이블 리네임 판단에서 권한 매트릭스는 실측했지만 대상 테이블의 실제 위치는 확인하지 않았다. 측정 대상과 판단 대상이 어긋났다.
- 운영 DB를 `core`로 옮긴 작업과 레포 마이그레이션이 같은 변경 단위로 관리되지 않았다. 그 결과 운영 스키마를 마이그레이션 이력만으로는 재현할 수 없는 상태가 한동안 이어졌다.

**운이 좋았던 점**
- 권한이 없는 dev에서 먼저 터졌다. 같은 마이그레이션이 권한이 열린 prod에 먼저 갔다면 마이그레이션은 조용히 성공하고 앱 부팅이 실패했을 것이다.
- prod가 V32에 머물러 있어 사고가 dev에서 끝났다.

**다음에 한다면**
- 마이그레이션 PR은 "빈 DB에서 V1부터 적용 + 앱 기동"을 한 번은 돌린다.
- 운영 DB를 손으로 바꾸면 같은 내용을 마이그레이션이나 문서로 같은 날 남긴다.
- 권한·스키마 판단 전에 대상 객체가 실제로 어느 스키마에 있는지부터 조회한다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| prod 앱 롤의 `public` `CREATE` 회수, dev와 권한·`search_path` 일치 (#246 배포·안정 후) | 예방 | 진행 중 | #245 |
| 스키마 미지정 `CREATE TABLE`을 머지 전에 CI에서 차단 (작성 시점 경고는 PR #299로 추가됨) | 탐지 | 진행 중 | #242 |
| 이슈 #244·#243이 develop 머지 후에도 열려 있음. prod 반영 뒤 종료 확인 | 완화 | 진행 중 | #244 · #243 |
| 빈 DB 부트스트랩 시 최초 1회 `public` `CREATE`가 필요하다는 점을 재해복구 절차에 반영 | 완화 | 기록 없음 | #245 댓글 |
| `kafka_outbox_events` 테이블 리네임 | 정리 | 보류 (하지 않기로 함) | #246 |

## 참고

- 이슈 #221, #223, #242, #243, #244, #245 / PR #222, #224, #227, #238, #246, #299
- 커밋 `368994c`(V33 추가), `a0c1e66`(V35), `6ffff8d`(V40 + `currentSchema`)
- 레포 문서 "데이터베이스와 마이그레이션"(스키마 분리, Flyway 규칙, 권한 매트릭스)
- 팀 내부 Notion "Prod DB 스키마 분리 — core / ai / corpus" (이 사례를 쓰며 원문을 다시 확인하지는 못했다)
- 관련 위키: [결정 로그](Decision-Log), [트러블슈팅 색인](Troubleshooting-Index)
