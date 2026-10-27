# GitOps 이전 중에 드러난 Traefik 서비스 타입 오류와 외부에 열린 actuator

| 기간 | 2026-09-28 ~ 10-13 |
|---|---|
| 상태 | 해결 |
| 유형 | 버그(설정) |
| 근거 | 이슈 #332 코멘트 · 비공개 매니페스트 레포 PR #10·#25 |
| 영향 | dev에서 `/actuator/prometheus`가 10-01부터 10-12까지 인터넷에 열려 있었다. Traefik 쪽은 트래픽 영향 없이 Argo CD 상태 표시만 어긋났다 |

> 세 문장 요약: dev 클러스터를 Argo CD로 넘기면서 설치 당시 의도와 다르게 떠 있던 설정 두 개가 드러났다. Ingress가 ALB 헬스체크를 살리려고 `/actuator` 전체를 관리 포트로 보내 메트릭 엔드포인트가 밖에 열려 있었고, Traefik values의 서비스 타입 키가 차트가 읽지 않는 자리라 Service가 처음부터 LoadBalancer였다. 관리 포트 경로를 health와 info 두 개로 좁히고, 서비스 타입을 차트가 읽는 키로 옮겨 둘 다 고쳤다.

|  | 전 | 후 |
|---|---|---|
| 외부에서 `/actuator/prometheus` | 200(약 180KB) | 관리 포트로 가지 않음(8080에는 actuator가 없어 응답 안 함) |
| 외부에 열린 관리 포트 경로 | `/actuator` 전체 | `/actuator/health`, `/actuator/info` |
| Traefik Service 타입 | LoadBalancer(의도는 NodePort) | NodePort |
| Argo CD 상태(Traefik·Ingress 앱) | Progressing 고정 | Healthy |

## 1. 증상과 영향

**actuator.** backend는 8080을 API, 9292를 actuator 관리 포트로 나눠 쓴다. 설계상 밖에는 health와 info만 열고, prometheus·metrics·loggers는 관리 포트를 밖에 게시하지 않는 방식으로 내부망에서만 본다. 그런데 클러스터에서는 Ingress가 `/actuator`로 시작하는 경로 전체를 9292로 보내고 있었다. 외부에서 확인하니 `/actuator/prometheus`가 200으로 약 180KB를 돌려줬다. `metrics`·`env`·`loggers`·`heapdump` 등은 Spring Security가 401로 막고 있었다. 이 상태가 dev에서 10-01부터 열려 있었다. 그 사이 외부에서 실제로 접근했는지는 확인한 기록이 없다.

**Traefik.** Argo CD가 Traefik 앱과 Ingress를 담은 앱을 계속 `Progressing`으로 표시했다. 트래픽은 정상이었다.

## 2. 타임라인

| 날짜 | 사건 |
|---|---|
| 09-28 | Traefik 최초 설치. 이때부터 Service가 LoadBalancer로 뜸 |
| 10-01 | dev 앱이 클러스터로 넘어옴. Ingress가 `/actuator` 전체를 관리 포트로 보내기 시작 |
| 10-12 | Argo CD로 넘기다 메트릭 엔드포인트 노출 발견. 관리 포트 경로를 health·info로 좁힘(매니페스트 레포 PR #10, 자동 Sync라 머지 후 3분 안에 반영) |
| 10-13 | Traefik을 Argo CD로 넘긴 뒤 `Progressing` 원인 확인. 서비스 타입 키와 Ingress 외부 주소 설정 수정(PR #25) |

## 3. 측정과 가설

**actuator**

- **질문**: 왜 내부 전용이어야 할 엔드포인트가 밖에서 보이나?
- **가설**: 앱 설정이 아니라 클러스터 경로 설정이 관리 포트를 통째로 열었다.
- **예측**: compose 시절에는 ALB가 8080으로만 보냈으니 문제가 없었고, 클러스터의 Ingress 규칙에 `/actuator` 전체가 있을 것이다.
- **결과**: 맞았다. Ingress를 만들 때 ALB 헬스체크(readiness)를 관리 포트로 보내려고 `/actuator` prefix 전체를 9292로 연 것이었다.

**Traefik**

- **질문**: 트래픽은 정상인데 왜 Argo CD는 `Progressing`으로 보나?
- **가설**: LoadBalancer 타입 Service가 외부 주소를 받지 못해 대기 상태다.
- **예측**: values에는 NodePort라고 적혀 있지만 실제 Service는 LoadBalancer이고, 외부 주소가 비어 있다.
- **결과**: 맞았다. values의 `service.type: NodePort`는 이 차트(41.x)가 읽지 않는 자리였다. 이 차트에서 서비스 타입은 `service.spec.type`에 둔다. LoadBalancer도 NodePort(30080/30443)를 함께 열기 때문에 ALB 연결에는 문제가 없었다. 하지만 외부 주소를 줄 클라우드 연동이 없어 주소가 영원히 대기였고, Traefik이 그 빈 주소를 Ingress status에 복사해 Ingress 앱도 `Progressing`이 됐다.

Traefik을 Argo CD로 넘길 때 실물과 렌더 결과의 차이가 0이었는데도 이 문제가 보이지 않은 이유가 있다. 실물도 같은 잘못된 values로 설치돼 있었기 때문이다. 대조는 "Git과 실물이 같은가"를 보여 줄 뿐 "의도대로인가"를 보여 주지 않는다.

## 4. 원인

**근본 원인**: 두 설정 모두 "적었다"와 "적용됐다"를 확인하지 않았다. 경로 규칙은 헬스체크가 통과하는지만 봤고, 무엇이 함께 열렸는지는 보지 않았다. 서비스 타입은 values에 적은 키를 차트가 실제로 읽는지 보지 않았다.

**트리거**: compose에서 클러스터로 옮기면서 외부 진입 경로(ALB → Traefik → 서비스)를 새로 만들었다.

## 5. 검토한 선택지

| 대상 | 선택지 | 결과 |
|---|---|---|
| actuator | 관리 포트로 가는 경로를 `/actuator/health`, `/actuator/info` 두 개로 좁힌다 | **채택**. 클러스터 안 Prometheus는 Ingress를 거치지 않고 서비스로 9292에 붙어서 수집에 영향이 없다 |
| Traefik 외부 주소 | 기본(`publishedService`)으로 두고 LoadBalancer 주소를 기다린다 | 기각. 주소를 줄 연동이 없다 |
| Traefik 외부 주소 | `publishedService`를 끄고 실제 진입점인 ALB 주소를 `ingressEndpoint.hostname`으로 기록한다 | **채택**. ALB를 다시 만들면 이 값도 고쳐야 한다고 주석에 남김 |

## 6. 조치

| 변경 | 설명 |
|---|---|
| 매니페스트 레포 PR #10 | backend Ingress에서 9292로 가는 경로를 health·info 두 개로 좁힘. 나머지 `/actuator/*`는 `/` 규칙을 따라 8080으로 가고, 8080에는 actuator가 없다 |
| 매니페스트 레포 PR #25 | Traefik 서비스 타입을 `service.spec.type: NodePort`로 옮김(NodePort 번호는 그대로). Ingress에 ALB 주소를 직접 기록. 파드 템플릿이 바뀌어 Traefik 파드가 한 번 교체됨(`maxUnavailable: 0`, `maxSurge: 1`) |

## 7. 검증

- PR #10 머지 후 확인할 항목은 `/actuator/prometheus`가 200이 아닐 것, `/actuator/health/readiness`와 `/actuator/info`가 200일 것, ALB 타깃이 healthy일 것이었다. 확인 결과 수치는 기록이 없다.
- PR #25는 main 렌더링과 리소스 단위로 비교해 서비스 타입과 실행 인자 두 가지 외에 차이가 없었다. 머지 후 확인할 항목은 Traefik 파드 교체 동안 dev API `/actuator/health`가 계속 `UP`일 것, Ingress status에 ALB 주소가 기록될 것, 두 앱이 Healthy가 될 것이었다. 결과 수치는 기록이 없다.

## 8. 회고

**잘된 점**
- GitOps로 넘기며 리소스를 하나씩 들여다본 것이 두 문제를 찾아냈다. 둘 다 "동작은 하는" 상태라 평소 대시보드에서는 신호가 없었다.

**아쉬운 점**
- 외부 노출을 바꾸는 경로 규칙을 만들 때 "무엇이 열리는가"를 밖에서 확인하지 않았다. 열하루 동안 메트릭이 밖에 열려 있었다.
- values 키를 차트 버전에 맞게 썼는지 확인하지 않았다. 렌더 결과에서 Service 타입만 봤어도 바로 보였다.

**다음에 한다면**
- 외부 경로를 바꾸면 밖에서 내부 전용 엔드포인트(`/actuator/prometheus` 등)가 막혀 있는지까지 확인한다.
- values를 바꾸면 의도한 필드가 렌더 결과에 실제로 반영됐는지 본다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| 외부에서 내부 전용 actuator 엔드포인트가 막혀 있는지 주기적으로 확인하는 검사 | 탐지 | 제안 | — |

## 참고

- 이슈 #332 진행 코멘트("넘기다가 발견한 것")
- 비공개 매니페스트 레포 PR #10, #25
- [Kubernetes](Kubernetes)의 "헬스 프로브와 Actuator" · [Decision-Log](Decision-Log)의 actuator 관리 포트 분리 결정
