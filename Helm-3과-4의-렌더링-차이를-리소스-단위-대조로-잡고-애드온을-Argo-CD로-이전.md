# Helm 3과 4의 렌더링 차이를 리소스 단위 대조로 잡고 애드온을 Argo CD로 이전

| 기간 | 2026-10-12 ~ 10-13 |
|---|---|
| 상태 | 해결 |
| 유형 | 전환 |
| 근거 | 이슈 #339 · 비공개 매니페스트 레포 PR #7·#15·#16·#18·#19·#20·#22·#23 |
| 영향 | 서비스 영향 없음. 이전 중 Argo CD Sync 실패 1회, Argo CD 컨트롤러 OOM 재시작 반복이 있었지만 떠 있던 앱은 그대로 돌았다 |

> 세 문장 요약: 클러스터에 Helm으로만 설치돼 있던 애드온을 Argo CD가 관리하게 옮기면서, Argo CD의 렌더링 결과가 설치된 실물과 같은지 리소스 단위로 대조했다. Cilium에서 차이가 나왔는데, Argo CD 3.5.x에 내장된 Helm 4가 차트 기본값의 null 키를 지워서 `hasKey` 조건 템플릿이 설치 당시 Helm 3과 다르게 렌더링되기 때문이었다. null 키 4개를 빈 값으로 명시해 DaemonSet을 실물과 같게 맞춘 뒤 Sync했고, 에이전트 재시작 없이 이전을 마쳤다.

|  | 전 | 후 |
|---|---|---|
| 클러스터 Helm 릴리스 중 values가 레포에 있는 것 | 10개 중 1개(이슈 #339 기준) | 애드온 7개 전부 매니페스트 레포에 있음 |
| Cilium 첫 대조 차이 | DaemonSet init 컨테이너 인자 다름 | DaemonSet 차이 0(인증서 Secret 3개는 제외 처리, ConfigMap 빈 키 1개 추가) |
| 이전 중 애드온 파드 재시작 | — | 0 |

## 1. 증상과 영향

이슈 #339에서 클러스터의 Helm 릴리스 열 개 중 values가 레포에 있는 것이 하나뿐이라는 게 드러났다. 앱(backend·report·chatbot)과 Redis는 10-12에 먼저 Argo CD로 넘겼고(→ [클러스터 상태가 레포 밖에 있어서 잃어버린 것들](클러스터-상태가-레포-밖에-있어서-잃어버린-것들)), 남은 애드온을 10-13에 세 묶음으로 옮겼다.

| 묶음 | 애드온 | 순서를 이렇게 둔 이유 |
|---|---|---|
| 1 | kube-prometheus-stack, Alloy, NVIDIA device plugin | 잘못돼도 영향이 모니터링과 GPU 할당까지다 |
| 2 | External Secrets Operator, Traefik | 깨지면 시크릿 갱신 또는 외부 접속이 멈춘다 |
| 3 | Cilium, Argo CD 자신 | 깨지면 Argo CD가 스스로 복구할 수 없다 |

Argo CD가 차트를 렌더링한 결과가 설치된 실물과 다르면, 첫 Sync가 곧 설정 변경이 된다. 묶음 3의 대조에서 바로 그 차이가 나왔다. **Cilium DaemonSet의 init 컨테이너 인자가 달랐다.** 그대로 Sync했다면 모든 노드의 Cilium 에이전트가 재시작됐을 것이다. CNI 에이전트 재시작은 클러스터 전체 파드 네트워크에 영향을 준다.

이전 과정에서 다른 문제도 셋 만났다.

- kube-prometheus-stack의 첫 수동 Sync가 "훅 Job이 없다"며 실패했다.
- root(app-of-apps) Application이 계속 OutOfSync로 보였다.
- Argo CD application-controller가 시작 6초 만에 OOMKilled로 죽기를 33번 반복했다. 그동안 Sync·selfHeal·상태 갱신이 멈췄고 알림도 나가지 않았다. 떠 있던 앱은 그대로였다.

## 2. 타임라인

시각은 PR 머지 시각 기준(UTC)이다.

| 시각 | 사건 |
|---|---|
| 10-10 16:03 | Argo CD 설치 values를 레포에 기록(차트 10.10.2, Argo CD v3.5.4) |
| 10-11 | 이슈 #339 등록. Helm 릴리스 10개 중 values가 레포에 있는 것은 1개 |
| 10-12 03:55 | Redis 이전 완료. 렌더 결과와 실물 매니페스트 449줄 일치, Sync 후 재시작 없음 |
| 10-13 01:55 | 묶음 1 머지. 실물과 렌더 결과 대조에서 상시 리소스 60개 일치 |
| 10-13 01:55 ~ 02:24 | kube-prometheus-stack 첫 수동 Sync 실패(훅 Job 누락) |
| 10-13 02:26 | 훅 Job TTL을 60초에서 3600초로 늘려 재Sync |
| 10-13 03:56 | 묶음 2 머지 |
| 10-13 04:06 | 묶음 1 자동 Sync 전환. root OutOfSync 원인(`syncPolicy: {}`) 해소 |
| 10-13 04:15 | application-controller 메모리 상한 512Mi → 1Gi. control-plane에서 `helm upgrade`로 반영 |
| 10-13 04:23 | 묶음 2 자동 Sync 전환 |
| 10-13 05:41 | 묶음 3 머지. Helm 4로 다시 대조해 Cilium DaemonSet 차이를 맞춘 뒤 수동 Sync |

## 3. 측정과 가설

**질문**: Argo CD가 렌더링한 매니페스트가 Helm이 설치한 실물과 같은가? 같지 않으면 첫 Sync가 의도하지 않은 변경이 된다.

**가설 1**: 같은 차트 버전에 같은 values를 넣으면 렌더 결과가 같다.

- **예측**: `helm get manifest`로 뽑은 실물과 로컬 렌더 결과를 리소스 단위로 비교하면 차이가 0이다.
- **실험과 결과**:

| 대상 | 비교 단위 | 차이 |
|---|---|---|
| Redis | 449줄 | 없음 |
| 묶음 1 | 상시 리소스 60개 | 없음 |
| Argo CD | 48개 | 없음 |
| Cilium | 42개 | **DaemonSet init 컨테이너 인자가 다름**. Hubble 인증서 Secret 3개도 다름 |

Cilium에서 가설 1이 깨졌다. 차이는 두 종류였고 원인이 서로 달랐다.

**가설 2(인증서 Secret)**: 차트가 `lookup`으로 기존 인증서를 재사용하는데, Argo CD 렌더링에는 클러스터 조회가 없어서 매번 새로 만든다.

- **예측**: 같은 값으로 두 번 렌더링하면 인증서 Secret만 매번 달라진다.
- **결과**: 맞았다. 두 번 렌더링한 결과에서 바뀌는 건 CA와 Hubble 인증서를 담은 Secret 3개의 `data`뿐이었다. 그대로 Sync하면 인증서가 바뀌어 Hubble 연결이 끊긴다.

**가설 3(DaemonSet 인자)**: 설치 당시 Helm과 Argo CD에 내장된 Helm의 메이저 버전이 다르다.

- **예측**: Argo CD와 같은 Helm 버전(4.2.1)으로 렌더링하면 같은 차이가 나오고, 차이 나는 자리는 Helm 3과 4의 동작이 갈리는 곳이다.
- **결과**: 맞았다. 차트 기본값이 null인 키 4개(`debug.verbose`, `policyCIDRMatchMode`, `nodePort.addresses`, `k8s.apiServerURLs`)를 Helm 3은 빈 값으로 렌더링했고, Helm 4는 키 자체를 지웠다. 템플릿이 `hasKey`로 키가 있는지 검사하는 자리라, 키가 사라지면 init 컨테이너 인자가 달라진다.

## 4. 원인

**근본 원인**: Argo CD는 차트를 자기 안에 내장된 Helm으로 렌더링한다. Argo CD 3.5.x의 내장 Helm은 4.x이고, 애드온을 처음 설치한 도구는 Helm 3이었다. "같은 차트, 같은 values면 같은 결과"라는 전제는 렌더링 도구가 같을 때만 성립한다.

**트리거**: Cilium 차트가 null 기본값 키를 `hasKey`로 검사하는 템플릿을 쓴다. Helm 4에서 null 키가 지워지는 동작이 이 템플릿에서 결과 차이로 드러났다.

한 키는 완전히 맞출 수 없었다. `k8s.apiServerURLs`는 DaemonSet 템플릿은 "키가 있으면", ConfigMap 템플릿은 "null이 아니면"으로 조건이 달라서, Helm 4로는 Helm 3의 상태를 두 곳 모두 그대로 만들 수 없다.

## 5. 검토한 선택지

결정 요인은 다음과 같았다.

- 모든 노드의 Cilium 에이전트 재시작을 피할 것
- Git과 클러스터 실물이 같다는 기준을 세울 것
- Argo CD가 망가졌을 때 쓸 비상 복구 경로를 남길 것

| 선택지 | 장점 | 단점 | 결과 |
|---|---|---|---|
| Helm 4 렌더 결과를 그대로 Sync한다 | 값 파일을 손대지 않는다 | 모든 노드의 Cilium 에이전트가 재시작된다 | 기각 |
| null 키 4개를 빈 값으로 values에 명시한다 | DaemonSet이 실물과 같아져 재시작이 없다 | 의미 없어 보이는 키가 values에 남는다. `cilium-config`에 빈 키 하나가 새로 생긴다 | **채택** |
| Cilium은 계속 Helm으로만 관리한다 | 이전 위험이 없다 | 레포 밖 상태가 남아 이슈 #339의 목표를 못 이룬다 | 기각 |

`k8s.apiServerURLs` 때문에 생기는 ConfigMap 차이(`k8s-api-server-urls: ""` 추가)는 받아들였다. 에이전트는 이 설정을 시작할 때만 읽고, init 인자로 같은 빈 값을 이미 받고 있어 동작이 같다.

## 6. 조치

애드온마다 같은 순서로 넘겼다.

1. `helm get values`로 실제 적용값을 뽑아 `platform/<이름>/values.yaml`에 옮긴다. 옮기기 전에 시크릿처럼 보이는 키를 값을 가린 채로 검사한다.
2. `helm get manifest`로 뽑은 실물과 로컬 렌더 결과를 리소스 단위로 대조한다. **Argo CD와 같은 Helm 버전으로 렌더링한다.** 차이가 0이 될 때까지 values를 맞춘다.
3. 수동 Sync로 넘겨받는다. UI의 APP DIFF에 추적 어노테이션 외의 변경이 보이면 멈춘다.
4. 문제가 없으면 automated로 바꾼다.
5. 예전 Helm 릴리스 기록(Secret)을 지운다. `helm uninstall`은 리소스까지 지우므로 쓰지 않는다.

| 변경 | 설명 |
|---|---|
| 매니페스트 레포 PR #7·#8 | Redis 이전. Bitnami 차트를 레포에 그대로 복사, `releaseName` 고정, prune 끔 |
| PR #15 | 묶음 1 이전. 원본 차트 저장소 + 레포 values(multi-source). 큰 CRD 때문에 ServerSideApply, 웹훅 `caBundle`은 비교에서 제외 |
| PR #16 | kube-prometheus-stack 훅 Job의 `ttlSecondsAfterFinished`를 60 → 3600 |
| PR #18 | 묶음 2 이전. ESO도 ServerSideApply와 웹훅 `caBundle` 제외 |
| PR #19·#22 | 자동 Sync 전환. CRD를 가진 애드온과 Traefik은 prune을 끔. 두 앱의 빈 `syncPolicy`가 채워지며 root OutOfSync 해소 |
| PR #20 | application-controller 메모리 요청 256Mi → 512Mi, 상한 512Mi → 1Gi |
| PR #23 | 묶음 3 이전. 수동 Sync 전용. null 키 4개 명시, Hubble 인증서 Secret 3개 비교 제외, Argo CD 차트의 Redis 비밀번호 초기화 훅 Job은 Argo CD에서만 Skip |

함께 정리한 함정은 이렇다.

- **훅 Job TTL**: kube-prometheus-stack은 웹훅 인증서 훅 Job에 TTL 60초를 걸어 둔다. Argo CD가 큰 앱의 상태를 다시 확인하기까지 60초가 넘게 걸려서, 그 사이 Job이 지워져 결과를 못 읽었다. 성공한 Job은 Argo CD가 `hook-succeeded`로 바로 지우므로 3600초로 늘려도 남지 않는다.
- **큰 CRD**: `prometheuses` 약 860KB, `clustersecretstores` 약 700KB, Argo CD `applicationsets` 약 1.4MB라 일반 apply가 남기는 어노테이션 한도(256KB)를 넘는다. ServerSideApply가 필수다.
- **`syncPolicy: {}`**: 빈 객체는 클러스터에 저장될 때 생략된다. Argo CD는 "Git에는 있는데 클러스터엔 없다"고 판단해서 root 앱이 영구히 OutOfSync가 된다. 비워 둘 거면 `syncOptions`라도 넣는다.
- **컨트롤러 메모리**: 컨트롤러는 시작할 때 관리 대상 리소스를 전부 메모리에 올린다. 큰 CRD 수십 개가 한꺼번에 관리 대상에 들어오자 첫 적재만으로 512Mi를 넘었다.

Cilium과 Argo CD는 Helm 릴리스 기록을 지우지 않았다. Argo CD가 자기 자신이나 네트워크를 망가뜨렸을 때 control-plane에서 같은 values로 `helm upgrade`해서 복구하는 비상구로 남겨 두었다.

## 7. 검증

- 묶음 1: 수동 Sync 후 세 앱 모두 Synced·Healthy였고, 파드 AGE가 그대로여서 재시작 없이 넘어간 것을 확인했다.
- 묶음 2: ExternalSecret 5개 모두 `SecretSynced`, dev API `/actuator/health`가 `UP`이었다.
- 묶음 3: Sync 후 Cilium 에이전트 재시작 0회였다.
- root 앱은 빈 `syncPolicy`가 채워진 뒤 Synced로 돌아왔다.
- 이 이전으로 클러스터의 애드온 Helm 릴리스 일곱 개가 전부 레포로 들어왔다.

## 8. 회고

**잘된 점**
- 영향이 작은 애드온부터 묶음으로 넘기고, 묶음마다 대조 → 수동 Sync → 자동 Sync 순서를 지켰다. 같은 절차를 반복하면서 Cilium 차이를 Sync 전에 잡았다.
- 대조를 "렌더링 성공"이 아니라 "실물과 리소스 단위로 같은가"로 정의했다.

**아쉬운 점**
- 렌더링 도구 버전이 결과를 바꿀 수 있다는 점을 대조 절차에 처음부터 넣지 않았다. 대조는 Argo CD와 같은 Helm 버전으로 해야 한다.
- 컨트롤러 메모리 상한을 관리 대상 증가에 맞춰 미리 보지 않아서 OOM이 난 뒤에 올렸다. 컨트롤러가 죽은 동안에는 알림도 나가지 않았다.

**운이 좋았던 점**
- kube-prometheus-stack Sync 실패는 PreSync 단계에서 멈춰 본 리소스가 적용되지 않았다. 수동 Sync라 재시도가 반복되지도 않았다.

**다음에 한다면**
- Argo CD를 업그레이드하면 내장 Helm 버전도 바뀔 수 있다. 업그레이드 전에 같은 방식으로 렌더 대조를 다시 한다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| Argo CD 컨트롤러 메모리를 대시보드 관찰 대상에 넣기 | 탐지 | 제안(매니페스트 레포 PR #20 특이사항) | — |
| metrics-server, local-path 등 남은 컴포넌트를 레포로 옮기기 | 예방 | 진행 중 | #339 |
| Argo CD 업그레이드 때 내장 Helm 버전 확인과 렌더 대조 | 예방 | 제안 | — |

## 참고

- 이슈 #339: k8s 리소스 정의가 레포에 없다
- 비공개 매니페스트 레포 PR #7·#8(Redis), #15·#16·#19(묶음 1), #18·#22(묶음 2), #20(컨트롤러 메모리), #23(묶음 3, 대조 결과 코멘트)
- [Kubernetes](Kubernetes)의 Sync 정책 표 · [Kubernetes 런북](Kubernetes-Runbook)의 "Argo CD 컨트롤러 OOM", "큰 CRD" 항목 · [Decision-Log](Decision-Log)
