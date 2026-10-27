# 타깃은 UP인데 컨테이너 메트릭이 비어 있던 일

| 기간 | 2026-07-23 ~ 07-25 (첫 기록 ~ 해결) |
|---|---|
| 상태 | 해결 |
| 유형 | 버그 |
| 근거 | 이슈 #88 · PR #138 · PR #153 |
| 영향 | dev Grafana의 컨테이너별 패널(Cadvisor 대시보드, 비용 최적화 대시보드)이 No data였다. 서비스 영향은 없다 |

> 세 문장 요약: Prometheus에서 cAdvisor 타깃은 `up`이었는데 컨테이너별 메트릭은 하나도 없었다. 서버의 Docker가 containerd 이미지 스토어를 쓰고 있어 구버전 cAdvisor가 classic 전용 레이어 경로를 읽다 실패했고, 그 실패가 컨테이너 등록 전체를 무너뜨렸다. 메트릭 플래그 우회가 효과 없다는 걸 확인한 뒤, 운영 설정을 건드리지 않고 일회용 컨테이너로 버전별로 실험해 v0.55.1로 이미지 태그만 올렸다.

|  | 전 (v0.49.1) | 후 (v0.55.1) |
|---|---|---|
| `count(container_memory_working_set_bytes{name=~".+"})` | 결과 없음 | 값이 나옴. 정확한 수는 기록 없음 |
| `failed to identify the read-write layer` 로그 | 컨테이너 수만큼 반복 | 0 (일회용 컨테이너 실험) |
| 컨테이너 이름 라벨 | 없음 | 정상 |

## 1. 증상과 영향

dev 서버에 Prometheus + Grafana를 올리고 컨테이너 메트릭을 보려고 cAdvisor를 붙였다(이슈 #88). Prometheus Targets 화면에서 cAdvisor·node-exporter·백엔드 타깃은 모두 `up`이었다. 그런데 Grafana의 컨테이너별 패널은 CPU도 메모리도 비어 있었다.

컨테이너 메트릭이 있는지 직접 쿼리해도 결과가 없었다.

```bash
curl -sG localhost:9090/api/v1/query \
  --data-urlencode 'query=count(container_memory_working_set_bytes{name=~".+"})'
# 결과 없음
```

모니터링을 처음 세우는 중이라 이 메트릭에 기대는 알림은 아직 없었다. 컨테이너별 비용 판단(어느 컨테이너가 메모리를 얼마나 쓰나)을 할 수 없는 상태가 이어졌다. 처음 발견한 날짜는 기록 없음. 첫 기록은 PR #138(07-23)이다.

## 2. 타임라인

| 날짜 | 사건 |
|---|---|
| 07-06 | Prometheus + Grafana·cAdvisor 셋업 이슈 생성 (이슈 #88) |
| 07-23 | 원인을 컨테이너별 디스크 수집으로 보고 `--enable_metrics` allowlist로 우회 (PR #138) |
| 07-23 ~ 07-25 | 배포 후에도 같은 에러가 계속 난다는 것을 확인. 마운트 제거도 시도했으나 실패 |
| 07-25 | 일회용 컨테이너로 버전별 실험, v0.55.1로 범프하고 #138 우회를 걷어냄 (PR #153) |
| 07-28 | 셋업 이슈 종료 (이슈 #88) |

## 3. 측정과 가설

### 기준선

- 타깃 상태: `up`
- 컨테이너 메트릭 수: 0 (위 쿼리 결과 없음)
- cAdvisor 로그: 컨테이너마다 다음 에러가 반복

```
Failed to create existing container: /system.slice/docker-<id>.scope:
failed to identify the read-write layer ID for container "<id>".
- open /rootfs/var/lib/docker/image/overlayfs/layerdb/mounts/<id>/mount-id:
  no such file or directory
```

### 가설 1: 레이어 경로가 없는 건 이미지 스토어 차이 때문이다

- 예측: Docker의 스토리지 드라이버가 classic `overlay2`가 아닐 것이다.
- 실험: `docker info --format '{{.Driver}}'`
- 결과: `overlayfs`. containerd 이미지 스토어였다. 이 모드에서는 레이어 관리를 containerd에 넘기므로 `image/…/layerdb` 경로가 없다. `daemon.json`을 따로 건드린 적은 없었고, 설치한 Docker 버전의 기본값으로 보인다. 채택.

### 가설 2: 디스크 메트릭만 끄면 레이어 조회를 피할 수 있다 (틀린 가설)

- 예측: `--enable_metrics`에서 `disk`를 빼면 에러가 사라지고 CPU·메모리는 돌아온다.
- 실험: `--enable_metrics=cpu,cpuLoad,diskIO,memory,network,oom_event`로 배포하고(PR #138), `docker inspect`로 플래그가 실제로 들어간 것까지 확인했다.
- 결과: 같은 에러가 계속 났다. 레이어 조회는 어떤 메트릭을 켜든 컨테이너 핸들러를 만드는 시점에 일어난다. 기각.

### 가설 3: `/var/lib/docker`를 못 읽게 하면 조회를 건너뛴다 (틀린 가설)

- 실험: 해당 마운트를 뺐다.
- 결과: 안 됐다. 기각.

### 가설 4: 새 버전 cAdvisor는 containerd 이미지 스토어를 처리한다

- 예측: 최신 버전에서는 레이어 에러가 0이고 컨테이너 이름 라벨이 붙는다.
- 실험: 운영 컨테이너와 같은 볼륨 구성으로, 임시 포트를 연 일회용 컨테이너를 버전별로 띄웠다. 판정은 두 가지였다.

```bash
docker logs cadvisor-test 2>&1 | grep -c 'failed to identify the read-write layer'   # 0이어야 성공
curl -s localhost:8081/metrics | grep -o 'name="/*<컨테이너 접두어>[a-z0-9-]*"' | sort -u   # 이름이 나와야 성공
```

| 버전 | 레이어 에러 | 컨테이너 이름 라벨 |
|---|---|---|
| v0.49.1 (+allowlist) | 다수 | 없음 |
| v0.52.1 | 39건 이상 | 없음 |
| v0.55.1 | 0 | 정상 |

- 결과: 채택. 최신 태그는 레지스트리 태그 목록으로 확인했다. 실패한 버전보다 낮은 버전은 시도하지 않았다. 고친 내용은 새 버전에 들어가지 구버전에 소급되지 않기 때문이다.

## 4. 원인

**근본 원인**: 구버전 cAdvisor(v0.49.1)는 컨테이너를 등록할 때 classic `overlay2`의 `layerdb` 경로에서 읽기·쓰기 레이어를 찾는다. containerd 이미지 스토어를 쓰는 호스트에는 그 경로가 없어 등록이 실패하고, 등록이 실패한 컨테이너는 디스크뿐 아니라 CPU·메모리까지 통째로 메트릭이 나오지 않는다.

**트리거**: 새로 설치한 Docker가 containerd 이미지 스토어를 기본으로 썼다.

**왜 늦게 알아챘나**: 타깃 `up`은 "cAdvisor 프로세스가 살아 응답했다"는 뜻이다. 응답 안에 컨테이너 메트릭이 있는지는 따로 확인해야 한다. 타깃 상태와 데이터 정합성은 별개였다.

## 5. 검토한 선택지

결정 요인: 영향 범위가 작을 것(같은 호스트에 백엔드·워커가 함께 떠 있다), 다운타임이 없을 것, 컨테이너별 지표를 포기하지 않을 것.

| 선택지 | 장점 | 단점 | 결과 |
|---|---|---|---|
| `--enable_metrics`로 디스크 수집 제외 | 설정 한 줄 | 효과 없음(가설 2). 성공했어도 컨테이너별 디스크 사용량은 포기 | 폐기 (PR #138 → #153에서 제거) |
| Docker를 classic 이미지 스토어로 되돌림 (`"features": {"containerd-snapshotter": false}`) | cAdvisor 버전과 무관하게 동작 | 데몬 재시작, 전 이미지 re-pull, 컨테이너 재생성. 다운타임 | 예비 카드로 남김 |
| cAdvisor 버전 업 | 이미지 태그만 바뀐다. 호스트 무변경 | 어느 버전부터 되는지 실험이 필요 | 채택 (PR #153) |

## 6. 조치

| PR | 내용 |
|---|---|
| PR #138 | `--enable_metrics` allowlist 우회 (효과 없음) |
| PR #153 | `gcr.io/cadvisor/cadvisor:v0.49.1` → `v0.55.1`, #138의 `command` 제거. 볼륨 다섯 개는 유지해 컨테이너별 디스크 메트릭도 복구 |

당시 CD는 백엔드 컨테이너만 재시작했기 때문에, 머지 뒤 cAdvisor 컨테이너는 서버에서 한 번 수동으로 재생성했다. Docker 설정은 한 줄도 바꾸지 않았다.

## 7. 검증

- 일회용 컨테이너 실험에서 v0.55.1의 레이어 에러 0, 이름 라벨 정상(위 표).
- 배포 후 확인 절차는 PR #153에 적혀 있다: cAdvisor 로그에서 `Failed to create existing container`가 사라지는지, 위 `count(...)` 쿼리 값이 0보다 큰지. 이 확인의 실제 결과 값은 기록 없음. 이후 회고 글(07-25)이 "해결"로 정리했다.

## 8. 회고

**잘된 점**
- 운영 컨테이너를 바꿔 가며 시험하지 않고 일회용 컨테이너로 판정했다. 원인과 결과가 섞이지 않았다.
- 판정 기준을 두 줄(에러 수, 이름 라벨)로 미리 정했다.
- 영향 범위가 작은 카드(이미지 태그)부터 썼다. 호스트를 뜯는 카드는 쓰지 않아도 됐다.

**아쉬운 점**
- PR #138은 원인을 맞게 짚었지만 우회가 실제로 통하는지 확인하기 전에 머지했다. "플래그가 들어갔다"를 확인한 것과 "에러가 사라졌다"를 확인한 것은 다르다.
- 이슈 #88의 완료 조건이 "모든 scrape target이 UP"이었다. 이 조건은 이번 문제를 잡지 못한다.
- 배포 후 실제 메트릭 수를 남기지 않았다.

**운이 좋았던 점**
- 수정이 이미 최신 버전에 들어가 있었다. 아니었다면 다운타임이 있는 Docker 설정 변경을 해야 했다.

**다음에 한다면**
- exporter를 붙일 때 완료 조건을 "타깃 UP"이 아니라 "기대한 시계열이 기대한 라벨로 들어온다"로 쓴다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| 다른 인스턴스(배치·ETL 서버)에도 node-exporter·cAdvisor 배포 | 탐지 | 열림 | 이슈 #257 |
| "타깃 UP인데 데이터 없음"을 잡는 룰(기대 시계열 부재 감지) | 탐지 | 기록 없음 | — |

## 참고

- 이슈 #88 · PR #138 · PR #153 · 이슈 #257
- [Kubernetes](Kubernetes) · [Troubleshooting-Index](Troubleshooting-Index) · [Decision-Log](Decision-Log)
- 이후 변경: dev 백엔드가 Kubernetes로 이주한 뒤 별도 cAdvisor 컨테이너는 없다. 컨테이너 지표는 kubelet에 내장된 cAdvisor를 kube-prometheus-stack이 수집하고(이슈 #328), 구 docker 호스트용 Cadvisor 대시보드(14282)는 No data로 은퇴했다.
