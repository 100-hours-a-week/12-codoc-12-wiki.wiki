# 장애 대응 보고서

## 1. 장애 개요

### 1.1 장애 발생 배경

2026년 2월 5일 오후, Codoc 서비스 이용 중 일부 사용자에게 로그인 이후 **프로필 이미지 로딩 실패 및 로그인 완료 불가 현상**이 발생하였다.

본 장애는 애플리케이션 코드 오류가 아닌, **Nginx 레벨에서의 연결 자원 고갈로 인해 Backend upstream 연결이 차단된 인프라 장애**로 확인되었다.

---

### 1.2 장애 발생 일시

- **장애 발생 시간**:
    
    **2026-02-05 16:36 ~ 16:37 (KST)**
    
- **분석 범위**:
    
    **2026-02-05 16:30 ~ 17:00 (KST)**
    

---

### 1.3 영향 범위

- 로그인 이후 필수 API인 **`PATCH /api/user/profile` 요청 실패**
- 해당 요청 실패로 인해:
    - 프로필 이미지 로딩 불가
    - 로그인 완료 처리 실패
- 일부 사용자 세션에서 서비스 이용 불가 발생

---

## 2. 장애 상태 및 현상

### 2.1 사용자 관점 현상

- 로그인 시도 후 화면 전환이 완료되지 않음
- `/my` 페이지 진입 시 프로필 정보가 로딩되지 않음
- 재시도 시 동일 현상 반복

---

### 2.2 CPU 사용률 분석

- cpu
<img width="2652" height="1182" alt="image" src="https://github.com/user-attachments/assets/fa9fe940-6f06-44d8-84b2-76d3de0d1c79" />


- memory
<img width="2652" height="1182" alt="image" src="https://github.com/user-attachments/assets/a3cfbc23-7d10-4f24-a77f-5fa639843309" />



- CloudWatch `procstat_cpu_usage` 지표를 기반으로 CPU 사용률을 분석한 결과,
Spring Boot(Java), MySQL, FastAPI(Uvicorn), Qdrant 프로세스 모두에서
CPU 사용률이 **일시적으로 상승한 이후 빠르게 0%대 수준으로 감소**하는 패턴이 확인되었다.
- 특히 Java(Spring Boot) 및 MySQL 프로세스는
16:35 전후 최대치 이후 급격히 CPU 사용률이 하락하였으며,
FastAPI(Uvicorn) 및 Qdrant는 장애 구간 동안
유의미한 CPU 사용 증가가 관측되지 않았다.

### 2.3 해석

이러한 CPU 사용률 패턴은, 요청 트래픽이 애플리케이션 계층에서 처리되며 **CPU 병목을 유발한 상황이 아님**을 의미한다.

오히려 장애 발생 시점 이후 CPU 사용률이 급격히 감소한 점은, 요청 자체가 백엔드 프로세스까지 전달되지 못하고 프록시 계층(Nginx)에서 차단되었음을 시사한다.

즉, 본 장애는 애플리케이션 연산 부하나 CPU 자원 부족으로 인한 성능 장애가 아니라,
Nginx 레벨에서의 연결 자원(worker_connections) 고갈로 인해 신규 upstream 연결이 수립되지 못한 구조적 장애로 판단된다.

→ CPU가 낮아서 문제가 없었던 게 아니라 오히려 요청이 Nginx에서 막혀서 백엔드까지 못 갔기 때문에 CPU가 낮게 유지됐습니다.

### 2.4 서버 관점 공통 증상

- Backend(Spring) 및 FastAPI(AI) 애플리케이션 프로세스는 **정상 실행 중**
- CPU / Memory 관련 직접적인 장애 로그 없음
- 장애는 **Nginx 레벨에서 선제적으로 발생**

---

## 3. 장애 원인 분석

### 3.1 Nginx 로그 분석

### 3.1.1 Error Log 기반 사실 (16:30 ~ 17:00)

### 1) worker_connections 한계 도달

```
2026/02/05 16:36:34 [alert] 8567#8567: 768 worker_connections are not enough
```

- Nginx가 동시에 처리 가능한 연결 수(worker_connections = 768)에 도달
- 해당 시점부터 신규 연결 요청 처리 불가 상태 진입

### 2) upstream 연결 실패 발생

```python
2026/02/05 16:37:01 [alert] 8568#8568:
768 worker_connections are not enough while connecting to upstream,
client: 211.244.225.166,
request: "PATCH /api/user/profile HTTP/1.1",
upstream: "http://127.0.0.1:8080/api/user/profile",
referrer: "https://codoc.cloud/my"
```

- /api/user/profile PATCH 요청이 Backend(Spring, 127.0.0.1:8080)로 전달되기 전에 차단됨
- Backend 애플리케이션 로직은 **실행되지도 않음**
- 장애는 **Nginx → Backend upstream 연결 단계에서 발생**

### **3.2 Backend(Spring) 로그 분석**

- **분석 시간대**: 2026-02-05 16:30 ~ 17:00
- 확인된 로그:
    - 401 Unauthorized 응답 로그만 존재
    - 5xx, timeout, reject 관련 로그 없음

```python
{
  "path": "/api/",
  "status": 401,
  "service": "backend-api"
}
```

- Backend 서버는 정상적으로 요청을 처리 가능한 상태였음

### **3.3 FastAPI(AI) 로그 분석**

- **16:30 ~ 17:00 구간 로그 없음**
- FastAPI 종료 로그는 **15:25경**으로 확인됨
- 본 장애와 직접적인 관련 없음

---

## **4. 장애 원인 정리**

본 장애는 다음과 같은 흐름으로 발생하였다.

```python
정체불명의 고빈도 요청 또는 내부 요청 패턴 증가
→ Nginx worker_connections 고갈
→ 신규 upstream 연결 불가
→ /api/user/profile PATCH 요청 실패
→ 로그인 / 프로필 로딩 실패
```

- **핵심 원인**:
    
    Nginx 연결 자원(worker_connections) 한계 도달
    
- Backend 및 AI 애플리케이션 자체는 정상 상태

## **5. 개선 및 재발 방지 대책**

### 5.1 Nginx 설정 개선

### 5.1.1 worker_connections 상향

기존 Nginx 설정에서는 `worker_connections = 768`로 설정되어 있었으며,

이는 **한 worker 프로세스가 동시에 처리할 수 있는 연결 수의 상한**을 의미한다.

장애 발생 시점(2026-02-05 16:36경),

SSE(Streaming) 요청 및 keep-alive 연결이 누적된 상태에서

외부 비정상 요청까지 겹치며 동시 연결 수가 급증했고,

결과적으로 Nginx 연결 슬롯이 고갈되었다.

이에 따라 다음과 같이 설정을 상향 조정하였다.

- 변경 전: `worker_connections = 768`
- 변경 후: `worker_connections = 8192`

해당 수치는 다음 기준을 종합해 산정하였다.

- 단일 EC2 인스턴스 환경에서의 파일 디스크립터(`ulimit -n`) 여유
- SSE 연결이 장시간 유지되는 서비스 특성
- 내부 부하 테스트 결과 기준, 수천 단위 동시 연결까지 안정적으로 유지됨을 확인
- “일시적인 트래픽 스파이크 + 장기 연결 혼재 상황”을 감내할 수 있는 최소 안전선

이를 통해 단기적인 동시 연결 폭증 상황에서도

Nginx 자체에서 연결 생성이 차단되는 구조적 한계를 완화하였다.

---

### 5.1.2 연결/요청 제어(limit_conn / limit_req) 추가

이번 장애의 본질은 “요청 처리 지연”이 아닌,

**연결이 장시간 점유되며 Nginx의 연결 슬롯이 고갈된 것**에 있었다.

특히 다음과 같은 트래픽 특성이 확인되었다.

- SSE 및 keep-alive 기반의 장기 연결
- 외부 자동화 스캔 또는 비정상 고빈도 요청
- 특정 IP 단위로 순간적인 연결 및 요청 집중

이에 따라, 단순히 `worker_connections`를 늘리는 것만으로는

동일 유형의 장애가 재발할 수 있다고 판단하여

**IP 단위 연결/요청 제어 정책을 추가**하였다.

### 적용 목적

- 특정 IP 또는 NAT 환경에서의 연결 자원 독점 방지
- 외부 스캔/봇 트래픽으로 인한 연결 슬롯 고갈 예방
- 정상 사용자 요청이 우선적으로 처리될 수 있는 구조 확보

### 적용 정책 개요

- `limit_conn`
    - IP별 동시 연결 수 제한
    - 장시간 연결(SSE 포함)로 인한 슬롯 점유 방지
- `limit_req`
    - IP별 요청 속도 제한
    - 순간적인 요청 폭주(spike) 완화
    - burst 범위 내 정상 트래픽은 지연 없이 허용
- 기본 타임아웃 조정
    - 과도하게 오래 유지되는 idle 연결을 빠르게 정리
    - 연결 슬롯 회수 속도 개선

해당 설정은 “정상 사용자 경험을 해치지 않는 선”을 기준으로

운영 중 관측 결과에 따라 점진적으로 조정 가능하도록 설계하였다.

---

### 5.1.3 핵심 엔드포인트(`/api/user/profile`) 보호 강화

`/api/user/profile` 엔드포인트는 로그인 이후 반드시 호출되는 필수 API로,

프로필 이미지 로딩 및 로그인 완료 처리의 기준점 역할을 한다.

장애 당시 로그 분석 결과,

- `/api/user/profile` 요청이
- Backend(Spring) 로직에 도달하기 전에
- Nginx upstream 연결 단계에서 차단되었으며
- 이로 인해 로그인/프로필 로딩 실패가 사용자 장애로 직결되었다.

이에 따라 해당 엔드포인트에는

일반 API보다 **더 엄격한 보호 정책**을 적용하였다.

### 보호 강화 방향

- IP별 동시 연결 수를 더 낮게 제한
- 요청 burst 허용 범위를 축소
- proxy timeout을 짧게 설정하여
    - 문제 상황에서 연결을 빠르게 정리
    - 정상 사용자 요청이 대기열에 묻히지 않도록 유도

이를 통해 비정상 트래픽 또는 일시적 연결 폭주 상황에서도

**로그인 필수 경로가 상대적으로 안정적으로 유지**되도록 개선하였다.

### **5.1.4 관측 강화(회의중)**

- CloudWatch 기준:
    - Nginx active connections
    - 4xx / 5xx 비율
    - upstream connection error 수
- 장애 발생 시점 기준 자동 알림 구성