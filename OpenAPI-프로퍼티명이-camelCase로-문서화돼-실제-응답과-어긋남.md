# OpenAPI 프로퍼티명이 camelCase로 문서화돼 실제 응답과 어긋남

| 기간 | 2026-08-15 (발견 08-15 01시, 수정 머지 같은 날 11시대, KST) |
|---|---|
| 상태 | 해결 (`issue`로 시작하는 필드 일부는 원인 미확정) |
| 유형 | 버그 |
| 근거 | PR #247 (발견) · PR #248 (수정) · 커밋 `1f048b3` |
| 영향 | `/v3/api-docs`를 보고 타입을 만드는 클라이언트가 실제 응답과 다른 필드명을 받는다. 실제 응답 본문은 정상이었다. 프론트 화면 장애로 이어졌는지는 기록 없음 |

> 세 문장 요약: 실제 응답은 snake_case인데 `/v3/api-docs` 스키마의 프로퍼티명은 camelCase로 나가고 있었다. springdoc·swagger-core가 Spring 컨텍스트의 Jackson 설정을 보지 않고 자체 정적 싱글턴 `Json31.mapper()`로 스키마를 만들었고, Spring Boot 4는 Jackson 3만 자동구성하므로 그 매퍼에는 `SNAKE_CASE`가 반영될 길이 없었다. 앱 시작 시 `Json31.mapper()`에 네이밍 전략을 직접 설정해 602개 프로퍼티 중 599개를 바로잡았다.

|  | 전 | 후 |
|---|---|---|
| `/v3/api-docs` 스키마 프로퍼티 중 snake_case | 측정하지 않음 (PR 본문 표현은 "전부 camelCase") | 602개 중 599개 (99.2%) |
| `AnalysisStatusOpenApiDocsTest`의 단언 | camelCase로 고정 (`reportId`, `analysisState`) | snake_case (`report_id`, `analysis_state`) |
| `POST /reports` 응답의 `status` 매핑 | raw enum | 목록·상세와 같은 `customerStatus()` 매핑 |

## 1. 증상과 영향

- 리포트 분석 상태 API(PR #247)를 만들면서 문서 테스트를 썼더니 스키마 프로퍼티명이 `reportId`, `analysisState`처럼 camelCase였다. 실제 응답 본문 키는 `spring.jackson.property-naming-strategy: SNAKE_CASE` 설정대로 snake_case였다.
- 새로 만든 필드만이 아니었다. `accidentType` 등 기존 스키마도 전부 같았다. 저장소 전역 드리프트다.
- PR #247은 이 테스트를 "문서의 현재 사실"대로 일부러 camelCase로 단언해 두고, 테스트 주석과 PR 본문에 "프론트가 문서로 타입을 생성하면 필드명이 어긋나니 별도 이슈로 다뤄야 한다"고 남겼다.
- 언제부터 어긋났는지: 문서 생성기를 도입한 2026-07-03(`5412d08`)부터 Spring Boot 4.0.6 + springdoc-openapi 3.0.3 + `SNAKE_CASE` 조합이었으므로 구성상 그때부터 같은 조건이었다. 당시 문서를 떠서 확인하지는 않았다.
- 2026-08-06 DTO 전반에 `@Schema` required/nullable을 붙이고 `/v3/api-docs`를 실기동으로 확인한 작업(#197)이 있었지만, 그때는 프로퍼티 이름이 아니라 required/nullable 표기를 봤다.

## 2. 타임라인

| 일시 (KST) | 사건 |
|---|---|
| 07-03 | springdoc-openapi 3 도입 (`5412d08`) |
| 08-06 | DTO에 `@Schema` required/nullable 일괄 적용 (#197) |
| 08-15 01:27 | PR #247 머지. 문서 테스트를 camelCase로 고정하고 드리프트를 PR 본문에 기록 |
| 08-15 10:09 | 수정 커밋 `1f048b3` |
| 08-15 11:48 | PR #248 머지 |

## 3. 측정과 가설

### 가설 1: Spring에 Jackson 2 `ObjectMapper` 빈을 등록하면 springdoc이 그걸 쓴다 (틀림)

- **질문**: 왜 런타임 직렬화와 문서 생성이 서로 다른 네이밍을 쓰나.
- **가설**: Boot 4는 Jackson 3(`tools.jackson`)만 자동구성하므로, Jackson 2 기반인 swagger-core가 Spring의 매퍼를 못 찾는 것이다. Jackson 2 `ObjectMapper` 빈을 SNAKE_CASE로 등록하면 맞춰질 것이다.
- **결과**: 틀렸다. PR #248과 `OpenApiConfig` 주석에 남긴 분석에 따르면 `ModelConverters`가 항상 `new ModelResolver(Json31.mapper())`로 고정해서 쓴다(swagger-core 2.2.47 기준, OpenAPI 3.1 생성이라 `Json` 아닌 `Json31`이 대상). 즉 Spring 컨텍스트의 `ObjectMapper` 빈은 아예 조회하지 않는다. 빈을 등록해도 무시된다.

### 가설 2: 정적 싱글턴에 직접 네이밍 전략을 넣으면 된다 (맞음)

- **예측**: `Json31.mapper()`는 지연 초기화되는 정적 싱글턴이므로, 컨텍스트 초기화 시점에 한 번 설정하면 이후 모든 스키마 생성에 반영된다. 런타임 직렬화는 Jackson 3이 따로 하므로 영향이 없다.
- **실험**: `OpenApiConfig`에 `@PostConstruct`로 설정하고, 로컬에서 앱을 띄워 `/v3/api-docs` 전체를 스캔했다.
- **결과**: 602개 스키마 프로퍼티 중 599개(99.2%)가 snake_case로 바뀌었다.

### 남은 것: `issue`로 시작하는 필드

- `issueId`·`issuedBy`·`issuedAt`·`issueCount` 등은 수정 뒤에도 camelCase였다. 같은 클래스의 `review_issue_id`는 정상 변환된다. Jackson이 `is-`로 시작하는 프로퍼티를 다루는 방식과 관련 있어 보이지만 원인은 확정하지 못했다(PR #248).
- 기록상 수가 맞지 않는다. 커밋 메시지는 "599개 반영, `issue`로 시작하는 필드 5개는 별도 원인"이라고 적었는데 602 − 599 = 3이다. 어느 쪽이 맞는지는 다시 세지 않았다.

## 4. 원인

- **근본 원인**: 문서 생성기(springdoc/swagger-core)가 런타임 직렬화와 다른 매퍼를 쓴다. 그 매퍼는 라이브러리 내부 정적 싱글턴이라 Spring 설정(`spring.jackson.*`)도, Spring 빈도 닿지 않는다.
- **트리거**: Spring Boot 4가 기본 JSON 매퍼를 Jackson 3으로 바꾸면서 Boot 3 시절처럼 Jackson 2 매퍼 설정이 함께 맞춰지는 경로가 없어졌다.
- **왜 오래 안 보였나**: 문서를 검증하는 테스트가 없었다. 처음 생긴 문서 테스트(PR #247)가 이 드리프트를 처음 드러냈다. 실제 응답이 정상이라 수동 호출로는 문제가 보이지 않았다.

## 5. 검토한 선택지

결정 요인: (1) 실제 응답과 문서가 같은 이름을 써야 한다, (2) 런타임 직렬화(Jackson 3)를 건드리지 않는다, (3) DTO마다 손대지 않는다.

| 선택지 | 장점 | 단점 | 채택 |
|---|---|---|---|
| Spring에 Jackson 2 `ObjectMapper` 빈 등록 | 설정 한 곳 | swagger-core가 빈을 조회하지 않아 효과 없음 | 아니오 |
| DTO 필드마다 `@JsonProperty`/`@Schema(name=...)` | 명시적 | 600개 가까운 프로퍼티에 손이 가고, 새 필드마다 빠뜨릴 수 있음 | 아니오 |
| `@PostConstruct`에서 `Json31.mapper().setPropertyNamingStrategy(SNAKE_CASE)` | 한 줄, 문서 생성 전용이라 런타임 무영향 | 라이브러리 내부 싱글턴에 기대는 설정이라 업그레이드 때 다시 확인해야 함 | 예 |

## 6. 조치

| PR | 내용 |
|---|---|
| #248 | `OpenApiConfig`에서 `Json31.mapper()`에 `SNAKE_CASE` 설정 |
| #248 | `AnalysisStatusOpenApiDocsTest` 단언을 snake_case로 갱신 (이제 드리프트 회귀를 잡는 테스트가 됨) |
| #248 | 함께 발견: `CreateReportResponse.status`가 목록·상세가 쓰는 `customerStatus()` 매핑(`CLOSED` → `"MATCHED"`)을 거치지 않던 것을 통일. 생성 직후는 항상 `AWAITING_INSPECTION`이라 당장 값은 같았다 |

```java
@PostConstruct
public void alignSpringdocSchemaNamingWithSnakeCase() {
  Json31.mapper().setPropertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE);
}
```

## 7. 검증

- 로컬 실기동 후 `/v3/api-docs` 스캔: 602개 중 599개 snake_case (PR #248).
- `./gradlew compileJava checkstyleMain test`: 832건 중 1건 실패. 실패한 `NativeTraceIdInStructuredLogTest`는 로컬에 prod 로그 경로가 없어 생기는 기존 실패로, 이 변경 전에도 같았다.
- 프론트가 바뀐 문서로 타입을 다시 생성했는지는 기록 없음.

## 8. 회고

**잘된 점**
- 문서 테스트를 처음 쓰자마자 드리프트가 드러났고, 기능 PR(#247)에 섞지 않고 사실을 기록해 둔 뒤 다음 PR(#248)로 따로 고쳤다.
- 문서용 매퍼만 바꾸고 런타임 직렬화는 건드리지 않아 응답 계약 변경 없이 끝났다.

**아쉬운 점**
- 문서 생성기 도입부터 약 6주 동안 문서를 기계적으로 검증하는 장치가 없었다. #197 때 api-docs를 실기동으로 봤지만 확인 항목이 required/nullable뿐이었다.
- 수정 전 상태를 숫자로 남기지 않았다(전 / 후 표의 "전"이 비어 있다). 남은 필드 수도 3과 5로 기록이 엇갈린다.

**운이 좋았던 점**
- 실제 응답은 처음부터 정상이었다. 어긋난 건 문서뿐이라 데이터나 기능에는 영향이 없었다.

**다음에 한다면**
- 문서 생성 결과(필드명, 상태코드)를 단언하는 테스트를 기능과 함께 쓴다.
- Spring Boot·springdoc·swagger-core를 올릴 때 이 설정이 여전히 먹는지 `/v3/api-docs`로 확인한다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| `issue`로 시작하는 프로퍼티가 camelCase로 남는 원인 조사, 남은 개수 재확인 | 완화 | 미착수 | 이슈 없음 |
| 라이브러리 업그레이드 시 `Json31.mapper()` 설정 유효성 확인 | 탐지 | 미착수 | 이슈 없음 |

## 참고

- PR #247, #248 / 커밋 `5412d08`, `7b80cb4`, `1f048b3`
- 레포 문서 "API 설계 노트"의 "OpenAPI 문서가 camelCase로 나가던 문제"
- 같은 시기 비슷한 결의 문서 드리프트: [OpenAPI 응답 상태코드가 전부 200으로 문서화됨](OpenAPI-응답-상태코드가-전부-200으로-문서화됨)
- 관련 위키: [결정 로그](Decision-Log), [트러블슈팅 색인](Troubleshooting-Index)
