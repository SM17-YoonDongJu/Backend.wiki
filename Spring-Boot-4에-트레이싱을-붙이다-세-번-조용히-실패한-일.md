# Spring Boot 4에 트레이싱을 붙이다 세 번 조용히 실패한 일

| 기간 | 2026-07-25 ~ 07-26 |
|---|---|
| 상태 | 해결 |
| 유형 | 버그 · 전환 |
| 근거 | PR #156 · #158 · #162 · #163 · #164 · #168 |
| 영향 | dev에서 트레이스가 Tempo에 0건 들어갔고, 중간에 백엔드가 기동하지 못한 배포가 한 번 있었고, 마지막에는 요청 처리 중 로그가 통째로 사라졌다 |

> 세 문장 요약: 메트릭만 있던 관측성에 로그(Loki)와 트레이스(Tempo)를 붙였는데, 트레이스 쪽에서 에러 없이 안 되는 상황을 세 번 연달아 만났다. 원인은 Boot 4.0에서 바뀐 프로퍼티 이름, 모듈로 쪼개진 자동구성에서 빠진 의존성, 그리고 이미 되고 있던 traceId 주입을 손으로 한 번 더 넣은 코드였다. 조건 애노테이션(`@ConditionalOn*`)을 직접 확인해 원인을 가르고, 마지막은 추가한 코드를 지워 고친 뒤 배선과 traceId 출력을 테스트로 고정했다.

|  | 전 | 후 |
|---|---|---|
| Tempo가 받은 span | 0 (Tempo 수신 메트릭) | 트레이스 조회됨. 수신 건수는 기록 없음 |
| span 안에서 찍힌 로그 | `The name 'traceId' has already been written`으로 유실 | JSON에 `traceId`·`spanId`가 실려 출력됨 |
| 트레이싱 배선 회귀 검사 | 없음 | `TracingOtlpExporterWiringTest`, `NativeTraceIdInStructuredLogTest` |

## 1. 증상과 영향

EC2 한 대에 서비스 여러 개가 컨테이너로 떠 있었고, 로그는 컨테이너마다 따로 들여다봤다. 요청 하나가 어디서 느려지는지 따라갈 방법이 없어서 Loki·Tempo·Alloy를 dev에 붙였다(PR #156). 로그 쪽은 반나절 안에 끝났다.

트레이스에서 세 가지 증상이 차례로 나왔다.

1. 로그에는 `[traceId-spanId]`가 찍히는데 Grafana Tempo는 `no data`였다. export 에러 로그도 없었다.
2. 1을 고치려고 의존성을 바꾼 배포에서 백엔드가 `NoClassDefFoundError`로 기동하지 못했다. PR #163은 "develop이 #162(broken) 상태"라고 적고 바로 머지됐다.
3. 트레이스가 들어오기 시작한 뒤, 로그와 트레이스가 연결되지 않는 것처럼 보였다. 고치려고 넣은 코드가 배포되자 로그인을 해도 로그가 나오지 않았다.

영향은 dev에 한정됐다. prod는 트레이싱이 꺼져 있었다(PR #156). 2번 상태로 dev 백엔드가 내려가 있던 시간은 기록 없음(#162 머지 16:56, #163 머지 17:27 KST 사이).

## 2. 타임라인

| 시각 (KST) | 사건 |
|---|---|
| 07-25 12:33 | 구조화 JSON 로깅·트레이싱 연동 머지 (PR #156) |
| 07-25 14:28 | 구조화 로깅이 평문으로 나오던 문제 수정. 평문용 logback include를 쓰고 있었다 (PR #158) |
| 07-25 16:56 | Boot 4.0 프로퍼티 이름 수정, 스타터를 빼고 모듈을 명시 (PR #162) |
| 07-25 17:27 | 스타터와 함께 빠진 브리지 의존성 복구, 배선 테스트 추가 (PR #163) |
| 07-25 18:26 | 구조화 로그에 traceId를 직접 넣는 커스터마이저 추가 (PR #164) |
| 07-25 23:34 | 매핑 없는 404를 WARN으로 남기는 변경 머지 (PR #166). 이 로그가 나중에 span 안 로그를 확인하는 도구가 됐다 |
| 07-26 02:11 | 운영 Loki에서 `traceId already written` 확인, 커스터마이저 제거 PR 생성 (PR #168) |
| 07-26 09:58 | PR #168 머지 |

## 3. 측정과 가설

### 실패 1: export가 안 된다

- 질문: 트레이서는 살아 있는데 왜 Tempo가 받은 span이 0인가.
- 가설 A: 샘플링이 낮다. → 설정이 1.0이었다. 기각.
- 가설 B: 네트워크가 막혔다. → 앱 컨테이너에서 Tempo 4318로 도달했다(GET이라 405). 기각.
- 가설 C: exporter가 배선되지 않았다. 예측: 에러 없이 export 시도 흔적조차 없을 것이다.
- 실험: `OtlpTracingAutoConfiguration`의 조건을 바이트코드(`javap`)와 프로퍼티 메타데이터로 확인했다.
- 결과: span exporter는 `OtlpTracingConnectionDetails` 빈이 있어야 만들어지고(`@ConditionalOnBean`), 그 빈은 `management.opentelemetry.tracing.export.otlp.endpoint`가 있어야 생긴다(`@ConditionalOnProperty`). 쓰고 있던 이름은 Boot 3의 `management.otlp.tracing.endpoint`였다. 가설 C 채택.

### 실패 2: 스타터를 빼자 기동이 깨졌다

- 관찰: `spring-boot-starter-opentelemetry`가 OTLP 메트릭 레지스트리까지 끌고 와서, 메트릭은 Prometheus 스크랩으로 쓰는데도 매분 OTLP 메트릭 push가 실패하며 WARN을 남겼다.
- 스타터를 빼자 `NoClassDefFoundError: io.micrometer.tracing.otel.bridge.Slf4JBaggageEventListener`로 컨텍스트가 뜨지 않았다.
- 결과: 트레이싱 자동구성 모듈은 `micrometer-tracing-bridge-otel`을 끌어오지 않는다. 스타터가 주던 것이었다.

### 실패 3: traceId가 없어 보였다 (틀린 가설)

- 질문: Tempo엔 트레이스가 있는데 왜 JSON 로그엔 traceId가 없나.
- 가설: Boot의 트레이스 상관은 평문 패턴 전용이라 MDC를 채우지 않고, 구조화 로깅은 MDC를 읽으므로 traceId가 빠진다.
- 실험: `ApplicationContextRunner`로 요청 경로를 흉내 냈더니 MDC가 비어 있었다. 가설이 맞는 것처럼 보였다.
- 조치: 로그 기록 시점에 `Span.current()`에서 traceId를 꺼내 넣는 커스터마이저를 만들었다(PR #164).
- 결과: 배포하자 `IllegalStateException: The name 'traceId' has already been written`이 Loki에 찍히고 요청 처리 중 로그가 사라졌다. **가설은 틀렸다.** 브리지가 있으면 Micrometer가 MDC에 traceId를 채우고 logstash 포맷이 그걸 JSON에 넣는다. 로컬 실험은 tracer의 `withSpan()`으로 span을 만들었는데, 이 경로는 MDC를 채우지 않아 "없음"으로 보였다. 처음에 운영 로그에서 traceId가 안 보였던 것도, 이 앱이 성공 요청엔 로그를 거의 안 남겨 눈에 띈 게 부팅·폴러 같은 span 밖 로그뿐이었기 때문이다.

기준선: 수정 전후 Tempo 수신 span 수, 유실된 로그 줄 수는 남기지 않았다.

## 4. 원인

**근본 원인**: Boot 4.0의 관측성 설정은 3.x와 프로퍼티 이름·모듈 구성이 다르고, 어긋나면 에러 없이 자동구성이 빠진다. 각 실패의 모양이 달라(하나는 조용한 backoff, 하나는 매분 WARN 뒤 기동 실패, 하나는 로그 유실) 원인을 가르기 어려웠다.

| 실패 | 직접 원인 | 왜 조용했나 |
|---|---|---|
| 1 | deprecated 프로퍼티 이름 | deprecated 이름은 런타임에 새 이름으로 매핑되지 않는다(properties-migrator 미포함). 조건이 안 맞으면 빈이 안 생길 뿐이다 |
| 2 | 브리지 의존성 누락 | 스타터가 대신 주던 의존성이라 빼기 전엔 보이지 않았다 |
| 3 | 이미 있는 traceId 중복 주입 | 충돌한 로그 줄은 append에 실패해 버려진다. 요청 로그가 사라지는 것 자체가 눈에 띄지 않는다 |

**트리거**: Boot 3 기준 자료를 따라 설정을 썼다. 실패 3은 잘못된 로컬 재현 방법(`withSpan()`)이 틀린 가설을 확인해 줬다.

## 5. 검토한 선택지

결정 요인: 메트릭 경로(Prometheus 스크랩)를 건드리지 않을 것, 의존성이 빠지면 CI가 잡을 것, 로그 경로는 하나로 유지할 것(PII 억제를 우회하지 않도록).

| 선택지 | 장점 | 단점 | 결과 |
|---|---|---|---|
| `spring-boot-starter-opentelemetry` 유지 | 필요한 의존성을 한 번에 준다 | 원치 않는 OTLP 메트릭 레지스트리가 딸려와 매분 WARN | 폐기 (PR #162) |
| 자동구성 모듈 + 브리지 + exporter 세 개 명시 | 필요한 것만 들어온다 | 하나라도 빠지면 조용히 깨진다 → 테스트 필요 | 채택 (PR #162, #163) |
| 커스터마이저로 traceId 직접 주입 | 구조화 로깅이 traceId를 안 넣는다는 가정이면 맞는 해법 | 가정이 틀렸다. 중복 키 예외로 로그 유실 | 폐기 (PR #168) |
| Boot 네이티브 traceId 출력에 맡김 | 코드가 없다 | — | 채택 (PR #168) |

## 6. 조치

| PR | 내용 |
|---|---|
| PR #158 | logback include를 구조화용(`structured-console-appender.xml` 계열)으로 교체. 평문용을 include하면 `logging.structured.format` 설정이 조용히 무시된다 |
| PR #162 | 엔드포인트를 `management.opentelemetry.tracing.export.otlp.endpoint`로 이동, 스타터 제거, `opentelemetry-exporter-otlp` 명시 |
| PR #163 | `micrometer-tracing-bridge-otel` 복구, `TracingOtlpExporterWiringTest` 추가 |
| PR #164 | traceId 주입 커스터마이저 추가 (PR #168에서 되돌림) |
| PR #168 | 커스터마이저 제거, `NativeTraceIdInStructuredLogTest` 추가 |

남은 의존성 구성은 다음과 같다(`build.gradle` 발췌).

```groovy
implementation 'org.springframework.boot:spring-boot-micrometer-tracing-opentelemetry' // 자동구성
implementation 'io.micrometer:micrometer-tracing-bridge-otel'   // 없으면 기동 실패
implementation 'io.opentelemetry:opentelemetry-exporter-otlp'   // 없으면 exporter가 조용히 backoff
```

배선 테스트는 자동구성 네 개와 새 프로퍼티 이름으로 컨텍스트를 띄워 `SpanExporter` 빈이 하나 있는지 본다. PR #162 당시에는 "격리된 `ApplicationContextRunner`는 전체 자동구성이 없어 부적합"하다고 보고 테스트를 미뤘는데, 바로 다음 배포가 깨진 뒤 PR #163에서 추가했다.

## 7. 검증

- 실패 1·2: PR #164 시점에 "Tempo엔 트레이스가 뜬다"고 기록했다. 수신 span 수 같은 수치는 남기지 않았다.
- 실패 3: 로컬에서 span 안 로그가 `traceId`·`spanId`를 담아 충돌 없이 출력됐고, 그 traceId가 OTel traceId와 같았다(PR #168). 운영 Loki에 찍힌 `traceId already written` 에러 자체가 Boot가 이미 traceId를 쓰고 있었다는 증거였다.
- 배포 후 404 WARN 로그에서 traceId를 확인하는 체크 항목은 PR #168에 있으나, 체크 결과는 기록 없음.

## 8. 회고

**잘된 점**
- "에러가 없다"에서 멈추지 않고 자동구성 조건을 직접 확인해 실패 1의 원인을 확정했다.
- 확인한 배선을 테스트로 고정했다. 의존성 하나를 잘못 건드려도 이제 CI가 잡는다.
- 실패 3에서 추가한 코드를 지우는 쪽을 택했다. 없는 문제를 풀려고 만든 코드를 남겨 두지 않았다.

**아쉬운 점**
- 실패 2는 배선 테스트가 있었으면 머지 전에 잡혔다. 테스트를 "부적합"으로 미룬 판단이 한 번의 기동 실패 배포로 이어졌다.
- 실패 3의 가설을 실제 요청과 다른 경로(`withSpan()`)로 검증했다. 재현 방법이 틀리면 실험이 틀린 가설을 확인해 준다.
- "traceId가 없다"는 판단을 운영 로그 몇 줄만 보고 내렸다. 그 로그가 span 안인지 밖인지 먼저 따지지 않았다.
- 전후 수치를 남기지 않았다.

**운이 좋았던 점**
- prod는 트레이싱이 꺼져 있어 세 실패 모두 dev에서 끝났다.
- 운영 Loki가 중복 키 에러를 그대로 남겨 줘서 실패 3의 진짜 원인이 바로 보였다.

**다음에 한다면**
- 메이저 버전이 바뀐 프레임워크에 기능을 붙일 때는 프로퍼티 이름을 그 버전의 메타데이터와 먼저 대조한다.
- 로컬 재현은 실제 요청과 같은 Observation 경로(MockMvc 요청 등)로 한다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| Tempo가 512MB 한도에서 OOM으로 반복 재시작(재시작 7118회)해 span export가 연결 거부로 실패 → `mem_limit` 1GB, dev 샘플링 0.5 | 완화 | 완료 | 이슈 #214 · PR #215 · PR #311 |
| 로그·트레이스 push가 끊겨도 알림이 없다. "안 들어오고 있다"를 보는 침묵 감지 룰 | 탐지 | 열림 | 이슈 #261 |
| Tempo `metrics_generator` 활성 시리즈 상한 검토 | 예방 | 미착수 | PR #311 후속 |

## 참고

- PR #156, #158, #162, #163, #164, #166, #168 · PR #311 · 이슈 #261
- 커밋 `07823cb`(프로퍼티명) · `c9f06c4`(브리지) · `a3dd4a0`(커스터마이저 제거)
- [Decision-Log](Decision-Log) · [Troubleshooting-Index](Troubleshooting-Index)
- 이후 변경: 관측 스택은 별도 모니터링 인스턴스로 옮겨졌고(PR #218), 보존 기간은 3일로 줄었다(PR #295). 슬로우쿼리 관측(PR #325)이 JDBC 쿼리 스팬을 HTTP 스팬 아래에 단다.
