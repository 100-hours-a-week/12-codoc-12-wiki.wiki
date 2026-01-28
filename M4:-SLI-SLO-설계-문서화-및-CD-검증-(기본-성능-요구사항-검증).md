# SLI/SLO 검증 설계 문서

## 1. 목적 (왜 CD에서 검증하는가)

본 문서는 Codoc 서비스의 CD 단계에서  
배포 직후 서비스가 정상적으로 제공되는지 검증하기 위한 SLI/SLO 기준을 정의한다.

CD 단계에서의 검증 목적은 다음과 같다.

1. **배포 직후 기본적으로 기대하는 SW 기능이 정상적으로 제공되고 있는가를 확인**한다.  
   → 단순히 서버가 실행되는지를 넘어서, 사용자가 접근 가능한 상태인지 확인한다.

2. CD 과정에서 **사용자가 주로 사용할 것이라 예상되는 핵심 기능을 선정하여 검증**한다.  
   → 모든 API를 검사하는 것이 아니라, 사용자 플로우를 대표하는 기능만 확인한다.

3. 최종적으로 **배포해도 되는가?** 를 판단하기 위한 품질 게이트를 제공한다.

---

## 2. 측정 대상 엔드포인트

Codoc 서비스는 Front, Backend, AI(FastAPI), 그리고 Backend→AI 연동 구조로 구성된다.  
따라서 CD 단계에서 다음 Health Endpoint를 기준으로 검증한다.

---

### 2.1 AI Healthcheck

- Endpoint  
  `https://codoc.cloud/ai/healthcheck`

- 검증 목적  
  - AI 서버가 정상적으로 실행되고 있는가  
  - LLM 추론 서버와 연결이 되어있는가  
  - VectorDB/Qdrant 등 AI 의존성이 정상인가

- 의미  
  → “AI 서비스가 단독으로 살아있는 상태”를 확인한다.

---

### 2.2 Backend Healthcheck

- Endpoint  
  `https://codoc.cloud/api/health`

- 검증 목적  
  - Backend 서버가 정상적으로 배포되었는가  
  - DB 연결이 정상인가  
  - 기본적인 요청 처리와 데이터 업로드가 가능한가

- 의미  
  → “Backend 서비스가 단독으로 살아있는 상태”를 확인한다.

---

### 2.3 Frontend Healthcheck

- Endpoint  
  `https://codoc.cloud/`

- 검증 목적  
  - 메인 페이지 응답 성공 여부  
  - index.html에서 로딩되는 js/css 파일이 정상인가  
  - 정적 아티팩트의 해시가 배포된 아티팩트 해시와 동일한가

- 의미  
  → “사용자가 실제 서비스 화면에 접근 가능한가”를 확인한다.

---

### 2.4 Backend → FastAPI 연동 Healthcheck

- Endpoint  
  `https://codoc.cloud/api/ai-health`

- 검증 목적  
  - Backend가 AI 서버와 통신 가능한가  
  - Backend → FastAPI 호출이 정상 수행되는가

- 서비스 플로우 의미  
  Codoc의 문제풀이 플로우는 다음 순서로 진행된다.

1. 로그인  
2. 메인페이지 접속  
3. 문제 목록 조회  
4. 문제 상세 진입  
5. 문제 읽기  
6. 챗봇과 대화하기  
7. 요약 문제 풀기  
8. 퀴즈 풀기  
9. 완료  

- 추가 확인
- AI VectorDB에 로그가 정상적으로 쌓였는가  
- Backend에 사용자 히스토리가 저장되었는가

- 의미  
→ “사용자 입장에서 코독이 기능까지 정상 사용 가능한가”를 확인한다.

---

## 3. SLI 정의

### 3.1 SLI 정의표

| 구분 | SLI 항목 | 측정 방법 | 의미 |
|------|----------|----------|------|
| Availability | 성공률(2xx 비율) | Healthcheck 반복 호출 | 서비스가 살아있는가 |
| Latency | 응답시간 p95 | n회 호출 후 p95 계산 | 사용자 체감 속도 |
| Dependency | 연동 성공률 | `/api/ai-health` 성공 여부 | AI 기능 사용 가능 여부 |
| Error Rate | 4xx/5xx 비율 | 상태코드 집계 | 장애/설정 오류 감지 |

---

### 3.2 Backend SLI

- `/api/health` 성공률
- DB 연결 정상 여부
- API 응답 p95

---

### 3.3 Frontend SLI

- `/` 접근 성공률
- 정적 파일(js/css) 로딩 정상 여부
- 아티팩트 해시 불일치 여부

---

### 3.4 AI SLI

- `/ai/healthcheck` 성공률
- 모델 추론 서버 연결 상태
- 연동 요청 처리 가능 여부

---

## 4. SLO 기준

아래의 1, 2, 3 단계는 의존성을 가지고 순서대로 수행된다.  
전부 통과 시 CD 및 핵심 기능이 정상 동작하는 것으로 우선 판단한다.

---

### 4.1 옳게 배포 되었는가 (Deployment Correctness)

- Backend Healthcheck 수행  
- `/api/health`  
- 3초 간격 10회 수행  
- **성공 1회 이상 발생 시 통과**

- AI Healthcheck 수행  
- `/ai/healthcheck`  
- 3초 간격 5회 수행  
- **성공 1회 이상 발생 시 통과**

- Front Healthcheck 수행  
- `/`  
- js/css 아티팩트 해시가 일치하는지 확인  
- 3초 간격 10회 수행  
- **성공 1회 이상 발생 시 통과**

---

### 4.2 잘 연결 되었는가 (Dependency Connectivity)

- Backend → AI 연동 API 수행  
- `/api/ai-health`  
- Healthcheck 성공 이후 진행  
- 3초 간격 10회 수행  
- **성공 1회 이상 발생 시 통과**

- AI → LLM 연결 API 수행 (확장)  
- `/ai/chatbot`  
- Healthcheck 성공 이후 진행  
- 3초 간격 10회 수행  
- **성공 1회 이상 발생 시 통과**

---

### 4.3 핵심 기능이 정상 동작 하는가 (Core Flow Validation)

Codoc 문제풀이 플로우는 다음과 같다.

로그인  
→ 메인페이지 접속  
→ 문제 목록 조회  
→ 문제 상세 진입  
→ 문제 읽기  
→ 챗봇과 대화하기  
→ 요약 문제 풀기  
→ 퀴즈 풀기  
→ 완료  

- 질문 (추가 논의 필요)
  - 400번대 테스트도 진행해야 하는가?  
  - 챗봇 이용 시 유저 기록 저장 실패는 Spring이 올바로 실패 응답을 내려야 한다.  
  - 그렇다면 “올바른 4xx 반환”도 스모크 테스트에 포함해야 하는가?

- 추가 확인
  - AI VectorDB에 로그가 쌓였는가  
  - Backend에 사용자 히스토리가 저장되었는가

---

## 5. 오류 분류 규칙 (2xx/3xx/4xx/5xx, 타임아웃)

- **2xx/3xx**: 정상 성공으로 처리
- **5xx**: 서버 장애로 즉시 실패 처리 (Fail Fast)
- **4xx**
  - Healthcheck에서는 기본적으로 실패로 처리  
  - 의도된 인증/권한 케이스는 별도 정의 필요
- **Timeout**
  - 응답 없음은 장애로 간주하여 실패 처리

---

## 6. CD 검증 절차 (배포 → 웜업 → 테스트 → 판정 → 실패 시 조치)

1. 배포 수행
2. Warm-up 단계 (AI 서버 초기화)
3. Healthcheck 수행
4. Dependency Check 수행
5. Core Flow Smoke Test 수행
6. SLO 통과 여부 판정
7. 실패 시 배포 중단 및 대응 수행

---

## 7. 실패 시 대응

### 7.1 알림

- Discord 알림 전송
- 헬스체크 주기적 수행
- 실패 시 즉시 장애 알림 발송

---

### 7.2 수동 롤백

- 롤백 시나리오에 따라 검증된 이전 버전으로 복구한다.
- 롤백 기준 예시:
  - 5xx 비율 증가
  - AI 연동 실패 지속
  - p95 응답시간 급증

(추후 Rollback Scenario 문서와 연결)

---

## 8. 추가 운영 지표 (향후 확장)

- API 응답시간 p95 / p99
- 전체 Error Rate
- AI 추론 latency
- 에러버짓 기반 롤백 기준