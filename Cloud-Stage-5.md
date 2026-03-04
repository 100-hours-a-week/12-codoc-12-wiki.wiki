# [CODOC] kubeadm 오케스트레이션 설계 계획

## 0. 범위와 고정 가정
- 대상 서비스: 코독(CODOC), 모바일 중심 코딩테스트 학습 플랫폼
- 설계 범위: `dev`, `prod`
- 목표 가용성: `SLO 99.5%` (월 허용 다운타임 약 3시간 39분)
- 예산 가이드: 월 `70만원 이하`
- 운영 조직: 클라우드 2명, 백엔드 2명, AI 2명
- AI 처리: RunPod 외부 호출(비동기) 유지
- 네트워크 원칙: `VPC/ALB/NAT` 외 전 구성요소 Private

---

## 1. 서비스 특성 요약
### 1.1 서비스 정의
코독은 코딩테스트 문제의 정답 도출보다, 문제를 읽고 해석하는 사고 과정을 훈련하는 퀴즈형 학습 플랫폼이다.

### 1.2 트래픽 특성
- DAU: 약 100
- 동시 활성 사용자: 약 30
- 평균 세션: 17분
- 사용자 1인 평균 요청: 약 70
- 평균 RPS: 약 4
- 피크 시간: 출퇴근, 이벤트(20:00)

### 1.3 기능 범위
- 단기: v1~v2 (학습/추천/리포트)
- 포함: v3 실시간 기능(기습 퀴즈, 오픈채팅)까지 고려

---

## 2. 왜 kubeadm인가
- 서비스 성격상 이벤트 시간대(특히 20:00) 스파이크 대응이 필요하다.
- GitHub Actions 중심 배포를 유지하면서, 장애 복구와 배치 정책을 워크로드 단위로 통합해야 한다.
- kubeadm은 제어평면 및 네트워크를 직접 통제할 수 있어, 저비용 구간에서 운영 유연성이 높다.

요약하면, 코독은 "작은 트래픽 + 이벤트성 스파이크 + AI 혼합 워크로드" 구조이므로, kubeadm 기반의 경량 고가용성 설계가 적합하다.

---

## 3. 목표 아키텍처

### 3.1 논리 구성
- FE: React
- BE: Spring Boot
- AI: FastAPI + RAG/LangGraph
- Data:
  - RDS(MySQL)
  - PostgreSQL (분석/보조 저장소 용도)
  - Qdrant(Vector DB)

### 3.2 트래픽 흐름
1. 사용자 요청: `Client -> ALB -> Nginx Ingress -> FE/BE`
2. 일반 데이터: `BE -> RDS(MySQL) / PostgreSQL`
3. AI 요청: `BE -> AI(FastAPI) -> RunPod(비동기) -> callback -> BE 저장`
4. 벡터 검색: `AI -> Qdrant`

### 3.3 아키텍처 다이어그램 (Mermaid)
```mermaid
flowchart LR
    U[User Mobile/Web] --> DNS[Route53/DNS]
    DNS --> ALB[Public ALB]
    ALB --> ING[Nginx Ingress Controller]
    ING --> FE[FE Pod - React]
    ING --> BE[BE Pod - Spring Boot]

    BE --> MYSQL[(RDS MySQL)]
    BE --> PG[(PostgreSQL)]
    BE --> AI[AI Pod - FastAPI]
    AI --> QDR[(Qdrant)]
    AI --> RUNPOD[RunPod LLM]
    RUNPOD -->|async callback| BE

    GH[GitHub Actions] --> REG[ECR/Registry]
    GH --> K8S[Kubernetes API]
    REG --> FE
    REG --> BE
    REG --> AI
```

### 3.4 앱 우선 배포 원칙
"앱 먼저, DB 안정화 후 확장" 원칙 적용:
1. FE/BE/AI 앱 계층을 먼저 표준화
2. 이후 DB 및 벡터DB 운영정책(백업/복구/권한)을 강화

---

## 4. 클러스터 토폴로지

### 4.1 dev
- Control Plane 1대
- Worker 2대
- 목적: 기능 검증, 배포 파이프라인 검증, 부하 리허설

### 4.2 prod (초기)
- Control Plane 1대
- Worker 2대 (Multi-AZ)
- Ingress Controller 2 replicas
- FE/BE/AI 최소 2 replicas

### 4.3 prod (확장 트리거)
아래 중 1개라도 충족하면 확장:
- 이벤트 피크 시 p95 지연이 2주 연속 목표 초과
- Worker 평균 CPU 70% 이상 지속(15분+)
- 월 2회 이상 수동 장애 개입 발생

확장 순서:
1. Worker 3~4대로 확장
2. AI 전용 노드풀 분리(taint/toleration)
3. 필요 시 Control Plane 3대로 HA 전환

### 4.4 prod 토폴로지 다이어그램 (Mermaid)
```mermaid
flowchart TB
    subgraph PUBLIC[Public Subnet]
        ALB[ALB]
        NAT[NAT Gateway]
    end

    subgraph PRIVATE_APP[Private App Subnet]
        CP[Control Plane x1]
        W1[Worker AZ-A]
        W2[Worker AZ-C]
        ING1[Ingress Pod #1]
        ING2[Ingress Pod #2]
        FE1[FE Pod]
        FE2[FE Pod]
        BE1[BE Pod]
        BE2[BE Pod]
        AI1[AI Pod]
        AI2[AI Pod]
    end

    subgraph PRIVATE_DATA[Private Data Subnet]
        MYSQL[(RDS MySQL)]
        PG[(PostgreSQL)]
        QDR[(Qdrant)]
    end

    ALB --> ING1
    ALB --> ING2
    ING1 --> FE1
    ING2 --> FE2
    ING1 --> BE1
    ING2 --> BE2
    BE1 --> AI1
    BE2 --> AI2
    BE1 --> MYSQL
    BE1 --> PG
    AI1 --> QDR
    AI2 --> QDR
    AI1 --> NAT
    AI2 --> NAT
```

---

## 5. 네트워크/보안

### 5.1 네트워크
- Public: ALB, NAT Gateway
- Private(App): kubeadm 노드, Ingress, FE/BE/AI
- Private(Data): RDS, PostgreSQL, Qdrant

### 5.2 접근 제어
- SG 체이닝 방식
  - ALB SG -> Worker SG(ingress)
  - Worker SG -> Data SG(DB/Vector)
- 노드 SSH 직접 접근 최소화(운영망 bastion 또는 SSM 권장)

### 5.3 비밀정보
- GitHub Secrets + 런타임 Secret 주입
- DB 계정/토큰은 이미지에 고정 금지

---

## 6. 배포/운영 전략 (GitHub Actions 중심)

### 6.1 CI/CD
- CI: GitHub Actions에서 테스트/빌드/이미지 푸시
- CD: GitHub Actions에서 `kubectl/helm` 배포
- 전략: Rolling Update + readiness/liveness probe

### 6.2 운영 표준
- 리소스 요청/제한 필수 설정
- PodDisruptionBudget으로 최소 가용 파드 보장
- HPA는 BE/AI 우선 적용

### 6.3 이벤트 시간대(20:00) 운영
- 19:50~20:30 선제 스케일 아웃(스케줄 기반)
- 20:30 이후 단계적 축소

---

## 7. 데이터/백업/복구

### 7.1 데이터 계층 원칙
- 트랜잭션 중심: RDS(MySQL)
- 보조/분석성 워크로드: PostgreSQL
- 임베딩/유사도 검색: Qdrant

### 7.2 백업
- etcd 스냅샷: 6시간 주기, S3 백업
- RDS: 자동 백업 + PITR
- PostgreSQL/Qdrant: 일일 스냅샷 및 주간 복구 리허설

### 7.3 복구 목표
- RTO: 2시간 이내
- RPO: 15분 이내(핵심 데이터)

---

## 8. SLO/관측/알림

### 8.1 SLI/SLO
- 가용성 SLO: 99.5%
- API p95 latency: 500ms 이하(평시)
- 에러율(5xx): 1% 이하

### 8.2 모니터링
- 필수: 노드/파드 자원, API latency, 에러율, 큐 적체, AI 요청 성공률
- 알림 채널: Slack/Discord 등 팀 공용 채널

---

## 9. 단계별 실행안 (1시간 설계 기준)

### Phase 1. 최소 안정화 (즉시)
- kubeadm prod/dev 기본 골격 확정
- FE/BE/AI 2 replicas, PDB, probe 반영
- GitHub Actions 배포 표준화

### Phase 2. 데이터 안정화
- MySQL/PostgreSQL/Qdrant 백업/복구 문서화
- 장애 시나리오 3종 리허설

### Phase 3. v3 대비
- 실시간 퀴즈/채팅 트래픽 분리 경로 설계
- AI 노드풀 분리, 오토스케일 고도화

---

## 10. 남은 결정 사항(오픈 이슈)
1. PostgreSQL의 정확한 역할 경계(분석 전용 vs 운영 일부 포함)
2. v3 실시간 기능에서 메시지 브로커 도입 여부
3. 운영 접근 방식(SSM 중심 vs Bastion 병행)
4. 장기적으로 ArgoCD 도입 여부 (현재는 GitHub Actions 유지)

---

## 11. 결론
코독의 현재 규모와 팀 구조에서는 `kubeadm + GitHub Actions + Private 중심 네트워크` 조합이 비용/운영/확장 균형이 가장 좋다.
우선은 앱 계층 표준화를 먼저 완료하고, 데이터 복구 체계를 강화한 뒤 v3 실시간 기능을 점진적으로 수용하는 순서가 현실적이다.
