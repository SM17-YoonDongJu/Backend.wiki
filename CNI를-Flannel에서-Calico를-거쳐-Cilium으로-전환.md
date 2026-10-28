# CNI를 Flannel에서 Calico를 거쳐 Cilium으로 전환

| 기간 | 2026-09 말(kubeadm 설치) ~ 10-07(부작용 발견) |
|---|---|
| 상태 | 해결(전환 완료). dev/prod 격리용 NetworkPolicy 작성은 남음 |
| 유형 | 전환 |
| 근거 | 이슈 #328·#337 · PR #333 · [Kubernetes](Kubernetes) 페이지의 CNI 변천 기록 |
| 영향 | 전환 중 클러스터 네트워크 중단 시간은 기록 없음. 전환의 부작용으로 시크릿 동기화가 며칠 동안 조용히 실패했다 |

> 세 문장 요약: kubeadm 클러스터의 CNI를 두 번 바꿨다. Flannel은 NetworkPolicy를 지원하지 않아(적용해도 조용히 무시) 2026-09-30에 Calico(eBPF 데이터플레인)로, 플로우 단위 네트워크 관측(Hubble)이 필요해져 10-04에 Cilium(kube-proxy 대체)으로 옮겼다. 전환마다 노드 간 보안그룹 포트와 이전 CNI의 잔재가 발목을 잡았고, 패킷 경로의 홉이 늘어 IMDS hop limit이 모자라진 부작용은 사흘 뒤에야 드러났다.

|  | Flannel | Calico(eBPF) | Cilium |
|---|---|---|---|
| NetworkPolicy | 지원 안 함(조용히 무시) | 지원 | 지원. 전환 후 Redis 정책 동작 확인 |
| 플로우 관측 | 없음 | 부족(관측 요건을 못 채움) | Hubble. 처리 플로우 약 38/s 유입 확인 |
| kube-proxy | 사용 | 기록 없음 | 대체(`kubeProxyReplacement`). DaemonSet은 롤백용으로 스케줄만 막음 |
| 성능(지연·처리량) | 측정하지 않음 | 측정하지 않음 | 측정하지 않음 |

<p align="center"><img src="images/kubernetes/cilium-status.png" width="80%" alt="cilium status 출력: Cilium·Operator·Envoy·Hubble Relay가 모두 OK이고 클러스터 파드 19개를 Cilium이 관리하는 모습"></p>
<p align="center"><sub>전환 후 control-plane에서 본 <code>cilium status</code>. 에이전트·operator·Hubble Relay가 OK이고, 클러스터 파드 19개 전부를 Cilium이 관리한다</sub></p>

## 1. 증상과 영향

전환 자체는 장애 대응이 아니라 요건 변화에 따른 결정이었다.

- **Flannel의 한계**: NetworkPolicy를 지원하지 않는다. 정책을 적용해도 에러 없이 무시된다. dev/prod 네트워크 격리가 요건이 되면서 탈락했다.
- **Calico의 한계**: 정책은 해결됐지만 플로우 단위 네트워크 관측이 부족했다. 어떤 파드가 어디로 보낸 패킷이 왜 떨어졌는지 보려면 Hubble 같은 도구가 필요했다.

전환 중과 직후에 만난 문제는 이렇다. 각 항목의 확인·조치 절차는 [Kubernetes 런북](Kubernetes-Runbook)에 있다.

| 시기 | 증상 | 영향 |
|---|---|---|
| Calico 전환 | calico-node가 계속 0/1 | 해당 노드 파드 네트워크 미준비 |
| Cilium 전환 | operator가 Pending, agent가 CRD를 기다리며 멈춤 | Cilium이 올라오지 않음 |
| Cilium 전환 | 워커 재부팅 후 containerd가 컨테이너를 못 만듦 | 일반 워커가 한 대라 그 위 앱 전체가 멈춤 |
| Cilium 전환 후 | 노드·파드는 정상인데 시크릿 동기화만 실패 | Secrets Manager 값 변경이 클러스터에 반영되지 않음. 알림 없음 |

## 2. 타임라인

| 날짜 | 사건 |
|---|---|
| 09 말 | kubeadm 설치. CNI는 Flannel(k3s 때와 같은 VXLAN이라 보안그룹을 그대로 씀). 정확한 날짜 기록 없음 |
| 09-30 | Calico(eBPF 데이터플레인)로 전환 |
| 10-04 | Cilium 1.20.2로 전환. Hubble(relay·UI·metrics) 활성화. SecretStore 상태가 이 시각(09:10)에 실패로 바뀜 |
| 10-04 | PR #333 머지. Cilium·Hubble 대시보드 3종과 CNI 알림 룰 2종 추가 |
| 10-07 | 이슈 #337에서 시크릿 동기화 실패와 IMDS hop limit 원인 확인, 3으로 올려 해소 |

## 3. 측정과 가설

**질문 1**: Cilium으로 바꾼 뒤 서비스 경로와 관측이 정상인가?

- **예측**: 에이전트·Hubble 메트릭이 모든 노드에서 수집되고, 외부 경로와 NetworkPolicy가 그대로 동작한다.
- **실험과 결과(PR #333)**:
  - 중앙 Prometheus에서 `cilium-agent`·`hubble-metrics` 잡이 두 노드 모두 up=1이었다. 워커 쪽은 처음엔 수집되지 않았고, 메트릭 포트(9962\~9965)를 보안그룹에 연 뒤 해소됐다.
  - `hubble_flows_processed_total`이 약 38/s로 들어왔다.
  - dev API `/v3/api-docs` 200, Traefik NodePort 경로, Redis NetworkPolicy가 동작했다.

**질문 2**: 전환 사흘 뒤 시크릿 동기화가 왜 실패하고 있었나?

- **가설**: 파드가 노드 IAM 자격증명을 받지 못한다.
- **예측**: 파드에서 IMDS를 직접 호출하면 실패한다.
- **실험**: 파드에서 IMDS를 직접 호출했다. GET은 401로 응답이 왔고(네트워크는 닿음), IMDSv2 토큰을 받는 PUT은 응답이 없었다.
- **결과**: hop limit은 PUT 응답의 IP TTL을 제한하는 값이다. 당시 값 2로는 파드 → 노드 → IMDS 경로에서 응답이 돌아오지 못했다. 3으로 올리자 즉시 토큰 발급이 됐다.
- **인과 판단**: SecretStore가 실패로 바뀐 시각(10-04 09:10)이 Cilium 전환 시점과 겹친다. 데이터플레인이 바뀌며 홉이 하나 늘었다고 **추정**한다. 다만 마지막 동기화 성공은 그보다 앞선 10-01 무렵이라는 기록도 있어서, 실패 전체를 Cilium 탓으로 확정할 근거는 없다.

**질문 3**: 전환 전후 네트워크 성능이 달라졌나?

- 측정하지 않았다. 전환 전 기준선도 남기지 않았다.

## 4. 원인

전환의 이유는 1절에 적었다. 여기서는 전환 중 문제들의 원인을 나눈다.

**근본 원인**: CNI는 노드 간 보안그룹 포트, 노드 컨디션·taint, 커널 모듈, 패킷 경로의 홉 수까지 클러스터 밖 설정과 맞물려 있다. 그런데 이 설정들은 손으로 관리됐고, CNI를 바꿀 때 함께 확인할 목록이 없었다.

**트리거와 개별 원인**

| 문제 | 원인 |
|---|---|
| calico-node 0/1 | Typha 포트가 노드 간 보안그룹에 없었고, operator 설정의 BGP가 기본값(켜짐)이라 readiness가 BIRD를 요구했다 |
| Cilium operator Pending | Calico가 철거되며 남긴 `NetworkUnavailable` 노드 컨디션 taint를 operator가 견디지 못했다. 이 버전은 CRD 등록을 operator가 맡아서 agent도 같이 멈췄다 |
| 워커 재부팅 후 컨테이너 생성 실패 | 반쯤 진행된 커널 업그레이드로 `/boot`에 커널 파일이 없어 예전 커널로 부팅됐고, overlay 모듈 로드가 실패했다. Cilium 탓이 아니다 |
| 시크릿 동기화 실패 | 파드 → IMDS 경로 홉이 늘어 hop limit 2가 모자랐다(위 추정) |

## 5. 검토한 선택지

결정 요인은 다음과 같았다.

- NetworkPolicy를 실제로 집행할 것(dev/prod 격리 요건)
- 플로우 단위로 네트워크를 관측할 것
- 보안그룹을 크게 바꾸지 않을 것

| 선택지 | 장점 | 단점 | 결과 |
|---|---|---|---|
| Flannel 유지 | k3s 때와 같은 VXLAN이라 보안그룹을 그대로 쓴다 | NetworkPolicy를 무시한다 | 대체(09-30) |
| Calico(eBPF 데이터플레인) | NetworkPolicy를 지원한다 | 플로우 단위 관측이 부족하다. Typha 포트 등 보안그룹 추가가 필요하다 | 대체(10-04) |
| Cilium(eBPF, kube-proxy 대체) | NetworkPolicy와 Hubble 플로우 관측을 함께 얻는다 | 헬스체크(4240)·Hubble(4244)·메트릭(9962\~9965) 포트를 새로 열어야 한다 | **채택** |

kube-proxy DaemonSet은 지우지 않고 스케줄만 막았다. Cilium을 되돌려야 할 때 한 줄로 되살리기 위해서다.

## 6. 조치

| 변경 | 설명 |
|---|---|
| 클러스터 작업(레포 밖) | Cilium 1.20.2, `kubeProxyReplacement`, VXLAN. 보안그룹은 VXLAN 8472를 재활용하고 4240·4244·9962\~9965를 추가. Calico CRD 31종 정리 |
| operator toleration | `NetworkUnavailable` taint를 견디도록 추가 |
| 워커 커널 | 커널 재설치와 initramfs 재생성 후 재부팅 |
| PR #333 | Cilium 에이전트·Hubble 메트릭·네트워크 개요 대시보드 3종, `CiliumAgentDown`(critical)·`HubbleDropsHigh`(warning) 알림 룰 추가. Hubble 메트릭에서 IP 라벨은 뺌(중앙 Prometheus 메모리 512m 대비 카디널리티 부담) |
| 이슈 #337 | 모든 노드의 IMDS hop limit을 3으로 |
| 이후 | Cilium values를 레포로 옮겨 Argo CD 수동 Sync 대상으로 둠([Helm 3과 4의 렌더링 차이](Helm-3과-4의-렌더링-차이를-리소스-단위-대조로-잡고-애드온을-Argo-CD로-이전)) |

`HubbleDropsHigh`는 드롭이 전혀 없으면 시계열 자체가 없어 NoData를 OK로 둔다. 에이전트 크래시루프는 기존 파드 크래시루프 룰이 이미 잡아서 따로 두지 않았다.

## 7. 검증

- 3절 질문 1의 결과가 전환 후 검증이다. 두 노드 모두 에이전트·Hubble 메트릭 수집 정상, 서비스 경로와 NetworkPolicy 정상.
- 위 그림처럼 `cilium status`에서 클러스터 파드 19개 전부를 Cilium이 관리했다.
- IMDS hop limit을 3으로 올린 뒤 SecretStore가 `store validated`로 바뀌었다.
- 성능 비교는 측정하지 않았다. 다시 잰다면 같은 부하 시나리오로 Pod 간 지연과 처리량을 CNI 전후에 비교해야 하는데, 전환 전 기준선이 없어서 지금은 비교할 수 없다.

## 8. 회고

**잘된 점**
- 전환과 함께 관측(대시보드·알림 룰)을 레포에 남겼다. 다음 전환 때 같은 패널로 전후를 비교할 수 있다.
- kube-proxy를 지우지 않고 스케줄만 막아 롤백 경로를 남겼다.

**아쉬운 점**
- 전환마다 보안그룹 포트를 사후에 하나씩 열었다. CNI별 포트 목록을 먼저 확인했어야 했다.
- 전환의 부작용(IMDS 홉)이 사흘 뒤 다른 작업을 하다 우연히 드러났다. 노드 Ready·파드 Running만 보는 검증으로는 AWS SDK 호출 실패를 잡을 수 없었다.
- 성능 기준선을 남기지 않았다.

**운이 좋았던 점**
- dev 환경에서 겪었다. prod는 아직 compose라 영향 밖이었다.
- 시크릿 동기화가 실패하는 동안 이미 만들어진 Secret은 그대로 남아 앱은 계속 돌았다.

**다음에 한다면**
- CNI를 바꾸기 전에 확인 목록을 만든다. 노드 간 보안그룹 포트, 이전 CNI가 남기는 노드 컨디션·taint와 CRD, 커널 상태, 파드에서의 IMDSv2 토큰 발급까지 넣는다.
- 전환 전후로 같은 부하 시나리오를 돌려 기준선을 남긴다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| dev/prod 격리용 NetworkPolicy 작성 | 예방 | 미착수 | — |
| L7(httpV2) 메트릭: 파드에 L7 가시성 어노테이션 적용 여부 결정 | 탐지 | 보류 | PR #333 후속 |
| 노드 인스턴스 속성(IMDS hop limit)과 노드 간 보안그룹 포트를 빈 클러스터 재구축 리허설 확인 목록에 넣기 | 예방 | 미착수 | — |
| 시크릿 동기화 실패를 알림으로 받기 | 탐지 | 기록 없음 | — |

## 참고

- 이슈 #328(클러스터 관측성), #337(ECR 토큰과 IMDS hop limit)
- PR #333(Cilium 전환에 따른 Hubble 대시보드·CNI 알림 룰)
- [Kubernetes](Kubernetes)의 "CNI 변천" · [Kubernetes 런북](Kubernetes-Runbook)의 Calico·Cilium·IMDS 항목 · [Decision-Log](Decision-Log)
