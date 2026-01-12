# 1단계: Big Bang 방식 수작업 배포 설계

---

## 1. 문서 목적 및 설계 범위

### 1.1 문서 목적
- 본 문서는 codoc(코독) 서비스의 1단계 배포 설계에 대한 문서입니다.

### 1.2 설계 범위
- 단일 EC2 기반 **Big Bang 방식의 수작업 배포**
- Nginx 기반 Reverse Proxy 적용
- V1 기반 프론트엔드 / 백엔드 / AI 연동 구조

<details>
  <summary><strong>V1 구현 범위</strong></summary>

- 로그인(카카오)  
- 메인 페이지 → 연속 학습 + 일일퀘스트  
- 문제 목록 페이지 (필터링 없이)  
- 마이페이지  
- 문제 상세 페이지  
- 챗봇 페이지  
- 문제 요약 카드(일단 내용중심 상관없이 구현만 되도록)  
- 퀴즈 페이지  

</details>

---

## 2. 서비스 특성 및 트래픽 가정

### 2.1 서비스 이용 특성
- 사용자는 문제 1개당 최소 5분 ~ 최대 20분 체류  

> 체류 시간은 길지만, 요청은 간헐적으로 발생  
> 실시간 스트리밍/채팅이 아닌 비동기 요청 중심 서비스

---

### 2.2 사용자 및 트래픽 가정

| 항목 | 내용 |
|------|------|
| DAU | 약 100명 |
| 트래픽 집중 시간대 | 출퇴근 / 이벤트 시간(저녁 8시) |
| 동시 활성 사용자 | 약 30명 |
| 평균 세션 길이 | 약 17분 |
| 사용자 한명당 평균 요청 수 | 약 70회 |
| 평균 RPS | 약 4 RPS |

> 동시 연결 유지 시간은 길지만 실제 요청 발생은 간헐적인 구조

<details>
  <summary><strong>트래픽 가정 근거</strong></summary>
- DAU: 약 100명 (카테부 기준) <br>
- 동시 활성 사용자: 약 30명(30%) <br>

- 평균 세션 길이: 약 17분 <br>
<details>
  <summary><strong>이유</strong></summary>
</details>

- 사용자 한명당 평균 요청 수: 약 70회 <br>
<details>
  <summary><strong>이유</strong></summary>
</details>

- 평균 RPS: 약 4 RPS <br>
<details>
  <summary><strong>이유</strong></summary>
</details>
 

</details>

## 3. 배포 아키텍처 선택 이유

### 3.1 AWS 선택 이유

본 단계에서는 **비용을 가장 중요한 판단 기준**으로 두고,  
그 다음으로 운영 안정성, 마이그레이션 용이성, 확장 가능성을 함께 고려하여 클라우드를 선택하였다.

특히 1단계는 “빠른 MVP 운영 + 잦은 실험”이 목적이기 때문에,  
**초기 비용 부담을 얼마나 줄일 수 있는지**가 가장 핵심적인 판단 요소였다.

이를 바탕으로 다음 기준에서 AWS를 선택한 이유를 기술한다.

- **비용/지원(무료 크레딧 포함)**: 초기 실험을 오래, 부담 없이 진행할 수 있는지  
- **마이그레이션(이사) 난이도**: 구조를 바꿀 때 옮기기 쉬운지  
- **장애 대응**: 장애 발생 시 격리, 백업, 복구가 쉬운지  
- **운영 난이도**: 자료·사례가 많아 운영이 수월한지  
- **확장성**: 자동화·확장 구조로 자연스럽게 전환 가능한지  

---

#### 3.1.1 1단계(Big Bang 배포) 환경 요구사항 정리

1단계 배포 환경은 다음과 같은 특성을 가진다.

- 단일 인스턴스 기반 운영  
- Big Bang 방식 수동 배포  
- DAU 약 100명, 동시 활성 사용자 약 30명  
- 평균 RPS 약 4 수준의 저트래픽  
- 사용자 체류 시간은 길지만 요청은 간헐적  
- 향후 Docker / Kubernetes 기반 확장 가능성 필요  

---

#### 3.1.2 주요 클라우드 비교 (비용 중심 + 운영/복구 관점)

비교 기준 인스턴스 사양: **2 vCPU / 4GB RAM (t3.medium 기준)**

|             | 인스턴스 타입     | 월 예상 비용 기준 | 특징 |
| ----------- | ------------- | ------------- | ---------------------- |
| **KT Cloud**    | VM Standard (2vCPU/4~8GB) | 약 55,000원~ | 국내 트래픽 유리하나 문서/레퍼런스 제한 |
| **NHN Cloud**   | m2.large (유사 사양) | 약 60,000원~ | 안정적이나 커뮤니티·사례가 적음 |
| **NAVER Cloud** | C2 Standard (유사 사양) | 약 58,000원~ | 국내 친화적이나 글로벌 확장에 한계 |
| **AWS**         | t3.medium (2vCPU / 4GB) | 약 **$30~31/월 (≈ 40,000원대)** *(서버 비용 기준)* | 글로벌 표준, 서비스 다양, 운영 자료 풍부 |
| **GCP**         | e2-medium (2vCPU/4GB) | 비슷한 수준 | VM 비용 경쟁력, 무료 크레딧 제공 |

> 단순 서버 요금만 보면 AWS와 GCP가 비슷한 수준이지만,  
> 본 프로젝트에서는 **무료 크레딧, 운영 안정성, 향후 확장성까지 포함해 비용 관점에서 종합적으로 판단**하였다.

---


#### 3.1.3 AWS를 선택한 추가 이유

##### (1) 비용

본 프로젝트는 **약 2개월 동안만 진행되는 단기 프로젝트**이므로,  
GCP의 **$300 무료 크레딧**을 활용하는 것도 충분히 합리적인 선택지였다.

그러나 실제 서버 요금 기준으로 보면 **AWS(t3.medium)와 GCP(e2-medium)의 월 비용은 큰 차이가 없었고**,  
또한 AWS는 **카테부 100만원 지원**을 통해 초기 비용 부담을 더욱 줄일 수 있었다.

따라서 최종적으로는  
**“비용은 거의 비슷한 상황에서, 팀원이 더 익숙한 플랫폼을 선택해 개발 속도를 높이는 것이 낫다”**고 판단하였다.  
즉, 동일한 예산 내에서 **학습 비용과 시행착오를 줄여 더 빠르게 구현할 수 있는 AWS**를 선택했다.

---

##### (2) 마이그레이션 및 구조 변경이 비교적 수월함

1단계는 단일 서버이지만, 이후 구조가 바뀔 가능성이 있다.  
AWS는 서버 분리, 자동 배포, 컨테이너 전환 등으로 확장할 때 **자료와 사례가 많아 전환이 비교적 수월**하다고 판단하였다.

---

##### (3) 장애 대응과 운영 기본 구성이 단순함

AWS는 인스턴스 접근 제어, 스냅샷 기반 백업, 배포 버전 관리 등  
**격리·백업·복구·롤백 구조를 비교적 단순하게 구성할 수 있어**,  
1단계에서 운영 리스크를 관리하기에 적합하다고 보았다.

---

#### 3.1.4 결론

본 프로젝트는 **2개월 내 구현해야 하는 단기 개발**이므로,  
GCP의 무료 크레딧을 활용하는 것도 충분히 좋은 선택지였다.

다만,
- AWS와 GCP의 **실제 서버 비용이 큰 차이가 없고**,  
- 팀이 **AWS에 더 익숙하여 개발 속도를 높일 수 있으며**,  
- 운영·백업·확장 구조를 단순하게 가져갈 수 있다는 점에서  

**이번 1단계에서는 AWS를 선택하는 것이 가장 현실적인 판단**이라고 결정하였다.

> 다만, GCP 역시 비용 효율성과 성능 측면에서 충분히 매력적인 플랫폼이므로,   <br>
> **향후 다른 프로젝트나 환경에서는 GCP와 같은 다른 클라우드도 적극적으로 사용해 보고 싶다.**

---
### 3.2 Nginx 선택 이유

codoc 서비스의 1단계(Big Bang 방식, 단일 EC2 기반 수동 배포) 환경에서 <br>
왜 **Nginx를 웹 서버로 채택했는지**에 대한 기술적/운영적 판단 근거를 정리한다. <br>

---

먼저, 우리 서비스는 **React(정적 파일) / Spring Boot(API) / MySQL(DB) / FastAPI(AI 서비스)** 구조로 구성되어 있으며,   <br>
하나의 EC2 인스턴스에 통합 배포하는 형태를 취한다. <br>
이때 역할이 자연스럽게 다음과 같이 분리된다. <br>

- **비즈니스 로직 및 일반 API 처리** → Spring Boot (내장 Tomcat)  
- **AI 기능 제공 및 외부 LLM 연동** → FastAPI  
- **정적 파일 서빙 + 요청 분기(Reverse Proxy)** → 별도의 웹 서버 필요  

> 즉, API 처리는 Spring Boot와 FastAPI가 담당하되,   <br>
> React 빌드 결과물에 대한 정적 파일 서빙과 요청 라우팅을 전담할 Reverse Proxy이 필요하다는 구조적 요구가 먼저 발생하였다.

이에 따라 다음 단계를 통해 Nginx 선택의 타당성을 설명한다.<br> 
1) 서버 처리 모델(프로세스/스레드 기반 vs 이벤트 기반) 비교   <br>
2) 이벤트 기반 서버 간 구조 비교  <br>
3) 1단계 운영 환경(Big Bang 배포, 단일 인스턴스, 저트래픽)과의 적합성 검토<br>

#### 3.2.1 프로세스/스레드 기반 서버 vs 이벤트 기반 서버

| 구분 | 프로세스/스레드 기반 서버 | 이벤트 기반 서버 |
|------|----------------------------|------------------|
| 연결 처리 방식 | 연결 1개당 스레드 1개 | 단일 이벤트 루프 |
| 메모리 | 약 1~2MB(스레드당 메모리) | 수 KB 수준(연결 유지 시에도 메모리 부담 적음) |
| 동시 연결 30개 | 30~60MB 메모리 상시 점유 | 메모리 사용량 체감 거의 없음 |
| CPU 사용 | 요청이 없어도 스레드 유지 비용 발생 | 요청 발생 시에만 사용 |

> 코독 서비스는 사용자가 문제를 읽고 풀이하는 시간이 길어 **연결 유지 시간은 길지만**,  <br>
> 실제 HTTP 요청은 간헐적으로 발생하는 특성을 가진다.  <br> 
> 연결 수에 비해 실제 처리량이 크지 않은 구조에서는  <br>
> **이벤트 기반 서버가 메모리/CPU 효율 측면에서 유리**하다고 판단하였다. <br>

---

#### 3.2.2 이벤트 기반 서버 비교
- Express(Node.js) / Spring Boot (내장 Tomcat) / Nginx

> 이벤트 기반 모델을 사용하는 서버 중에서  <br> 
> **정적 파일 서빙과 Reverse Proxy 역할을 동시에 수행할 수 있는 구조**를 중심으로 비교하였다.

| 항목 | Express + ALB | Nginx 단독 |
|------|---------------|------------|
| Reverse Proxy | ALB 필요 | 기본 제공 |
| 정적 파일 서빙 | 비효율 | 효율적 |
| SSL 종료 | ALB 또는 별도 설정 | Nginx 단일 처리 |
| 구성 요소 수 | EC2 + ALB | EC2 단일 |
| 장애 지점 | 2개 | 1개 |
| 운영 복잡도 | 높음 | 낮음 |

> 이벤트 기반 서버 중에서 Express(Node.js), Spring Boot(내장 Tomcat)는  <br> 
> 리버스 프록시를 제공하지 않으므로 ALB 또는 프록시 서버가 추가로 필요한 상황  <br> 
> 하지만 ALB는 비용이 발생하며, Big Bang 배포인 1단계 환경에서는 과설계에 해당한다고 판단하였다. <br> 

---

#### 3.2.3 Caddy / H2O와의 비교 및 Nginx 최종 선택 이유

이벤트 기반 웹 서버 중에서는 Nginx 외에도 **Caddy**와 차세대 HTTP 서버로 알려진 **H2O**가 유사한 기능을 제공한다. <br>

| 항목 | Nginx | Caddy | H2O |
|------|-------|-------|-----|
| 정적 파일 서빙 | 지원 | 지원 | 지원 |
| Reverse Proxy | 지원 | 지원 | 지원 |
| SSL 자동화 | 설정 필요 | 자동 HTTPS 기본 제공 | 설정 기반 |
| 운영 레퍼런스 | 매우 풍부 | 상대적으로 제한적 | 제한적 |
| 커뮤니티 / 문서 | 업계 표준 수준 | 규모 작음 | 규모 작음 |
| 대규모 서비스 적용 사례 | 다수 | 제한적 | 제한적 |

Caddy는 설정이 간단하고 자동 HTTPS 등의 장점이 있으며,  <br>
H2O는 HTTP/2 성능과 경량성을 강점으로 하는 차세대 웹 서버라는 특징을 가진다.  

그러나 코독 프로젝트는 향후 다음과 같은 고도화를 계획하고 있다. <br>

- Docker 기반 배포 구조 전환  
- 무중단 배포(Blue-Green / Rolling)  
- 트래픽 증가 시 로드밸런싱 구조 확장  
- CI/CD 파이프라인 도입  

이러한 확장성을 고려할 때, <br>
**운영 레퍼런스가 풍부하고 업계 표준으로 널리 사용되는 Nginx가 장기적으로 더 안정적인 선택**이라고 판단하였다. <br>
또한 1단계(Big Bang, 단일 EC2) 환경에서는 성능 최적화보다는 <br>
**운영 안정성, 문서화 수준, 사용자 피드백 파악**이 더 중요한 판단 기준이 되므로, <br>
본 단계에서는 Nginx를 우선 채택하였다. <br>

---

#### 3.2.4 결론

**Nginx** <br>  
- 이벤트 기반 서버 모델 <br>  
- 정적 파일 서빙 + Reverse Proxy를 단일 구성으로 제공 <br>  
- ALB와 같은 추가 인프라 없이도 운영이 가능 <br>  
- /api(Spring Boot)와 /ai(FastAPI) 경로를 단일 도메인에서 명확히 분기할 수 있음 <br>  
- 운영 레퍼런스가 풍부하고 업계 표준으로 널리 사용됨 <br>  
- 향후 고도화 및 확장에도 그대로 활용 가능 <br>  

> 이와 같은 이유로 서비스의 1단계 배포 환경에 가장 적합한 선택지로 **Nginx를 채택**하였다. <br>  

---

## 3.3 인스턴스 선택 이유

본 절에서는 codoc 서비스의 **V1(MVP) 단계 운영 환경**에서 적합한 EC2 인스턴스 사양을 선정하기 위해,  
**서비스 특성 기반 트래픽 가정, 요청 패턴 분석, 실제 자원 사용 관측 결과**를 종합하여 판단 근거를 정리한다.

---

### 3.3.1 서비스 특성 및 트래픽 구조

본 서비스는 **코딩테스트 문제를 읽고 이해하는 과정을 핵심으로 하는 모바일 학습 플랫폼**이다.  
사용자의 즉각적인 반응이 요구되는 실시간 서비스(스트리밍, 채팅 등)와 달리,  
**인지 시간이 길고 체류 시간이 긴 구조**를 가지며, 요청은 간헐적으로 발생한다.

따라서 순간적인 고 RPS보다는,  
**낮은 RPS가 비교적 안정적으로 유지되는 웹 서비스 트래픽 패턴**을 가정하였다.

---

### 3.3.2 초기 사용자 규모 가정

1. MVP 단계 기준으로 **MAU 100명, DAU 50명**을 목표로 산정하였다.  
2. 교육기관 내 배포를 통해 초기 사용자 확보가 가능하다고 판단하였으며,  
   사용자 반응과 추가 홍보 효과를 고려할 때 **MAU 대비 30~50% 수준의 DAU 확보가 가능**할 것으로 보았다.  
3. 피크 타임 기준 **최대 50명 수준의 동시 접속**이 발생할 것으로 가정하였다.

---

### 3.3.3 피크 타임 주요 사용 흐름

1. 피크 타임 동안 주요 사용 기능은 **문제 탐색 및 문제 풀이 과정**이라고 판단하였다.  
2. 문제 탐색 단계는 평균 **5분**, 문제 풀이 단계는 평균 **10분**의 이용 시간이 소요된다고 가정하였다.

---

### 3.3.4 사용자 1명 기준 요청 수 가정

1. 문제 탐색 단계에서는 필터 변경, 무한 스크롤, 문제 진입 및 이탈을 포함하여 **약 15회의 조회 요청**이 발생한다고 가정하였다.  
2. 문제 풀이 단계에서는 **총 30회의 요청**이 발생한다고 가정하였다.  
   - LLM 기반 챗봇 이용 요청: 약 20회  
   - 요약 카드 및 퀴즈 풀이 결과 저장 요청: 약 10회  
3. 이를 종합하여, 한 명의 사용자가 하나의 문제를 **탐색 → 풀이 완료**까지 진행하는  
   약 **15분의 학습 사이클 동안 약 40~50회의 HTTP 요청**이 발생한다고 판단하였다.

요약하면,  
**“한 명의 사용자 / 하나의 문제(탐색 → 풀이 완료) / 약 15분 / 총 요청 수 40~50회”**의 패턴이다.

---

### 3.3.5 RPS 산정

1. 계산의 단순화를 위해 평균적으로 **사용자 1명당 1분에 약 4회의 요청**이 발생한다고 가정하였다.  
2. 피크 타임 동시 접속자 수를 50명으로 산정할 경우,  
   - `4 × 50 / 60 ≒ 3~4 RPS`로 계산된다.  
3. 이에 따라 피크 타임 기준 RPS는 **3~4 수준**으로 판단하였다.

이는 고성능 서버를 요구하는 구조가 아닌,  
**저 RPS 기반의 일반적인 웹 서비스 트래픽 패턴**에 해당한다.

---

### 3.3.6 요청 특성 및 병목 요소 분석

1. 전체 요청 중 약 **1 RPS는 외부 LLM API 호출을 포함한 챗봇 요청**으로 발생할 것으로 분석하였다.  
2. 해당 요청은 응답 지연 시간이 길 수 있으나, CPU 연산보다는 **외부 API 대기 시간(IO 대기)**이  
   주요 병목 원인이 될 가능성이 높다고 판단하였다.

즉, 병목은 **CPU 연산 능력보다 메모리 안정성과 대기 시간 처리 구조**에 더 크게 영향을 받는다고 판단하였다.  

이에 따라, 실제 운영 환경에서 메모리 사용량과 시스템 안정성을 검증하기 위해  
**초기 Big Bang 배포 구조에서 자원 사용량을 직접 관측**하였다.

---

### 3.3.7 자원 관측 환경: 초기 Big Bang 배포 구조

실제 자원 사용 관측은 다음과 같은 **단순 CRUD 중심 기능만을 구현한 상태의 Big Bang 배포 환경**에서 수행하였다.

- 글 목록 조회  
- 글 작성 / 수정 / 삭제  
- 댓글 작성 / 수정 / 삭제  
- 회원가입 / 로그인 / 탈퇴  

해당 단계에서는 실시간 스트리밍, 고빈도 연산, 대규모 데이터 처리와 같은 고부하 기능은 포함하지 않았으며,  
**요청 빈도는 낮고 사용자의 체류 시간이 긴 전형적인 웹 서비스 패턴**에 해당한다.

즉, 본 절에서 제시하는 자원 사용 수치는  
**실제 운영 환경에서 단일 EC2 인스턴스에 프론트엔드(Nginx), 백엔드(Spring Boot), 데이터베이스(MySQL)를 통합 배포한 Big Bang 구조**를 기준으로 측정한 결과이다.

---

### 3.3.8 실제 자원 사용 관측 결과 (초기 CRUD 기준)

단일 인스턴스 환경에서 **Spring Boot + MySQL + Nginx**를 동시에 실행하여 관측한 자원 사용량은 다음과 같다.

#### (1) 프론트엔드(Nginx)

- React 정적 파일을 Nginx로 직접 서빙  
- 별도 런타임(Node.js 등) 없음  
- 메모리 사용량  
  - Master Process: 약 1.3MB  
  - Worker 합계: 약 7.5MB  
  - **총 약 9MB 수준**

→ 프론트엔드 자원 사용은 **인스턴스 사양 결정에 거의 영향 없음**

#### (2) 백엔드(Spring Boot)

- 초기 기동 직후 기준  
  - JVM RSS: 약 136MB  
  - Metaspace: 약 46MB  
  - GC 발생 빈도 및 시간: 매우 낮음  

→ 단순 CRUD 구조에서는 **안정적인 메모리 사용 패턴**

#### (3) MySQL 및 시스템 메모리 (t3.micro, 1GB RAM)

- 총 RAM: 약 914MB  
- Available Memory: 약 337MB  
- **Swap 사용량: 약 437MB**

→ 이미 메모리 부족으로 swap이 발생하고 있으며, 다음과 같은 문제가 관측되었다.

- Spring Boot 재기동 지연  
- 배포 중 응답 지연 및 타임아웃 가능성  
- MySQL 임시 테이블 생성 시 순간 메모리 피크  
- swap thrashing으로 인한 전반적인 응답 성능 저하  

즉, **t3.micro 환경은 트래픽 증가 여부와 무관하게 구조적으로 불안정한 상태**임을 확인하였다.

---

## 3.3.8-1 부하 테스트 환경 및 시나리오

실제 운영 환경과 유사한 조건에서 인스턴스 사양별 안정성을 비교하기 위해  
k6 기반 부하 테스트를 수행하였다.

### 테스트 환경
- 배포 구조: 단일 EC2 인스턴스 (Nginx + Spring Boot + MySQL 통합)
- 프론트엔드: React 정적 파일 (Nginx 서빙)
- 백엔드: Spring Boot (API)
- 데이터베이스: MySQL
- 테스트 도구: k6 (local 실행)

### 테스트 시나리오
- 동시 사용자: 50명
- 사용자 흐름: 로그인 → 게시글 목록 조회 → 게시글 작성
- 지속 시간: 2분
- V1 기준 피크 트래픽(동시 30~50명) 가정

본 테스트는 V1 단계에서 예상되는 주요 사용자 흐름을 재현하여,  
**실제 인스턴스 사양별 처리 가능성과 운영 안정성을 검증**하는 목적이다.

---

## 3.3.8-2 t3.micro vs t3.small 부하 테스트 결과 비교

| 항목 | t3.micro (1GB + swap 2GB) | t3.small (2GB) |
|------|---------------------------|----------------|
| 요청 성공률 | 100% | 100% |
| 평균 응답 시간 | 약 528ms | 약 687ms |
| p95 응답 시간 | 약 1.42s | 약 1.74s |
| 처리량(RPS) | 약 34 req/s | 약 30 req/s |
| HTTP 에러율 | 0% | 0% |
| Swap 사용 | 지속 발생 (300MB 이상) | 없음 |
| 메모리 여유 | 60~80MB 수준 | 수백 MB |

<details>
  <summary><strong>부하테스트 결과 - t3.micro</strong></summary>
<img width="766" height="765" alt="micro" src="https://github.com/user-attachments/assets/1b382bec-c775-47bb-84bb-ead08b52640d" />
</details>

<details>
  <summary><strong>부하테스트 결과 - t3.small</strong></summary>
<img width="771" height="780" alt="small" src="https://github.com/user-attachments/assets/b7599792-7498-4013-9651-4cb478e3ac68" />
</details>

테스트 결과, 두 인스턴스 모두 기능적으로는 요청을 정상 처리하였으며,  
단순 CRUD 기반 V1 트래픽에서는 평균 응답 속도와 처리량의 차이가 크지 않았다.

이는 본 서비스가 CPU 연산보다는 DB I/O, 외부 API 대기, JSON 직렬화 등  
**I/O 및 메모리 의존도가 높은 구조**이기 때문으로 판단된다.

---

## 3.3.8-3 micro 환경에서 관측된 구조적 한계

t3.micro 환경에서는 다음과 같은 상태가 지속적으로 관측되었다.

- 실제 메모리 사용량: 약 760~780MB / 914MB
- Swap 사용량: 약 300MB 이상 지속
- Free Memory: 60~80MB 수준
- 순간 load average: 7 이상

이는 요청 처리 자체는 가능하나, 다음과 같은 운영 리스크가 상존하는 상태임을 의미한다.

- JVM 재기동 시 응답 지연 및 기동 시간 증가
- MySQL 임시 테이블 생성, 캐시 확장 시 메모리 피크 발생 가능
- swap thrashing으로 인한 응답 시간 급격한 변동
- 장기 운영 시 예기치 못한 타임아웃 및 장애 가능성

즉, **t3.micro는 트래픽 증가 여부와 무관하게 메모리 측면에서 구조적으로 불안정한 운영 상태**임을 확인하였다.

---

## 3.3.9 V1 기능 확장에 따른 메모리 증가 예상

V1 단계에서는 기존 CRUD 외에 다음 기능이 추가된다.

- OAuth 기반 소셜 로그인
- LLM 연동 챗봇 기능
- 요약 카드 생성
- 퀴즈 도메인 및 관련 비즈니스 로직

이에 따라 다음과 같은 자원 증가가 예상된다.

- DTO 및 도메인 객체 증가
- 응답 Payload 크기 증가
- 외부 API 호출 대기 중 스레드 유지
- JSON 직렬화/역직렬화 비용 증가

예상 메모리 사용량:
- 평균 RSS: 약 250~450MB
- 피크 RSS: 약 400~700MB (챗봇/요약 요청 동시 발생 시)

---

## 3.3.10 인스턴스 타입별 판단

| 인스턴스 | 메모리 | 평가 |
|----------|--------|------|
| t3.micro | 1GB | 이미 swap 발생 → 운영 환경으로 부적합 |
| t3.small | 2GB | 이론적 운영 가능, 그러나 피크 상황·배포 안정성 여유 부족 |
| **t3.medium** | **4GB** | JVM 피크, MySQL 메모리, OS 캐시 고려 시 안정적 운영 가능 |
| t3.large | 8GB | 장기 확장성은 우수하나 V1 트래픽 대비 과도한 사양 |

---

## 3.3.11 실측 기반 인스턴스 선택 결론

본 서비스는 피크 타임 기준 RPS 3~4 수준의 저트래픽 구조를 가지며,  
병목 요인은 CPU 연산보다는 **메모리 안정성과 I/O 대기 처리 구조**에 더 크게 영향을 받는다.

실측 결과:

- t3.micro: 기능적으로는 처리 가능하나, swap 의존 및 메모리 여유 부족으로 운영 안정성 미확보
- t3.small: 이론적으로 가능하나, 배포 및 피크 상황에서 안정성 여유 부족
- **t3.medium(4GB RAM): 메모리 여유 확보, swap 미사용, 장기 운영 및 배포 안정성 확보**

따라서 V1 운영 환경의 현실적인 최소 안정 사양은 **t3.medium(4GB RAM)**이며,  
성능 향상이 아닌 **운영 안정성과 배포 리스크 감소를 목적으로 한 선택**으로 판단한다.

---

## 3.3.12 향후 검증 계획

본 단계에서는 프리티어 환경 제약으로 인해 t3.micro와 t3.small 인스턴스만을 대상으로
부하 테스트 및 자원 사용 관측을 수행하였다.

그러나 실제 운영 환경에서는 V1 서비스의 안정성을 보다 정밀하게 검증하기 위해,
다음과 같은 추가 실험을 단계적으로 수행할 계획이다.

- t3.medium 환경에서 동일한 k6 시나리오(동시 50명, 로그인/목록/작성 흐름) 재실행
- 평균 응답 시간, p95 응답 시간, RPS, 메모리 사용량, Swap 발생 여부 비교 분석
- GC 로그, MySQL 메모리 사용 패턴, I/O wait 비율 등 시스템 레벨 지표 수집
- 배포(재기동) 시 메모리 피크 및 기동 시간 변화 관측

이를 통해 본 문서에서 제시한 **“t3.medium이 V1 운영 환경의 최소 안정 사양”이라는 가설을
정량적 지표로 검증**할 예정이다.

---

## 4. 배포 아키텍처
### 4.1 전체 구성 요약
- EC2 1대
- Nginx
- React 정적 파일
- Spring Boot API
- FastAPI (내부 AI 서비스)

---

### 4.2 요청 흐름
- Client → Nginx
- / → React 정적 파일
- /api → Spring Boot
- /ai → FastAPI

---

## 5. 배포 방식

### 5.1 단일 인스턴스 기반 수동(Big Bang) 배포 방식

본 서비스(코독)는 **Big Bang 방식의 수작업 배포**를 사용한다.

- AWS **CPU EC2 인스턴스** 1대에 프론트엔드, 백엔드, DB(MySQL)를 통합 배포  
- 배포는 자동화 없이, **직접 SSH 접속 및 수동 명령어 실행**을 통해 수행  

---

## 5.2 배포 방식 도입 배경

### 5.2.1 서비스 현황

| 항목 | 내용 |
|------|------|
| 서비스 구성 | 프론트엔드(React), 백엔드(Spring Boot), AI(FastAPI + LangGraph) |
| 개발 인원 | BE 2명, AI 2명, 클라우드 2명 (총 6명) |
| 사용자 규모 | V1 기준 약 100~150명 (팀/지인/카테부 기준 초기 유입 수준) |
|  | V2 기준 약 약 500 ~ 1,000명 (DAU 100~300 수준 가정) |
|  | V3 기준 약 5,000 ~ 10,000명 (백준의 극히 하위 구간만 가정)|
| 트래픽 특성 | 특정 시간대(출퇴근 시간/저녁 8시 문제 풀이 이벤트)에 집중 |

초기 사용자 수가 적고, 트래픽이 특정 시간대에 집중되어 있어  
**짧은 다운타임은 감수 가능한 수준**이라고 판단하였다.

---


### 5.2.2 배포 방식 도입 배경

#### 리소스 제약
- 초기 단계에서 CI/CD, 무중단 배포 인프라에 투자할 인력·시간이 제한적  
- 자동화 구축보다 **핵심 기능 구현과 사용자 피드백 확보가 더 중요**

#### 기술적 고려사항
- 서비스는 아직 **복잡한 마이크로서비스 아키텍처를 요구하지 않음**
- 단일 CPU EC2 인스턴스에서 다음 구성 요소를 함께 운영
  - Nginx
  - React 정적 파일
  - Spring Boot API
  - MySQL
- AI 서비스는 GPU가 필요한 특성상 **RunPod 외부 GPU 서비스**로 분리

#### 비즈니스적 판단
- 빠른 MVP 완성과 시장 반응 검증이 최우선 목표
- DAU 약 100명 기준, 배포 시 **3~5분 내외 다운타임은 허용 가능**
- 향후 사용자 수 증가 시 CI/CD 및 무중단 배포로 점진적 전환 예정

---

## 5.3 현행 배포 방식의 주요 문제점 및 한계

### 5.3.1 시간 및 효율성 측면

- **총 배포 소요 시간 증가**
  - 프론트 빌드 및 배포
  - 백엔드 빌드 및 재기동
  - AI 서비스 이미지 교체 및 재시작
- **다운타임 발생**
  - Spring Boot 재기동 시 API 중단
  - AI 서비스 재시작 시 AI 기능 중단
  - 평균 3~5분간 서비스 핵심 기능 이용 불가
- **AI 연동 실패 가능성**
  - 배포 중 AI API 호출 실패
  - 요약 카드, 분석 리포트 생성 요청 실패 가능(V2 기준)

---

### 5.3.2 품질 및 안정성 문제

- **인적 오류 위험**
  - 명령어 오타, 순서 오류 가능
- **배포 순서 의존성**
  - AI API 변경 → 백엔드 연동 변경 → 프론트 반영
- **테스트 자동화 부재**
  - 배포 전/후 검증이 수동 테스트에 의존
- **긴급 대응 한계**
  - 장애 발생 시 즉각적인 롤백 어려움

---

### 5.3.3 환경 불일치 문제

- 로컬/운영 환경 간 버전 차이 (Java, Node.js, Python)
- 설정 파일 수동 관리로 인한 누락 가능
- API Key, DB 정보 수동 관리로 인한 보안 리스크

---

## 5.4 향후 확장성 측면에서의 제약

### 5.4.1 서버 리소스 병목
- 단일 CPU EC2에 모든 웹/백엔드 로직 집중
- 사용자 증가 시 CPU, 메모리 병목 위험

---

### 5.4.2 무중단 배포 불가
- Big Bang 배포 특성상 전체 서비스 중단 불가피
- 사용자 증가 시 배포 중단 → 사용자 이탈 가능성 증가

> 예상 다운타임: 약 3~5분

---

### 5.4.3 기능별 독립 확장 어려움
- 프론트/백엔드가 단일 인스턴스에 통합
- 특정 컴포넌트만 독립 확장 불가
- 이벤트 트래픽 대응 시 구조 재설계 필요

---

### 5.4.4 장애 발생 시 전체 영향
- 하나의 서비스 장애가 전체 서비스로 확산
- 헬스체크, 자동 복구, 이중화 구조 부재

---

### 5.4.5 롤백 및 버전 관리 한계
- 이전 버전 아티팩트 자동 보관 체계 없음
- 수동 롤백 의존 → 신뢰성 낮음

---

## 5.5 배포 절차 설명서

### 5.5.1 배포 시점

- 사용자 트래픽이 가장 낮은 시간대인 오전 3시 ~ 6시  
- 이벤트(기습 퀴즈 등) 일정이 없는 날을 우선 선택  

#### 배포 중 사용자 안내 정책

> 본 서비스는 Big Bang 방식 배포 특성상 배포 중 일시적인 다운타임이 발생한다.  
> 해당 시간 동안 사용자의 혼란을 최소화하기 위해,  
> 배포 진행 시점에는 **“서비스 점검 중” 안내 화면**을 노출하여  
> 서비스가 일시적으로 제한됨을 명확히 안내한다.  
> 이는 무중단 배포 도입 이전 단계에서 적용하는 최소한의 운영 UX 대응 방안이다.

---

### 5.5.2 담당자

| 역할 | 담당자 | 설명 |
|------|--------|------|
| 프론트엔드 배포 | 클라우드 1 | React 코드 최신화, 빌드 수행 및 정적 파일을 EC2의 Nginx에 반영 |
| 백엔드 배포 | 클라우드 1 | Spring Boot 코드 최신화, Gradle 빌드 및 애플리케이션 재기동 |
| AI 서버 배포 | 클라우드 2 | EC2 내부 FastAPI(AI 서비스) 코드 업데이트 및 서버 재시작 |
| 로그 및 모니터링 | 클라우드 2 | EC2 서버 로그 확인, 배포 이후 에러 및 이상 동작 모니터링 |
| 장애 대응 | 클라우드 1, 2 | 배포 실패 또는 서비스 장애 발생 시 즉각적인 원인 분석 및 복구 대응 |

---

### 5.5.3 배포 체크리스트

**[1단계] 배포 전 사전 점검 (약 2~3분)**

- `main` 브랜치 최신 상태 확인
- EC2 인스턴스 CPU / 메모리 / 디스크 상태 점검
- FastAPI AI 서비스 헬스 체크 (내부 API Ping)

**[2단계] 프론트엔드 배포 (약 3~4분)**

- 로컬 환경에서 React 빌드 수행

```bash
npm install
npm run build
```
- 빌드 결과물(build/)을 EC2 서버로 복사
- Nginx 정적 파일 디렉토리 교체 및 설정 확인

**[3단계] 백엔드 배포 (약 3~4분)**
- EC2 서버에서 Spring Boot 애플리케이션 중지

- Gradle 빌드 수행
```
./gradlew clean build
```
- 새로운 JAR 파일 실행
```
java -jar app.jar
```
**[4단계] AI 서버 배포 (약 2~3분)**
- EC2 내부 FastAPI(AI 서비스) 코드 최신화
- FastAPI 서버 재시작

**[5단계] 배포 후 검증 (약 2분)**
- 웹 페이지 정상 접속 여부 확인
- Spring Boot API 정상 응답 확인
- AI 기능 호출 및 결과 반환 여부 확인

---

### 5.5.4 수행 명령어

<details>
  <summary>nginx.conf</summary>

```
  server {
    listen 80;
    server_name codoc.com www.codoc.com;

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header Host $host;
    }

    location /ai/ {
        proxy_pass http://localhost:5000/;
        proxy_set_header Host $host;
    }
}
```

</details>

<details> <summary>배포 환경 구축</summary>

```
#!/bin/basn
# Python
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git

# Java
sudo apt install -y openjdk-17-jdk
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Node
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# MySQL
sudo apt install -y mysql-server
sudo systemctl enable mysql
sudo systemctl start mysql

# Nginx
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx

```

</details>

<details> <summary>배포 전 확인 및 수행사항</summary>
환경변수 설정

```
#!/bin/bash
export TZ=Asia/Seoul

export SPRING_PROFILES_ACTIVE=prod
export DB_URL="jdbc:mysql://localhost:3306/app_db"
export DB_USERNAME="app_user"
export DB_PASSWORD="app_password"

export AI_HOST="0.0.0.0"
export AI_PORT="8000"

```

사전 검증 스크립트
```
REQUIRED_ENV_VARS=(TZ SPRING_PROFILES_ACTIVE DB_URL DB_USERNAME DB_PASSWORD AI_HOST AI_PORT)

for VAR in "${REQUIRED_ENV_VARS[@]}"; do
  [ -z "${!VAR}" ] && exit 1
done

systemctl is-active --quiet mysql || exit 1

for PORT in 8080 8000; do
  lsof -i :"$PORT" || true
done

mkdir -p /home/ubuntu/{fe,be,ai}/releases
chmod o+x /home/ubuntu
```

</details>


<details> <summary>기존 프로세스 제거</summary>

```
#!/bin/bash
set -e

# Fast api
AI_PIDS=$(pgrep -f "uvicorn" || true)

if [ -n "$AI_PIDS" ]; then
  echo "FastAPI 프로세스 종료 시도"
  kill $AI_PIDS
  sleep 2
else
  echo "FastAPI 실행 중인 프로세스 없음"
fi


# BE
BE_PID_BY_PORT=$(lsof -t -i:8080 || true)

if [ -n "$BE_PID_BY_PORT" ]; then
  echo "Back-End 프로세스 종료 시도 (PID: $BE_PID_BY_PORT)"
  kill $BE_PID_BY_PORT
  sleep 3
else
  echo "8080 포트 사용 중인 프로세스 없음"
fi
```

</details>


<details> <summary> Front-End 배포</summary>

```
#!/bin/bash
set -e

BASE=/home/ubuntu/fe
SRC=$BASE/source
REL=$BASE/releases/$(date +%Y%m%d_%H%M%S)
CUR=$BASE/current
PREV=$BASE/prev

# 빌드 (Next.js인 경우 output: 'export' 설정 필요)
cd $SRC
git pull
npm install && npm run build

# 빌드 결과물(out 또는 dist)만 릴리즈로 복사
mkdir -p $REL
cp -r out/* $REL/  # Next.js 정적 빌드 기준

# 링크 교체 (Nginx는 CUR만 보고 있으면 됨)
[ -L $CUR ] && ln -sfn "$(readlink -f $CUR)" $PREV
ln -sfn $REL $CUR

echo "Static Deploy Success: $REL"
```

### 롤백 스크립트
```
#!/bin/bash
set -e

BASE=/home/ubuntu/fe
CUR=$BASE/current
PREV=$BASE/prev

[ ! -L $PREV ] && echo "No prev" && exit 1

# 롤백
TARGET=$(readlink -f $PREV)
ln -sfn $TARGET $CUR

echo "Static Rollback Success: $TARGET"
```

</details>

<details> <summary> Back-End 배포</summary>

### 배포 스크립트
```
#!/bin/bash
set -e

BASE=/home/ubuntu/be
SRC=$BASE/source
REL_BASE=$BASE/releases
CUR=$BASE/current
PREV=$BASE/prev

mkdir -p $SRC $REL_BASE

# 1. 소스 업데이트 및 빌드
cd $SRC
if [ -d .git ]; then
  git pull
else
  git clone <BE_REPO_URL> .
fi

chmod +x gradlew
./gradlew clean build -x test # 테스트 제외는 선택

# 2. 새 릴리즈 생성 및 JAR 복사
REL=$REL_BASE/$(date +%Y%m%d_%H%M%S)
mkdir -p $REL
cp build/libs/*.jar $REL/app.jar

# 3. 기존 프로세스 종료 (포트 8080 등 점유 방지)
if [ -L $CUR ] && [ -f $CUR/app.pid ]; then
  echo "Stopping old process..."
  kill $(cat $CUR/app.pid) || true
  sleep 3 # Java 프로세스가 완전히 종료될 시간 확보
fi

# 4. 심볼릭 링크 교체 (기존 CUR을 PREV로 백업)
if [ -L $CUR ]; then
  ln -sfn "$(readlink -f $CUR)" $PREV
fi
ln -sfn $REL $CUR

# 5. 실행
cd $CUR
nohup java -jar app.jar > app.log 2>&1 &
echo $! > app.pid

echo "Java Deploy Success: $REL"
```

### 롤백 스크립트
```
#!/bin/bash
set -e

BASE=/home/ubuntu/be
CUR=$BASE/current
PREV=$BASE/prev

# 1. 이전 버전 존재 확인
if [ ! -L $PREV ]; then
  echo "Rollback failed: No previous version (PREV) found."
  exit 1
fi

# 2. 현재 프로세스 종료
if [ -f $CUR/app.pid ]; then
  kill $(cat $CUR/app.pid) || true
  sleep 3
fi

# 3. 롤백 실행 (PREV의 실제 경로를 CUR로 설정)
TARGET=$(readlink -f $PREV)
ln -sfn $TARGET $CUR

# 4. 실행
cd $CUR
nohup java -jar app.jar > app.log 2>&1 &
echo $! > app.pid

echo "Java Rollback Success: $TARGET"
```



</details>


<details> <summary> AI 배포</summary>

### 배포 스크립트
```
#!/bin/bash
set -e

BASE=/home/ubuntu/ai
SRC=$BASE/source
REL_BASE=$BASE/releases
CUR=$BASE/current
PREV=$BASE/prev

mkdir -p $SRC $REL_BASE

# 1. 소스 업데이트
cd $SRC
if [ -d .git ]; then
  git pull
else
  git clone <AI_REPO_URL> .
fi

# 2. 새 릴리즈 생성
REL=$REL_BASE/$(date +%Y%m%d_%H%M%S)
mkdir -p $REL
cp -r . $REL

# 3. 기존 프로세스 종료 (포트 점유 방지)
if [ -L $CUR ] && [ -f $CUR/app.pid ]; then
  kill $(cat $CUR/app.pid) || true
fi

# 4. 심볼릭 링크 교체 (기존 CUR을 PREV로 백업)
if [ -L $CUR ]; then
  ln -sfn "$(readlink -f $CUR)" $PREV
fi
ln -sfn $REL $CUR

# 5. 실행
cd $CUR
source venv/bin/activate
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > app.log 2>&1 &
echo $! > app.pid

echo "Deploy Success: $REL"
```

### 롤백 스크립트

```
#!/bin/bash
set -e

BASE=/home/ubuntu/ai
CUR=$BASE/current
PREV=$BASE/prev

# 1. 이전 버전 존재 확인
if [ ! -L $PREV ]; then
  echo "Rollback failed: No previous version found."
  exit 1
fi

# 2. 현재 프로세스 종료
[ -f $CUR/app.pid ] && kill $(cat $CUR/app.pid) || true

# 3. 롤백 실행 (PREV가 가리키던 실제 경로로 CUR 업데이트)
TARGET=$(readlink -f $PREV)
ln -sfn $TARGET $CUR

# 4. 실행
cd $CUR
source venv/bin/activate
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > app.log 2>&1 &
echo $! > app.pid

echo "Rollback Success: $TARGET"
```

</details>


<details> <summary> 모니터링</summary>

```
#!/bin/bash

# 1. 설정 변수
INTERVAL=2
BASE="/home/ubuntu/monitor/logs"
mkdir -p "$BASE"

ALL="$BASE/all.csv"
JAVA="$BASE/java.csv"
PY="$BASE/python.csv"
MYSQL="$BASE/mysql.csv"
NGINX="$BASE/nginx.csv"

HEADER="timestamp,target,pid,cpu_pct,mem_mb"

# 2. 헤더 생성 (따옴표 사용 권장)
for FILE in "$ALL" "$JAVA" "$PY" "$MYSQL" "$NGINX"; do
  [ -f "$FILE" ] || echo "$HEADER" > "$FILE"
done

# 3. 함수 정의는 반복문 '밖'으로 빼는 것이 성능상 좋습니다.
collect () {
  local TARGET=$1
  local FILE=$2
  
  # pgrep 시 스크립트 자체(monitor.sh)가 검색되지 않도록 필터링하거나 정확한 패턴 사용
  PIDS=$(pgrep -f "$TARGET" | grep -v "$$" || true)
  
  for PID in $PIDS; do
    # ps 결과가 없을 경우를 대비해 에러 출력 방지(2>/dev/null)
    # awk 처리 시 결과값이 비어있지 않은지 확인
    STAT=$(ps -o %cpu=,rss= -p "$PID" 2>/dev/null | awk '{printf "%.2f,%.2f", $1, $2/1024}')
    
    if [ -n "$STAT" ]; then
      LINE="$TS,$TARGET,$PID,$STAT"
      echo "$LINE" >> "$ALL"
      echo "$LINE" >> "$FILE"
    fi
  done
}

# 4. 메인 루프
while true; do
  TS=$(date "+%Y-%m-%d %H:%M:%S")

  collect "java"    "$JAVA"
  collect "uvicorn" "$PY"
  collect "mysqld"  "$MYSQL"
  collect "nginx"   "$NGINX"

  sleep "$INTERVAL"
done

```

</details>

---

### 5.6 배포 아키텍처 다이어그램

### 5.6.1 배포 아키텍처 다이어그램
<img width="600" height="300" alt="빅뱅" src="https://github.com/user-attachments/assets/7b70b861-677e-4323-a298-bbadb29b7d21" />

---

### 5.7 배포 전후 한눈에 볼 수 있게 도식화
<img width="1101" height="500" alt="배포 프로세스 수정 drawio" src="https://github.com/user-attachments/assets/5935fc15-fba7-4050-abad-8857215ce172" />
