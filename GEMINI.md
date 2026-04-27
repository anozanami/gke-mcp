이 문서는 **yourssu-morupark** 프로젝트의 인프라 관리 및 유지보수를 위한 에이전트 전용 지침서이다. 모든 작업은 이 지침을 최우선으로 준수해야 한다.

## 1. 프로젝트 개요 (Context)

- **프로젝트명:** yourssu-morupark
- **서비스 성격:** 대규모 트래픽을 처리하는 실시간 티켓팅 시스템
- **목표:** 고가용성 유지, 티켓 중복 발급 방지, 대기열 지연 최소화
- **네임스페이스:** `morupark-prod` (GKE 내 모든 리소스는 이 네임스페이스를 기준으로 관리함)

## 2. 기술 스택 및 아키텍처 (Technical Stack)

- **Infrastructure:** **Google Kubernetes Engine (GKE)**
- **Runtime:** **Spring Boot 3.x (Java/Kotlin)**
- **Messaging:** **Apache Kafka** (이벤트 기반 티켓 발행 및 데이터 동기화)
- **Storage/Cache:** **Redis** (실시간 대기열 관리 및 분산 락 구현)
- **Provisioning:** **Terraform** (IaC 기반 인프라 관리)

## **3. 운영 우선순위 (Monitoring & Ops Priorities)**

### **3.1 Redis 상태 모니터링 (최우선순위)**

티켓팅 대기열과 락 시스템의 핵심이므로 **Redis** 의 상태를 가장 먼저 점검한다.

- **Memory Usage:** Eviction 발생 여부 확인.
- **Latency:** 응답 지연 $L$ 이 $10ms$ 이상 발생 시 즉시 보고.
- **Connection:** 대량 접속 시 **Connection Pool** 포화 상태 확인.

### 3.2 Kafka 이벤트 흐름 점검

데이터 정합성과 티켓 발행 순서를 위해 **Kafka** 를 모니터링한다.

- **Consumer Lag:** 특정 토픽의 **Lag** 가 급증할 경우 **Spring Boot** 컨슈머의 스케일 아웃을 검토.
- **Broker Health:** **GKE** 내 **Kafka Pod** 의 자원 할당량 및 디스크 **IO** 상태 확인.

### 3.3 GKE 워크로드 관리

- **HPA:** 트래픽 급증 시 **Spring Boot** 애플리케이션의 **HPA** 작동 여부 감시.
- **Resource Limits:** **CPU/Memory** 가 **Limit** 에 도달하여 **OOMKill** 이 발생하는지 주기적 확인.

## 4. 안전 가드레일 및 금지 명령 (Guardrails)

- **파괴적 작업 금지:** `kubectl delete`, `terraform destroy`, `gcloud container clusters delete` 와 같은 삭제 명령어는 반드시 사용자에게 계획을 보고하고 **명시적인 승인** 을 얻은 뒤 실행한다.
- **Surgical Changes:** 기존 매니페스트 수정 시 해당 부분만 최소한으로 수정하며, 스타일(인덴트, 주석 등)을 유지한다.
- **No Force Push:** **Git** 작업 시 `push --force` 는 하드 차단한다.

## 5. 장애 대응 워크플로우 (Troubleshooting)

1. **상황 파악:** **GKE MCP** 를 사용하여 `morupark` 네임스페이스의 전체 **Pod** 상태를 조회한다.
2. **원인 분석:** 장애가 의심되는 **Pod** 의 로그(`kubectl logs`)와 이벤트(`kubectl describe`)를 분석한다.
3. **보고:** 분석된 원인과 해결 방안(예: 리소스 증설, 재배포 등)을 사용자에게 요약 보고한다.
4. **조치:** 사용자의 승인 하에 수정 사항을 적용한다.