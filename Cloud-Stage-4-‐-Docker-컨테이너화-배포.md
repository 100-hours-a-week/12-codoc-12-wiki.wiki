# **1. 도입 배경 및 목적**

코독의 핵심 기능은 아래 3가지이며 모두 **문제 풀이를 기반으로 동작**한다.

1. **문해력**: AI 문제 추천 / 문제 풀이(AI 챗봇·퀴즈·요약) - 사용자 유입
2. **코독이 기습 퀴즈**: 주 1회 이벤트로 재미·학습 루틴 형성 - 사용자 몰입 유지
3. **리포트**: 학습 행동 로그 기반 주 1회 AI 분석 리포트 - 사용자 유실 방지

따라서 최우선 목표는 다음과 같다.

- 문제 풀이 플로우가 **중단되지 않고 빠르게 복구**되는가
- 사용자의 학습 기록/결과 **데이터가 유실되지 않는가**

---

## 1.1 서비스 현황

### 1.1.1 V1 운영 구조 및 구성 요소

코독 서비스는 V1 단계에서 다음과 같은 구조로 운영되고 있다.

- 배포 방식: **단일 EC2 기반 Big Bang 배포 + CI/CD**
- 구성 요소:
    - **Nginx** (정적 파일 서빙 및 Reverse Proxy)
    - **Frontend**: React 정적 빌드
    - **Backend**: Spring Boot
    - **DB**: MySQL
    - **AI 서비스**: FastAPI

| 단계 | MAU (월간 활성 사용자)  |
| --- |------------------|
| V1 | 150명      |
| V2 | 100,000명  |
| V3 | 1,000,000명   |

---

### **1.1.2 현재 배포 환경의 한계**

서비스 기능 확장, AI 파이프라인 고도화에 따라 다음과 같은 한계가 명확해지고 있다.

- 구성 요소 증가에 따른 환경 관리 복잡도 증가
- AI/백엔드/캐시/큐 등 런타임 환경이 달라지므로 버전 충돌 가능성
- 서비스별 독립 배포 및 장애 격리의 어려움
- Scale-Out, 무중단 배포, 오토스케일링 적용이 어려운 구조
- 코독 서비스에서 문제 풀이 도메인은 항상 사용 가능해야 하는 핵심 기능이며  
  동시에 AI 챗봇, AI 추천 문제, 학습 리포트 분석 등 AI 기반 기능이 함께 동작한다.  
  즉, AI 추론이나 배치 작업으로 인한 부하가 발생하더라도 문제 풀이는 영향을 받아서는 안 되는 구조가 요구된다.

그러나 현재 이러한 서비스 특성을 충분히 반영하지 못하고 있으며, 다음과 같은 한계가 존재한다.

#### 1) 운영 환경 불일치
- 로컬/운영 서버 간 런타임 및 라이브러리 버전 차이로  
  **로컬에서는 정상이나 운영에서는 오류가 반복 발생**

#### 2) 서비스 구성 요소 간 의존성 증가
- 단일 서버에 백엔드, AI, 캐시, DB, 메시지 큐가 혼재
- 장애 전파, 독립 배포 불가, 부분 롤백 어려움

#### 3) 3-Tier 구조 미적용에 따른 구조적 한계
- 프론트엔드, 애플리케이션, 데이터 계층이 물리적으로 분리되지 않아  
  확장·장애 격리·리소스 관리 불가

#### 4) 운영 리소스 효율성 저하
- JVM, AI 모델, Redis, DB가 동일 자원 공유하므로 부하가 전파됨

#### 5) 단일 장애 지점(SPOF)
- 단일 EC2 장애 = 전체 서비스 중단
- 배포 시 재기동만으로 서비스 중단

#### 6) 환경변수 및 설정 관리 한계
- API Key, DB 정보 수동 관리 → 보안·누락·불일치 위험

---

## 1.2 다중 인스턴스가 필요한 이유

코독은 V1에서 단일 EC2 기반으로 빠른 MVP 운영을 목표로 했으나,  
서비스 기능 고도화와 사용자 규모 증가를 고려하면 단일 인스턴스 구조는 운영 리스크가 커진다.

- **사용자 규모 증가 및 피크 트래픽 대응 필요**  
  V3에서는 이벤트/출퇴근 등 특정 시간대 트래픽 집중이 발생할 수 있으며, 단일 인스턴스는 Scale-Up 의존도가 높아 비용 대비 효율이 떨어질 수 있다.
- **단일 장애 지점(SPOF) 해소**  
  단일 EC2 장애가 전체 서비스 중단으로 이어지므로, 다중 인스턴스로 가용성을 확보해야 한다.
- **배포/재기동 리스크 분산**  
  Big Bang 재기동 중심 운영은 배포 시 중단이 발생하기 쉬우며, 다중 인스턴스 구조는 순차 교체 및 트래픽 우회로 리스크를 분산할 수 있다.
- **기능 특성상 자원 경합 분리 필요(채팅/AI 등)**  
  WebSocket(연결 유지), AI 호출(외부 API 대기), 배치 작업은 자원 패턴이 달라 단일 인스턴스 혼재 시 경합이 커진다.

---

## 1.3 도커가 필요한 이유

서비스의 컨테이너화는 기존 프로세스 직접 실행 방식 대비 **운영 안정성과 복구 속도를 동시에 개선하는 구조**다.

### 시스템 안정성 강화

- Docker 환경에서는 서비스가 Docker Engine 위의 컨테이너로 실행되기 때문에 인스턴스 reboot 이전에 서비스 단위 restart가 가능하다.
- 컨테이너는 독립된 실행 공간과 자원 경계를 가지므로 하나의 실행 단위에서 발생한 장애가 즉시 인스턴스로 확산되는 것을 일부 차단한다.
- 컨테이너 단위 CPU, Memory 제한을 통해 특정 프로세스의 비정상 동작이 인스턴스 전체 장애로 이어지는 것을 방지하며 이는 기존 구조 대비 **장애 확산을 완화하는 1차 안전망**으로 작동한다.
- 서비스가 종료되더라도 인스턴스가 살아 있다면 컨테이너 재기동,헬스체크를 통해 빠른 복구가 가능하다.

### 환경 통일 및 일관성 확보

- Docker 이미지는 애플리케이션 실행에 필요한 런타임과 라이브러리를 함께 포함하므로 로컬,테스트,운영 환경이 동일하게 유지된다.
- 환경 차이로 인한 오류를 제거할 수 있으며 인스턴스를 서비스 단위로 분리한 구조에서도 서버 교체나 재생성 시 동일한 실행 환경을 즉시 재현할 수 있다.

### 빠른 복구 가능성 확보

- 기존 프로세스 직접 실행 방식에서는 JDK,Python,Node 런타임 버전 변경이 인스턴스 상태 변경으로 이어질 수 있다.
- 컨테이너는 실행 단위로 모듈을 패키징하기 때문에 Docker Engine을 제외하면 런타임 및 라이브러리 의존성을 이미지로 고정할 수 있다.
- 이를 통해 버전 관리 과정에서 발생하는 휴먼 에러를 제거하고 동일 이미지 기반의 빠른 재기동과 복구가 가능해진다.

### **서비스 단위의 운영 책임 분리 (Docker Compose)**

- **운영 자동화 위임:** Docker Compose의 **healthcheck**와 **restart_policy**를 통해 서비스의 생존 및 상태 관리 책임을 엔진에 위임한다.
- **배포 단위의 일관성:** 서비스 실행에 필요한 네트워크, 볼륨, 환경 설정을 하나의 파일(docker-compose.yml)로 정의하여, 인스턴스 환경과 분리된 **독립적인 배포 및 관리 라이프사이클**을 완성한다.

### 1.3.1 다중 인스턴스 도입 및 컨테이너 실행 단위 전환 이유

- 사용자 증가와 이벤트·피크 트래픽에 대응하고, 단일 장애 지점(SPOF)을 제거하기 위해 다중 인스턴스 구조가 필요하다.
- 이때 인스턴스 단위 확장이 아닌 컨테이너 단위 실행으로 전환해야 배포, 확장, 장애 격리를 구조적으로 통제할 수 있다.

---

## 2. 컨테이너 관리 전략

### 2.1 구성 요소별 컨테이너화 전략

### 2.1.1 컨테이너 vs Managed 서비스 구분 기준


코독 서비스에서 가장 중요한 핵심 기능은 다음 세 가지이다.

1. **문해력**: AI 문제 추천, 문제 풀이(요약·퀴즈), AI 챗봇
2. **코독이 기습 퀴즈**: 재미·학습 루틴을 통한 지속성
3. **AI 분석 리포트**: 학습 기록 기반 회고 및 유실 방지

이 세 가지 기능은 모두 **문제 풀이를 중심으로 동작**하며, 서비스 품질은 다음 두 기준에 의해 좌우된다.

- **문제 풀이 플로우가 중단되지 않고 빠르게 복구되는가**
- **사용자의 학습 기록과 결과가 유실되지 않는가**

따라서 본 서비스는 다음 원칙을 기준으로 인프라 구성 요소를 구분한다.

- **실행 계층(문제 풀이, 추천, 챗봇, 이벤트 처리)**  
  → 장애 시 즉시 복구·확장·롤백이 중요하므로 **컨테이너 기반 운영**
- **데이터 계층(학습 기록, 퀴즈 결과, 리포트, 로그)**  
  → 유실 방지와 내구성이 핵심이므로 **Managed 서비스 기반 운영**
- **운영 복잡도가 큰 시스템 요소(DB/큐/캐시 등)**  
  → 휴먼 에러와 장애 리스크를 줄이기 위해 **Managed 우선**
- **비용**  
  → 눈에 보이는 과금보다 장애/운영 인건비와 안정성의 관점으로 판단

---

### **2.1.2 구성 요소별 선택(컨테이너/Managed) 전략**

#### 1) 컨테이너화 대상(실행 계층)
- 장애 발생 시 컨테이너 재기동으로 **문제 풀이 플로우를 즉시 복구**
- **BE API (Spring Boot)**: 핵심 트래픽 처리, 재기동/롤백 최우선
- **AI API (FastAPI)**: 챗봇/추천/VLM 호출 오케스트레이션(무거운 모델은 외부 API/별도 실행 환경)
- **WebSocket(오픈 채팅)**: 연결 트래픽 특성상 필요 시 분리 컨테이너 (미정)

#### 2) Managed 대상
- 데이터 계층
    - **학습 기록·퀴즈 결과·리포트 데이터의 유실을 구조적으로 차단**
    - **RDS(MySQL)**: 사용자/문제/풀이기록/퀘스트/점수 등 핵심 트랜잭션
    - **S3**: 문제 이미지, 리포트 산출물, 정적 프론트 배포(React)
    - **SQS(또는 Managed Queue)**: 리포트/추천 트리거, 이벤트 비동기 처리
    - **Redis(Managed)**: 세션/캐시/랭킹
- 네트워크 계층
    - ALB, NAT Gateway, CloudFront
    - 다중 AZ, 헬스체크, 자동 확장으로 **진입점 및 외부 통신 안정성 확보**

---

## 2.2 이미지 빌드 정책

코독은 **문제 풀이 플로우의 연속성**과 **빠른 복구**를 최우선으로 하여 이미지를 빌드한다.

- **서비스별 독립 Dockerfile**
    - backend, ai, websocket(미정) 분리
    - 컴포넌트 단위 배포·롤백으로 장애 범위 최소화

- **멀티 스테이지 빌드**
    - Build(컴파일) / Runtime(실행) 분리
    - 이미지 크기 감소, 보안 강화, 배포 속도 향상

- **CI 연계**
    - 테스트/정적검사 통과 후에만 이미지 빌드·푸시
    - 불량 이미지 운영 유입 차단


## 2.3 태깅 및 버전 관리 정책

이미지는 **즉시 롤백 가능한 배포 단위**로 관리한다.

- **태그 체계**
    - `service:latest` : 운영 최신
    - `service:v1.0.0` : 릴리스(마일스톤)

- **운영 방식**
    - 기본은 `latest` 사용
    - 장애 시 이전 `v*` 또는 특정 커밋 태그로 즉시 롤백

- **이미지 불변성**
    - 운영 이미지 덮어쓰기 금지, 변경은 항상 새 태그로만 배포
    - 재현성·추적성·장애 분석 용이

---

## 3. 시스템 구성도 및 기술 명세


### 3.1 전체 시스템 구조 개요
<img width=100% alt="초안2 drawio" src="https://github.com/user-attachments/assets/746feba8-e4bd-4231-ab7b-e57606319624" />

코독의 핵심 기능은 모두 **“문제 풀이”를 중심으로 동작**한다.  
따라서 아키텍처의 최우선 목표는 다음 두 가지이다.

- **문제 풀이 플로우가 중단되지 않고 빠르게 복구되는가**
- **학습 기록/결과 데이터가 유실되지 않는가**

이를 만족하기 위해 본 아키텍처는 다음 원칙을 기반으로 설계되었다.

- **3-Tier 구조 분리(프론트/애플리케이션/데이터)**
- **다중 AZ 기반 고가용성**
- **Managed 네트워크 계층을 통한 안정성 확보**
- **컨테이너 기반 실행 계층으로 빠른 복구·확장**

---

## 3.1.1 트래픽 진입 및 프론트 서빙

- 사용자 → **Route 53**
- 정적 프론트(React) → **CloudFront → S3**
    - CloudFront에서 ACM 인증서로 HTTPS 적용
    - S3는 프라이빗으로 유지하고 CloudFront만 접근 허용

---

## 3.1.2 AWS - 네트워크/애플리케이션/데이터 계층

- **Internet Gateway**: 외부 트래픽의 VPC 유입
- **Public Subnet**
    - **ALB**: 외부 트래픽 진입점
    - **NAT Gateway**: Private Subnet의 아웃바운드 통신 보장
- **Private Subnet**
    - **Auto Scaling Group**: Spring Boot(핵심 도메인) 컨테이너 실행 및 수평 확장
- **Data Subnet(Private)**
    - **RDS(MySQL)**: 영속 데이터 저장
    - **Redis(컨테이너)**: 세션/캐시/랭킹 처리

**Public/Private 분리 이유**  
외부 노출은 **ALB/NAT만 허용**하고, 애플리케이션·데이터는 **Private Subnet**에 배치한다.  
이를 통해 DB/캐시의 인터넷 직접 접근을 차단하고 **보안·장애 격리·운영 안정성**을 강화한다.

---

## 3.1.3 GCP - AI 서버

- **Public Subnet**: **HTTPS Load Balancer**
- **Private Subnet**: **Compute Engine(FastAPI / AI 오케스트레이션)**
- **Private Subnet(데이터)**: **Qdrant**, **Redis**
- AWS 백엔드가 GCP AI 엔드포인트를 호출하여 **챗봇/추천/리포트/VLM 파이프라인**을 수행

---

# 3.2 구성요소 설명 및 사용 근거

코독은 “문제 풀이 기반 서비스”이므로, 트래픽 급증·장애·배포 상황에서도  
**문제 풀이 플로우가 끊기지 않는 구조**가 핵심이다.

이에 따라 본 설계는 다음 세 가지를 기준으로 구성 요소를 선택한다.

- **외부 진입·확장·복구가 표준화된 Managed 네트워크 계층**
- **실행 계층의 컨테이너화**
- **데이터 계층의 영속성 보장**

---

## 3.2.1 3-Tier 아키텍처 적용

### (1) 프론트엔드 계층
- **CloudFront + S3**
- 역할: 정적 자산 제공, HTTPS 종단, 캐싱

**선택 이유**
- 백엔드 장애와 분리된 접근 경로 유지
- 엣지 캐싱을 통한 응답 지연 최소화
- HTTPS 및 보안 설정을 Managed 방식으로 단순화

---

### (2) 애플리케이션 계층
- **ALB → ASG(Spring Boot 컨테이너)**
- 역할: 문제 조회/제출/채점, 추천 호출, 챗봇 오케스트레이션

**선택 이유**
- 컨테이너 기반 실행으로 **재기동·롤백·확장**을 신속히 수행
- ALB+ASG 연계를 통해 **무중단 배포·자동 확장** 구조를 표준화

---

### (3) 데이터 계층
- **RDS(MySQL)**, **Redis(컨테이너)**, **S3**
- 역할: 학습 기록·퀴즈 결과·리포트·이미지 보관

**선택 이유**
- 학습 데이터 유실 시 추천·리포트 정합성이 붕괴되므로 **영속성 최우선**
- DB는 Managed(RDS)로 운영하여 **백업·복구·내구성**을 확보

---

## 3.2.2 가용 영역(AZ) 구성

- **ALB / NAT / RDS**: 다중 AZ 배치
- **ASG 인스턴스**: 여러 AZ에 분산 배치

**설계 의도**  
특정 AZ 장애 발생 시에도 **트래픽 자동 우회 및 인스턴스 대체**가 가능하도록 구성하여,  
진입·실행·데이터 전 구간에서 **단일 장애 지점(SPOF)**을 제거한다.

---

## 3.2.3 이미지 레지스트리(ECR) 선택 이유

코독 서비스의 핵심 API(문제 풀이, 인증, 랭킹, 이벤트 처리 등)는 모두 **AWS EC2 기반**으로 동작하며,  
AI(FastAPI)는 별도 서버(GCP/RunPod)에서 운영된다.  
즉, **배포 안정성과 회복 속도가 AWS 영역에서 가장 중요**하다.

이에 따라 컨테이너 레지스트리는 다음 기준으로 선택한다.

- 배포 시 이미지가 **빠르게 Pull** 되는가
- 별도 인증 토큰·계정 관리 없이 **운영이 단순한가**
- 단기 프로젝트(9주)에서 **불필요한 인프라 운영 부담이 없는가**
- 네트워크 비용이 최소화되는가

### 후보 비교

| 항목 | Docker Hub | AWS ECR | Harbor |
|---|---|---|---|
| 운영 형태 | SaaS | AWS Managed | Self-Managed |
| 안정성 | 외부 서비스 의존 | AWS 인프라 기반 | 직접 HA 구성 필요 |
| 권한/보안 | 토큰/계정 관리 필요 | IAM 연동 | 직접 계정·권한 관리 |
| 운영 난이도 | 낮음 | 낮음 | 높음 |
| 적합성 | 개인·소규모 | AWS 중심 운영 | 대규모·규제 환경 |


- **Docker Hub**는 초기 진입 장벽이 낮고 설정이 간단하다는 장점이 있으나,  
      AWS **Private Subnet 환경에서 이미지를 Pull**하기 위해서는 **NAT Gateway 또는 NAT Instance**를 사용해야 한다.  
      이는 이미지 배포 트래픽이 증가할수록 **외부 트래픽 비용이 누적**되며,  
      인증을 위해 **별도의 계정 및 Access Token 관리**가 필요해 AWS 외부 의존성이 발생한다.
  - **Free**
    - 이미지 Pull 속도 제한 및 일일 요청 제한 존재
    - 비공개(Private) 저장소 개수 제한
    - 팀 단위 접근 제어 및 감사(감사 로그) 기능 부족  
      → 개인 프로젝트에는 적합하나, **운영 환경에서 안정적인 배포·롤백·권한 관리에는 제약이 큼**

    - **Pro**
    - Private 저장소, 높은 Pull 제한, 기본적인 보안 기능 제공
    - 월 비용(약 $5~10) 발생
    - 여전히 **AWS 외부 레지스트리**이므로 NAT 기반 외부 트래픽 비용 및 토큰 관리 필요  
      → 기능은 개선되지만, **네트워크 비용·보안 일관성·운영 복잡도 문제는 그대로 존재**
  - 단기 비용은 낮아 보이지만, 네트워크 비용·보안 관리·운영 일관성 측면에서 적합하지 않다.
  - 
- Harbor는 권한 관리와 자체 레지스트리 운영이 가능하지만, 고가용성 구성과 백업, 보안 패치 등 레지스트리 자체를 운영해야 한다는 점에서 현재 서비스 규모와 목적에 비해 과도한 선택지로 판단하였다.
- AWS ECR은 AWS Managed 서비스로서 별도의 레지스트리 운영 부담이 없고, IAM Role 기반 인증을 통해 EC2 인스턴스에서 이외의 자격 증명 설정 없이 안전하게 이미지를 Pull 할 수 있다. 또한 VPC Endpoint를 활용할 경우 이미지 레이어 다운로드가 AWS 내부 네트워크를 통해 이루어지기 때문에 네트워크 비용과 지연시간 축소와 같은 특징이 현재 요구사항에 적합하다고 판단된다.

### 비용

AWS에서 실행되는 컨테이너는 다음과 같다.

- **backend (Spring Boot)**
- **websocket (오픈 채팅, 필요 시 분리)**

본 프로젝트에서는 백엔드 컨테이너의 Dockerfile 구조를 기준으로 이미지 크기를 산정하였다.  
멀티 스테이지 빌드를 사용하지 않고, **빌드 도구(Gradle, JDK 등)를 포함하지 않으며**,  
런타임에는 **OS + JRE + 애플리케이션 JAR만 존재하는 구조**이므로 이미지 크기는 비교적 경량이다.

이에 따라 컨테이너 1개당 이미지 크기를 **약 500MB ~ 1.2GB 수준**으로 가정하였다.

운영 환경에서는 보통 다음과 같은 태그를 동시에 유지한다.

- `latest`
- `release (v1.x.x)` 또는 이전 안정 버전(rollback용)

즉, **최소 2세트 이상의 이미지가 동시에 저장**되므로, 이를 반영하여 저장 용량을 보수적으로 산정하면

- **0.5 ~ 1.2GB × 2 -> 약 1 ~ 2.5GB**

수준으로 가정할 수 있다.

AWS ECR의 스토리지 요금은 **$0.10/GB/월**이므로,  
저장 용량을 최대치(2.5GB), 운영 기간을 **9주(약 2개월)**로 계산하면 다음과 같다.

- 2.5GB × $0.10 × 2개월 -> **약 $0.50**
- 내부 네트워크(Pull)는 동일 리전 기준 **사실상 무료**
- 별도 운영 인프라나 계정 관리 비용 없음(IAM 연동)

따라서 9주 기준 **스토리지 비용은 약 $1 내외**로 매우 낮은 수준이다.

→ **단기 운영(9주), 비용 최소화, 운영 안정성**을 모두 고려할 때  
→ **AWS ECR은 코독 서비스에 가장 합리적인 컨테이너 레지스트리 선택**이라고 판단된다.

- 최종적으로 AWS ECR을 컨테이너 레지스트리로 선택하였다.
- 코독 서비스는 출퇴근 시간대에 사용자가 집중되는 특성이 있으며, 주기적인 이벤트성 트래픽으로 인해 서버 재기동이나 스케일 아웃 시 컨테이너 이미지 Pull 속도가 서비스 안정성에 직접적인 영향을 미친다. 따라서 배포 시점에 메인 애플리케이션 이미지를 빠르게 다운로드하고 즉시 실행할 수 있는 환경이 적합하다.
- AI 추론 서버는 GCP 기반 외부 인프라를 활용하지만, 해당 서버는 서비스의 보조 역할이며 핵심 API 및 데이터베이스는 AWS에 위치한다. 이로 인해 GCP와 AWS 각각에 레지스트리를 이중으로 운영할 경우 발생하는 관리 비용과 운영 복잡도가, 단일 레지스트리로 통합할 때 발생하는 클라우드 간 이미지 전송 비용보다 더 크다고 판단하였다.
- 결과적으로 서비스의 배포 통제권과 운영 중심을 AWS로 집중시키고, EC2와 가장 자연스럽게 연동되는 AWS ECR을 선택하는 것이 배포 안정성과 운영 효율성 측면에서 가장 합리적이라고 판단했다.

---

## 3.2.4 네트워크 계층

### 3.2.4.1 ALB vs Nginx (외부 진입점)

코독은 “문제 풀이 기반 서비스”로서  
**외부 진입점 장애 = 곧바로 학습 중단**으로 이어진다.  
따라서 진입 계층은 **안정성·자동 복구·무중단 배포**가 최우선이다.

---

### 기능·운영 비교

**1) 문제 풀이 플로우 가용성**
- **ALB:** 다중 AZ + 헬스체크 → 장애 시 자동 우회, 진입점 중단 없음
- **Nginx:** 단일 인스턴스/컨테이너 장애가 곧바로 입구 장애

**2) 피크 트래픽 대응(기습 퀴즈/출퇴근)**
- **ALB:** Target Group + Auto Scaling 연동 → 자동 수평 확장
- **Nginx:** 병목 가능, 다중화·추가 로드밸런서 필요

**3) 배포/롤백 중단 최소화**
- **ALB:** 헬스체크 기반 Rolling 배포 → 중단 위험 낮음
- **Nginx:** 업스트림 변경/리로드 의존 → 설정 실수 시 전체 장애 가능

**4) 운영 복잡도**
- **ALB:** HTTPS, 헬스체크, 로깅, 모니터링 Managed
- **Nginx:** 인증서, 패치, HA, 모니터링을 직접 관리

---

### 비용 관점 비교 (9주 기준)

#### 1) ALB
- 시간당 비용: **$0.0225/h**
- 9주(-> 1,500h): 1,500 × 0.0225 -> **$34**

#### 2) Nginx (자체 운영)
- Nginx 자체는 무료이나, 이를 실행하는 **EC2 비용이 발생**

**EC2 단가 (Seoul / ap-northeast-2)**
- t3.small: 0.026 × 1,512 -> **$39.31**
- t3.medium: 0.052 × 1,512 -> **$78.62**
- t3.large: 0.104 × 1,512 -> **$157.25**

→ **비용은 ALB와 유사하거나 더 큼**  
→ 운영 복잡도·장애 리스크·무중단 배포 구성 비용이 추가

---

## 3.2.4.2 NAT Gateway vs NAT Instance

코독은 다음과 같은 외부 통신에 의존한다.

- OAuth 로그인
- 외부 AI API 호출
- AWS ↔ GCP/RunPod 간 통신

즉, **아웃바운드 네트워크 장애는 곧 핵심 기능 중단**을 의미한다.

---

### 기능·운영 비교

**1) 로그인·인증(OAuth)**
- **NAT Gateway:** 다중 AZ·자동 복구 → 토큰 교환·세션 갱신 안정
- **NAT Instance:** 장애 시 외부 통신 차단 → 로그인 불가

**2) 핵심 기능 연속성(추천·리포트·AI 연동)**
- **NAT Gateway:** 자동 확장 → 외부 API 호출 안정
- **NAT Instance:** 성능 한계·장애 시 즉시 중단

**3) 운영 안정성**
- **NAT Gateway:** 패치·복구 자동화
- **NAT Instance:** 라우팅·보안·모니터링 직접 관리

---

### 비용 관점 비교 (9주 기준)

#### 1) NAT Gateway
- 시간당 비용: **$0.045/h**
- 데이터 처리 비용: **$0.045/GB**

9주
- 기본 요금: 1,500 × 0.045 -> **$67**
- 트래픽(가정: 50~100GB): **$2~5**

→ **총 비용: 약 $70 내외**

---

#### 2) NAT Instance
- EC2(t3.micro/small) 1대 필요: 약 **$8~15/월**
- 9주 비용: **$20~30**

→ **금전적 비용은 더 저렴하지만**
- 단일 장애 지점(SPOF)
- 외부 통신 차단 시 **로그인·AI·리포트 전면 중단**

---

### NAT 최종 결론

코독은 외부 통신 의존도가 높고,  
**“비용 최소화”보다 “서비스 중단 방지”가 우선**이다.

→ **아웃바운드 네트워크는 NAT Gateway(Managed) 채택**  
(9주 기준 추가 비용 약 $40~50은 장애 리스크 대비 합리적인 투자)

---

## 최종 요약 (비용 + 안정성)

| 구성 요소 | 선택 | 9주 비용(대략) | 선택 이유 |
|---|---|---|---|
| 이미지 레지스트리 | **ECR** | **약 $1** | 내부 Pull, 운영 단순 |
| 외부 진입점 | **ALB** | **약 $35~40** | 무중단·자동 확장 |
| 아웃바운드 | **NAT Gateway** | **약 $70** | 로그인/AI 연동 안정성 |

→ 9주 전체 레지스트리·네트워크 비용은 **약 $100 내외**이며,  
코독의 핵심 목표인  
**“문제 풀이 플로우 연속성”**과 **“데이터 무결성”**을 구조적으로 보장하는  
가장 합리적인 비용 구조이다.

---

## **3.6 배포 전략**

### 3.6.1 배포 단위
- 도커 컴포즈 기반(초기 운영)
- 서비스별 Dockerfile 기반 이미지 빌드
    - backend(Spring Boot)
    - ai(FastAPI 게이트웨이)
    - worker(배치/비동기)
    - websocket(필요 시 분리)

## 3.6.2 Dockerfile 작성 규칙

코독 서비스의 컨테이너 이미지는 **Auto Scaling 환경에서의 빠른 기동과 운영 안정성**을 기준으로 작성한다.

### 1. 베이스 이미지 최적화

### 전략

- 서비스 특성에 맞춰 경량 이미지를 기본으로 사용하며, 라이브러리 호환성 문제가 예상되는 경우에는 안정성을 우선한다.

### 적용

- **Java (Spring Boot)**
    - 빌드환경에서 jdk나 eclipse-temurin:21-jre-jammy
    - 본 서비스는 WebSocket, SSE 등 장시간 연결이 존재하고, 스파이크 트래픽이 존재해 메모리 관리나 네트워크 처리에 안정성 OS이미지를 선택했다.
    - Jammy 베이스 이미지를 AMI에 사전 캐싱하여, 런타임 환경의 일관성을 유지하면서도 Alpine 못지않은 빠른 스케일 아웃 속도를 확보한다.

- **Python (AI)**
    - python:3.10 → python:3.10-slim
    - Alpine 이미지 사용 시 musl-libc로 인해 Numpy, PyTorch 등 C 확장 라이브러리의 빌드 실패 또는 성능 저하 가능성이 있어 호환성이 높은 Debian 계열 Slim 이미지를 선택하였다.

### 효과

- 이미지
    - ECR 스토리지 비용 절감
    - Auto Scaling 시 인스턴스 초기 기동(Image Pull) 시간 단축

---

### 2. 언어 특성 기반 빌드 전략 분리

언어별 실행 환경 특성을 고려하여

**빌드 위치와 방식을 명확히 분리**하였다.

### 1. Java: OS 독립성을 활용한 효율화 및 기존 CI 재활용

- 방식
    - CI(GitHub Actions) 환경에서 빌드 및 테스트 완료된 JAR 파일을 기존 CI인 git artifact를 활용해 Docker 이미지에 COPY만 수행
- 이유
    - JVM 기반 애플리케이션은 OS 간 호환성이 높아 외부 빌드 산출물을 그대로 사용해도 안정적이며, 이를 통해 효율적인 CI가 가능하다.
- 효과
    - Docker 빌드 시간 단축
    - CI 캐시 활용 극대화

---

### 2. 변경 빈도에 따른 레이어드 캐시 적용

- 방식
    - requirements.txt를 먼저 복사한 뒤 컨테이너 내부에서 pip install 수행
- 이유
    - Python AI 관련 라이브러리는 OS 의존적인 C 바이너리를 포함하므로 CI 서버(Ubuntu)에서 생성한 가상환경을 그대로 복사할 경우 런타임 환경(Debian Slim)과의 불일치로 오류가 발생할 수 있다.
- 해결
    - 빌드 환경과 실행 환경을 동일하게 유지하여 안정성을 확보하였다.

**3.6.3 서비스별 Dockerfile 상세**

1. Backend (SpringBoot)

```yaml
# syntax=docker/dockerfile:1.6
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app

# 보안 - 비루트 실행
RUN addgroup --system app && adduser --system app --ingroup app
USER app:app

# CI가 만든 jar를 그대로 복사
COPY app.jar /app/app.jar

EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

- 단일 산출물 원칙
    - CI에서 테스트 통과한 JAR 1개만 운영에 배포 → 빌드 결과 불일치 제거

- 안정적인 롤백
    - 이미지 = 검증된 JAR 버전 → 이전 태그로 즉시 복구 가능

2. AI Server (Fast API) 단일 스테이지

```
FROM python:3.11-slim

# 1. 환경 설정 : 로그 즉시 출력 및 모델 경로 지정, 모델 파일중복 선언.
ENV PYTHONUNBUFFERED=1 \
    MODEL_DIR=/app/my_models \
    TRANSFORMERS_CACHE=/app/my_models

WORKDIR /app

# 2. 유저 생성 및 폴더 권한 작업 : 유저를 생성하고, 폴더를 
RUN useradd -m appuser && \
    mkdir -p $MODEL_DIR && \
    chown -R appuser:appuser /app

# 3. 의존성 설치 (변경이 적은 것부터)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 4. 소스 복사 및 유저 전환
COPY --chown=appuser:appuser . .

USER appuser
EXPOSE 8000

CMD ["python", "main.py"]
```


**3.6.4 서비스별 Docker Compose 상세**

1. dev 환경 (단일 인스턴스, 개발 - QA 환경)
```yaml
version: "3.8"

networks:
  codoc-dev-net:

volumes:
  mysql_data:
  app_models:
  qdrant_data:

services:
  backend:
    image: ${REGISTRY_URL}/codoc-backend:${VERSION}
    container_name: codoc-backend-dev
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      DB_HOST: mysql
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      REDIS_HOST: redis-backend
      AI_BASE_URL: http://ai:8000
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - codoc-dev-net

  ai:
    image: ${REGISTRY_URL}/codoc-ai:${VERSION}
    container_name: codoc-ai-dev
    ports:
      - "8000:8000"
    environment:
      REDIS_HOST: redis-ai
      QDRANT_HOST: qdrant
    depends_on:
      - qdrant
      - redis-ai
    volumes:
      - app_models:/app/models
    networks:
      - codoc-dev-net

  mysql:
    image: mysql:8.0
    container_name: mysql-dev
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
    networks:
      - codoc-dev-net

  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant-dev
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage
    networks:
      - codoc-dev-net

  redis-ai:
    image: redis:7-alpine
    container_name: redis-ai-dev
    networks:
      - codoc-dev-net

  redis-backend:
    image: redis:7-alpine
    container_name: redis-backend-dev
    networks:
      - codoc-dev-net
```

2. prod backend (운영환경 BE)
```yaml
version: "3.8"

services:
  backend:
    image: ${REGISTRY_URL}/codoc-backend:${VERSION}
    container_name: codoc-backend
    restart: always
    ports:
      - "8080:8080"
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "3"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      TZ: ${TZ}
      JAVA_OPTS: "-Xms512m -Xmx1024m"
      DB_HOST: ${DB_HOST}
      DB_PORT: ${DB_PORT}
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      REDIS_HOST: ${REDIS_HOST}
      AI_BASE_URL: ${AI_BASE_URL}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    volumes:
      - /var/log/codoc/backend:/app/logs
```

3. prod-ai (운영환경 ai 서버)

```yaml
services:
  ai:
    image: ${REGISTRY_URL}/codoc-ai:${VERSION}
    container_name: codoc-ai
    restart: always
    ports: ["8000:8000"]
    deploy:
      resources:
        limits:
          cpus: "4.0"      # 경량 모델 감안 상향
          memory: "8G"     # 최소 8G 이상 권장
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "3"
    environment:
      TZ: ${TZ}

      # Redis (AI 전용)
      AI_REDIS_HOST: ${AI_REDIS_HOST}
      AI_REDIS_PORT: ${AI_REDIS_PORT}

      # Vector DB
      QDRANT_HOST: ${QDRANT_HOST}
      QDRANT_PORT: ${QDRANT_PORT}

      # GCP Infra
      GCP_PROJECT_ID: ${GCP_PROJECT_ID}
      GOOGLE_APPLICATION_CREDENTIALS: ${GOOGLE_APPLICATION_CREDENTIALS}
    volumes:
      - /var/log/codoc/ai:/app/logs
      - /opt/codoc/models:/app/models
      - /opt/codoc/config/gcp-key.json:/app/config/gcp-key.json # 키 마운트 
```

4. 환경변수 예시

#### dev 환경 .env.dev
```bash
VERSION=1.0.0
REGISTRY_URL=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com

SPRING_PROFILES_ACTIVE=dev
TZ=Asia/Seoul

# Database (Local MySQL)
DB_HOST=mysql
DB_PORT=3306
DB_NAME=codoc
DB_USER=codoc_admin
DB_PASSWORD=local_password

# Redis
REDIS_HOST=redis-backend
REDIS_PORT=6379
AI_REDIS_HOST=redis-ai
AI_REDIS_PORT=6379

# AI
AI_BASE_URL=http://ai:8000

# Vector DB (Local Qdrant)
QDRANT_HOST=qdrant
QDRANT_PORT=6333
```


#### prod-backend 환경 .env.prod-backend
```bash
VERSION=1.0.0
REGISTRY_URL=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com

SPRING_PROFILES_ACTIVE=prod
TZ=Asia/Seoul

# Database (AWS RDS)
DB_HOST=mysql-endpoint
DB_PORT=3306
DB_NAME=codoc
DB_USER=codoc_admin
DB_PASSWORD=secure_password

# Redis (AWS ElastiCache - Backend)
REDIS_HOST=redis-backend-endpoint
REDIS_PORT=6379

# AI
AI_BASE_URL=https://ai.your-domain.com
```

#### prod-ai 환경 .env.prod-ai
```bash
VERSION=1.0.0
REGISTRY_URL=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com

TZ=Asia/Seoul

# Redis (GCP Memorystore - AI 전용)
AI_REDIS_HOST=memorystore-ai-endpoint
AI_REDIS_PORT=6379

# Vector DB (Managed)
QDRANT_HOST=managed-vector-endpoint
QDRANT_PORT=6333

# GCP Infra
GCP_PROJECT_ID=your-project-id
GOOGLE_APPLICATION_CREDENTIALS=/app/config/gcp-key.json
```

#### 환경변수 정리 표

구분 | 환경변수 | dev compose | prod-backend compose | prod-ai compose
-- | -- | -- | -- | --
공통 | VERSION | 사용 | 사용 | 사용
공통 | TZ | 선택 | 사용 | 사용
Spring | SPRING_PROFILES_ACTIVE | dev | prod | 사용 안 함
DB | DB_HOST | mysql 컨테이너 | RDS endpoint | 사용 안 함
DB | DB_PORT | 사용 | 사용 | 사용 안 함
DB | DB_NAME | 사용 | 사용 | 사용 안 함
DB | DB_USER | 사용 | 사용 | 사용 안 함
DB | DB_PASSWORD | 사용 | 사용 | 사용 안 함
Redis backend | REDIS_HOST | redis-backend 컨테이너 | ElastiCache endpoint | 사용 안 함
Redis backend | REDIS_PORT | 사용 | 사용 | 사용 안 함
Redis AI | AI_REDIS_HOST | redis-ai 컨테이너 | 사용 안 함 | GCP Memorystore endpoint
Redis AI | AI_REDIS_PORT | 사용 | 사용 안 함 | 사용
AI 연동 | AI_BASE_URL | http://ai:8000 | https LB 주소 | 사용 안 함
Vector DB | QDRANT_HOST | qdrant 컨테이너 | 사용 안 함 | Managed Vector DB endpoint
Vector DB | QDRANT_PORT | 사용 | 사용 안 함 | 사용
AI infra | GCP_PROJECT_ID | 사용 안 함 | 사용 안 함 | 사용
AI infra | GOOGLE_APPLICATION_CREDENTIALS | 사용 안 함 | 사용 안 함 | 사용


<!-- notionvc: ea14f12f-6cd6-46b4-b45b-ce0dd6765c18 -->| 구분 | 환경변수 | dev compose | prod-backend compose | prod-ai compose |
| --- | --- | --- | --- | --- |
| 공통 | VERSION | 사용 | 사용 | 사용 |
| 공통 | TZ | 선택 | 사용 | 사용 |
| Spring | SPRING_PROFILES_ACTIVE | dev | prod | 사용 안 함 |
| DB | DB_HOST | mysql 컨테이너 | RDS endpoint | 사용 안 함 |
| DB | DB_PORT | 사용 | 사용 | 사용 안 함 |
| DB | DB_NAME | 사용 | 사용 | 사용 안 함 |
| DB | DB_USER | 사용 | 사용 | 사용 안 함 |
| DB | DB_PASSWORD | 사용 | 사용 | 사용 안 함 |
| Redis backend | REDIS_HOST | redis-backend 컨테이너 | ElastiCache endpoint | 사용 안 함 |
| Redis backend | REDIS_PORT | 사용 | 사용 | 사용 안 함 |
| Redis AI | AI_REDIS_HOST | redis-ai 컨테이너 | 사용 안 함 | GCP Memorystore endpoint |
| Redis AI | AI_REDIS_PORT | 사용 | 사용 안 함 | 사용 |
| AI 연동 | AI_BASE_URL | [http://ai:8000/](http://ai:8000/) | https LB 주소 | 사용 안 함 |
| Vector DB | QDRANT_HOST | qdrant 컨테이너 | 사용 안 함 | Managed Vector DB endpoint |
| Vector DB | QDRANT_PORT | 사용 | 사용 안 함 | 사용 |
| AI infra | GCP_PROJECT_ID | 사용 안 함 | 사용 안 함 | 사용 |
| AI infra | GOOGLE_APPLICATION_CREDENTIALS | 사용 안 함 | 사용 안 함 | 사용 |

### 3.6.5 배포 전략 선정
### 1. 개요

코독 서비스의 핵심 기능인 **챗봇 대화(SSE)**와 **문제 독해 화면**은 사용자의 학습 흐름과 직결되며, 배포 과정에서의 일시적인 연결 단절이나 버전 불일치로 인한 예기치 못한 상황들이 사용자 경험 저하로 이어질 수 있다.

이에 본 서비스는 **SSE를 핵심 보조 기능으로 정의**하고, 배포 시 기능적 불안정성을 차단하며 **빠른 롤백을 통한 안정성 확보**를 최우선 목표로 삼는다.

이를 위해 운영 환경에서는 **자원을 2배로 확장하는 블루-그린 배포 전략**을 채택하고,

SSE 연결은 언제든 재수립될 수 있음을 전제로한 구조로 설계한다.

---

### 2. 배포 전략 선정 이유

### 2.1 실시간 연결(SSE) 안정성 확보

- **리스크:**
    
    챗봇 기능은 SSE 기반의 장기 연결을 전제로 동작하며, 전체 사용자 체류 시간 중 약 80%를 차지하는 문제 풀이 과정에서 다수의 SSE 연결이 동시에 유지된다.
    
- 롤링 배포 방식은 배포 중 가용 인스턴스 수가 일시적으로 감소하여, 남아 있는 인스턴스에 SSE 연결이 집중되는 구조적 위험을 가진다.
- 또한 사용자는 화면 이탈 이후 최대 10분간 세션을 유지하도록 설계되어 있으며, 이 시간 동안 기존 SSE 연결이 자연스럽게 종료될 수 있도록 고려해야 한다.
- **해결:**
    
    기존과 동일한 규모(100%)의 Green 환경을 사전에 구성하여, 배포 시점에도 가용 인스턴스 수가 감소하지 않도록 한다.
    
    이를 통해 비중이 높은 SSE 재연결 상황에서도 리소스 부족으로 인한 연결 끊김 가능성을 최소화한다.
    

---

### 2.2 버전 정합성 및 의존성 제어

- **멀티 클라우드 연동:**
    
    서비스는 AWS 기반의 Backend와 GCP 기반의 AI 추론 시스템이 연동되는 구조로, FE–BE–AI 간 버전 정합성이 필수적이다.
    
- **이점:**
    
    Blue–Green 환경을 통해
    
    `V1 FE - V1 BE - V1 AI` 와 `V2 FE - V2 BE - V2 AI` 구성을 명확히 분리하여,
    
    배포 중 혼합 버전 통신으로 인한 예기치 않은 오류를 방지한다.
    

---

### 2.3 즉각적인 회복 탄력성 (Rollback)

- **속도:**
    
    배포 직후 로직 오류가 발견될 경우, 인스턴스 교체를 기다리지 않고, ALB의 타겟 그룹 스위칭만으로 초 단위 롤백이 가능하다.
    
- **의미:**
    
    이는 SSE 기반 장기 연결 서비스에서 요구되는 “빠른 판단과 즉각적 복구”에 적합한 전략이다.
    
---

### 3. 예상되는 문제 및 해결 방안

### 3.1 SPA 구버전 사용자의 사용 문제

- **문제:**
    
    SPA 특성상 사용자가 새로고침을 수행하지 않으면 구버전 JS가 유지되어, 신버전 Backend 및 AI API와 통신 시 스펙 불일치가 발생할 수 있다.
    
- **해결 방안 (BE/FE 협업):**
    - **API 버전 헤더:**
        
        모든 Backend 응답에 헤더를 포함한다.
        
        Frontend는 해당 값을 감시하여 버전 불일치가 감지될 경우,
        
        사용자 흐름을 방해하지 않는 시점(예: 문제 풀이 완료 후)에 한해 새로고침을 유도한다.
        
    - **정적 자산 보존 정책:**
        
        S3에 배포된 구버전 JS/CSS 파일은 즉시 삭제하지 않고 일정 시간 유지하여, 구버전 클라이언트의 런타임 오류를 방지한다.
        
---

### 3.2 실시간 세션 단절(SSE Disconnection)

- **문제:**
    
    Blue 환경 인스턴스 종료 시 기존 SSE 연결은 물리적으로 종료될 수밖에 없다.
    
- **전제:**
    
    SSE 연결 유지는 보장 대상이 아니며, **동일 세션으로의 복원**을 보장 대상으로 설정한다.
    
- **해결 방안:**

    - **세션 기반 재연결 설계:**
        
        서버는 쿠키 기반 세션 식별자를 통해 동일한 챗봇 세션을 식별한다.
        
        SSE 재연결 시 클라이언트는 별도의 상태 전달 없이 동일 세션으로 스트림을 재수립하며, 서버는 해당 세션의 대화 맥락을 기반으로 응답을 이어간다.
        

---

### 3.3 배포 운영 정책: 트래픽 최저점 시간대 활용

- **배포 시점:**
    
    실시간 접속자 수 및 활성 SSE 세션이 가장 적은 시간대(예: 03:00~05:00)에 배포를 수행한다.
    
- **근거:**
    - 클라이언트와의 연결에서 비중이 큰 편인 SSE 재연결로 인한 순간적인 부하 최소화
    - 신규 버전 안정성 모니터링을 위한 운영 여유 확보
    - AWS–GCP 멀티 클라우드 환경 변경 사항을 낮은 트래픽 환경에서 검증

## 3.2.5 롤백 전략

코독은 **문제 풀이 플로우의 연속성**을 최우선으로 하며,  
사용자 학습 중단 최소화를 위해서 운영에서 장애가 발생했을 때는 서버를 고치는 방식이 아니라  
검증된 이전 이미지로 빠르게 되돌리는 방식으로 복구한다.

- **ALB + ASG를 통해 배포/장애 상황에서도 문제 풀이 API가 끊기지 않게 운영한다.**  
  → 새 인스턴스가 **헬스체크를 통과한 경우에만 트래픽을 받게** 하고, 실패하면 기존 정상 인스턴스가 계속 처리한다.

- **이미지 태그 기반 롤백(즉시 복구)**  
  → 모든 배포를 `backend:<commit-sha>` 같은 **불변 태그로 식별**해, 장애 시 직전 태그로 바로 되돌린다.

- **ECR 이미지 보관 정책**  
  → 최근 N개 태그를 유지하는 **Lifecycle Policy(가장 최근 이미지 10개만 유지 등)**로 배포 이력을 남겨, 필요할 때 즉시 롤백 가능한 상태를 보장한다.

→ 결과적으로 “장애 시 서버 수리”가 아니라  
**이전 정상 버전으로 즉시 되돌리는 운영 구조**를 확보한다.


# 4. 결론

본 문서는 코독 서비스가 **문제 풀이 기반 학습 플랫폼**이라는 특성에 맞춰,  
**가용성(중단 없는 문제 풀이)**과 **데이터 안정성(학습 기록 유실 방지)**을 최우선 목표로  
인프라 구조를 설계·전환하는 과정을 정리하였다.

단일 EC2 Big Bang 구조에서 발생하던 **장애 전파, 확장 한계, 운영 복잡도**를 해소하기 위해  
컨테이너 기반 다중 인스턴스 구조와 Managed 네트워크·데이터 계층을 도입함으로써,  
코독은 다음과 같은 운영 기반을 확보하였다.

- **문제 풀이 플로우의 중단 최소화**
- **배포·확장·장애 복구의 표준화**
- **학습 데이터의 안정적 보존**

이를 바탕으로 코독은 향후 Kubernetes 기반 아키텍처로 확장하여,  
**사용자 증가와 AI 기능 고도화에도 흔들리지 않는 안정적인 학습 플랫폼**으로 발전시키는 것을 목표로 한다.

---

# 5. 향후 확장 계획

코독은 현재 Docker 기반 다중 인스턴스 구조를 통해 **문제 풀이 플로우의 안정성**과 **데이터 유실 방지**를 우선 확보하였다.  
향후에는 운영 자동화와 확장성을 단계적으로 고도화하여, 사용자 증가와 서비스 기능 확장에 안정적으로 대응한다.

- **Kubernetes 기반 클라우드 네이티브 아키텍처 확장**
    - Kubernetes(AWS ECS 또는 EKS) 기반으로 배포 자동화 및 서비스 단위 확장

- **오케스트레이션 도입**
    - Docker Compose 기반 단일 노드 운영에서 벗어나  
      컨테이너 스케줄링/오토스케일링이 가능한 구조로 전환
    - 장애 발생 시 **Pod 단위 자동 재기동**으로 복구 시간 단축