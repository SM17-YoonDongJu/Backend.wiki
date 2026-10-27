**[Home](Home)**

- [프로젝트 개요](Project-Overview)
- [위키 작성 가이드](Wiki-Guide)

**성능 · 부하테스트**
- [사건번호 락 경합](사건번호-발급-락-경합으로-처리량-붕괴)
- [HikariCP 풀과 RDS CPU](HikariCP-풀-확대로는-풀리지-않은-RDS-CPU-한계)
- [k6 401 폭주](k6-부하테스트-401-폭주를-VU별-토큰-재주입으로-해결)
- [채팅 구독 거절과 1002](채팅-구독-거절이-WebSocket-연결-전체를-끊던-문제)

**데이터 · API 계약**
- [core 스키마 통일](스키마-미지정-마이그레이션이-배포를-깨뜨려-core-스키마로-통일)
- [리포트 무음 정지](AI-워커가-남긴-상태를-소비하지-않아-리포트가-무음으로-멈춤)
- [OpenAPI camelCase 드리프트](OpenAPI-프로퍼티명이-camelCase로-문서화돼-실제-응답과-어긋남)
- [OpenAPI 상태코드 드리프트](OpenAPI-응답-상태코드가-전부-200으로-문서화됨)

**인증 · 메시징**
- [RTR 동시 재발급](Refresh-토큰-동시-재발급-경쟁을-Lua-원자-CAS로-해결)
- [탈퇴 dual-write와 아웃박스](회원-탈퇴의-dual-write를-트랜잭셔널-아웃박스로-해결)
- [Kafka → MSK → SQS](OCR-트리거-브로커를-Kafka에서-MSK를-거쳐-SQS로-전환)

**배포 · 관측성**
- [초록불 배포, 죽은 컨테이너](배포는-초록불인데-컨테이너가-계속-재시작되던-일)
- [조용히 실패한 트레이싱](Spring-Boot-4에-트레이싱을-붙이다-세-번-조용히-실패한-일)
- [비어 있던 컨테이너 메트릭](타깃은-UP인데-컨테이너-메트릭이-비어-있던-일)
- [pgAudit 감사 범위](pgAudit-감사-로그-범위를-두-번-고친-일)

**Kubernetes**
- [CNI 전환](CNI를-Flannel에서-Calico를-거쳐-Cilium으로-전환)
- [GitHub App 키 사고](GitHub-App-키를-지워-dev-배포가-멈추고-조직-시크릿으로-통합)
- [Helm 3/4와 Argo CD 이전](Helm-3과-4의-렌더링-차이를-리소스-단위-대조로-잡고-애드온을-Argo-CD로-이전)
- [레포 밖 클러스터 상태](클러스터-상태가-레포-밖에-있어서-잃어버린-것들)
- [Traefik 타입과 열린 actuator](GitOps-이전-중에-드러난-Traefik-서비스-타입-오류와-외부에-열린-actuator)

**Kubernetes**
- [구성](Kubernetes)
- [런북](Kubernetes-Runbook)

**레퍼런스**
- [결정 로그](Decision-Log)
- [용어집](Glossary)
- [짧은 트러블슈팅 모음](Troubleshooting-Index)
