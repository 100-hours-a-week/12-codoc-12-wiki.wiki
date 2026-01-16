# MCP 기반 AI 튜터 시스템 설계 문서

## 1. MCP 기반 통합 다이어그램
```mermaid
graph LR
    subgraph "Client Tier"
        User((사용자))
    end

    subgraph "Backend Tier (Spring Boot)"
        API[API Gateway/Controller]
    end

    subgraph "AI Tool Tier (FastAPI MCP Server)"
        Hub{MCP Tool Hub}
        T1[Summary Tutor Tool]
        T2[Algo-Knowledge Tool]
        T3[DS-Knowledge Tool]
    end

    subgraph "Data Tier"
        Redis[(Redis: 실시간 대화 맥락)]
        VDB[(VectorDB: 과거 패턴 & 지식)]
    end

    User --> API
    API --> Hub
    
    Hub --> T1
    Hub --> T2
    Hub --> T3

    %% 핵심 수정 부분: Tutor는 양쪽 모두 참조
    T1 --- Redis
    T1 --- VDB
    
    T2 --- VDB
    T3 --- VDB
```

### 계층 구조

- **Client Tier**: Mobile/Web 사용자 인터페이스  
- **Backend Tier**: Spring Boot 기반 API Gateway  
- **AI Tool Tier**: FastAPI 기반 MCP Server  
- **Data Tier**
  - Redis: 실시간 대화 맥락 관리  
  - VectorDB: 과거 패턴 및 전문 지식 저장 


---

### 1) 지식 베이스(알고리즘, 자료구조) 기반 Tool

```mermaid
sequenceDiagram
    participant C as Client (Mobile/Web)
    participant S as Spring Boot (MCP Client)
    participant F as FastAPI (MCP Server)
    participant R as Redis (Short-term)
    participant V as VectorDB (Long-term)
    participant L as LLM (OpenAI/Upstage)

    Note over C, S: 1. 사용자 요청
    C->>S: 문제 풀이 가이드 요청 (HTTP POST)
    
    Note over S, F: 2. MCP 표준 도구 호출 (JSON-RPC)
    S->>F: tools/call (name: "Algo-Pedia", args: {query: "..."})
    
    Note over F, L: 3. MCP 서버 내부 로직 실행
    F->>V: 알고리즘 지식 검색 (Similarity Search)
    V-->>F: 관련 개념 데이터 반환
    F->>R: 현재 세션 대화 맥락 조회
    R-->>F: 최근 대화 History 반환
    
    Note over F, L: 4. 최종 가이드 생성
    F->>L: 지식 + 맥락 결합하여 가이드 생성 요청
    L-->>F: 생성된 AI 가이드 답변
    
    Note over F, S: 5. MCP 결과 반환
    F-->>S: Tool Execution Result (JSON-RPC Response)
    S-->>C: 최종 가이드 메시지 전달

    Note over S, F: 6. 세션 만료 시 자동 아카이빙 (Background)
    S->>F: tools/call (name: "Summary-Card")
    F->>L: 대화 요약 생성
    F->>V:
``` 
---

### 설계 원칙

1. 표준 프로토콜 지향  

Spring AI 라이브러리 없이 JSON-RPC 2.0 형식을 사용하여 Spring과 FastAPI 간의 MCP(Model Context Protocol) 표준 통신을 구현

2. 도구(Tool) 중심 설계  

각 지식 베이스(알고리즘, 자료구조)와 요약카드 로직을 독립적인 MCP Tool로 정의하여, 향후 새로운 교육 도구가 추가되어도 기존 코드 수정 없이 확장이 가능하도록 설계

3. 데이터 계층 분리  

실시간 대화 흐름 관리는 Redis에서, 전문 지식 및 유저 학습 및 실수 패턴 저장은 VectorDB에서 처리하여 시스템의 효율성을 극대화

4. 비용 및 성능 최적화  

지능이 필요한 가이드 생성은 상용 LLM API 혹은 성능이 뛰어난 로컬 모델을 사용하고, 데이터 검색을 위한 임베딩은 내부 로컬 모델을 사용하여 운영 비용을 절감


---

### 2) 요약카드 로직 Tool

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (UI)
    participant S as Spring Boot (MCP Client)
    participant F as FastAPI (MCP Server)
    participant R as Redis (Current Context)
    participant V as VectorDB (User Memory/Patterns)
    participant L as LLM (Teacher Brain)

    Note over C, L: 사용자가 요약 카드의 특정 빈칸에 대해 답변을 보낸 상황
    C->>S: 사용자 답변 전송 (POST)
    S->>F: tools/call (Summary-Tutor, {user_answer, card_id})
    
    activate F
    F->>R: 이전 대화 맥락 및 가이드 상태 조회
    F->>V: 해당 유저의 과거 유사 실수 패턴 조회
    
    Note over F, L: 답변 검토 및 다음 가이드 생성
    F->>L: [답변 + 맥락 + 과거 패턴]을 분석하여 칭찬/힌트/교정 가이드 생성 요청
    L-->>F: "잘했어요! 하지만 OO 부분은 XX와 연관지어 생각해보면 어떨까요?" (가이드 반환)
    
    F->>R: 업데이트된 가이드 상태 저장 (진행률 등)
    F-->>S: MCP 실행 결과 (AI 가이드 메시지) 반환
    deactivate F
    
    S-->>C: AI 과외 선생님의 힌트 메시지 출력
```
---

### Summary-Tutor Tool 핵심 요소

1. Summary-Tutor Tool (과외 선생님 툴)

사용자가 요약 카드의 정답을 채워가는 과정을 모니터링하고, 실시간으로 피드백을 주는 핵심 엔진

2. 개인화된 힌트 제공  

VectorDB에서 해당 유저가 예전에 비슷하게 틀렸던 패턴을 가져와서,  
"예전에도 이 부분을 헷갈려 하셨는데, 이번에는 ~를 떠올려보세요" 같은 정교한 가이드 제공

3. 상태 유지 (Stateful)

Redis를 통해 현재 요약 카드의 어느 단계까지 왔는지, 이전에 어떤 힌트를 줬는지 기억해서 중복된 힌트를 주지 않도록 관리

4. 성취감 중심  

LLM은 정답을 바로 알려주지 않고, 질문을 던지거나 부분적인 힌트를 줌으로써 유저가 스스로 요약 카드를 완성하게 유도(Scaffolding 전략)


---

## 2. 상용 API 선택 이유 및 비용/성능 분석

### 1) 상용 API 선택 및 선정 이유

- 선택 API: Upstage Solar (Llama-3-70B 기반 최적화)

#### 선택 이유

- 비용 효율성  
  GPT-4o 대비 약 3~4배 저렴한 입력 비용($1.5/1M tokens)으로 운영 가능합니다.

- 한국어 특화  
  알고리즘과 자료구조라는 전문 용어를 한국어 맥락에서 가장 정확하게 파악하여 '과외 선생님' 역할을 수행하기에 적합합니다.

- 추론 능력  
  요약 카드의 빈칸을 유도하는 복잡한 지시사항(Prompt)을 이해하고 실행하는 데 있어 오픈소스 소형 모델(7B 미만)보다 압도적인 성능을 보여줍니다.


---

### 2) 모델 분석

| 구분 | Upstage Solar (상용) | BGE-M3 (로컬/자체) |
|-----|--------------------|------------------|
| 역할 | Summary Card Tutor (추론/가이드) | Algo/DS-Knowledge (임베딩/검색) |
| 비용 | 유료 (Input $1.5 / Output $15.0 per 1M) | 0원 (무료) |
| 성능 | 고난도 추론 및 한국어 요약에 최적화 | 한국어 의미 검색 및 유사도 계산 최상위권 |
| 제약 조건 | API 호출당 비용 발생, Rate Limit | FastAPI 서버의 메모리(RAM) 약 2~4GB 점유 |


---

### 3) 도구별 호출 목적 및 전략

- Summary Card Tutor Tool  
  - 목적: Redis의 대화 맥락을 읽어와서 사용자가 스스로 답을 찾도록 유도하는 고난도 텍스트 생성  
  - 전략: 가장 똑똑해야 하는 부분에만 Upstage Solar API를 사용합니다.

- Algo / DS-Knowledge Tool  
  - 목적: 수천 개의 알고리즘/자료구조 데이터 중 정답 후보를 빠르게 검색  
  - 전략: 상용 API를 전혀 쓰지 않고, 로컬 BGE-M3 모델을 FastAPI 내부 메모리에 올려 직접 처리함으로써 검색 비용을 0으로 만듭니다.


---

### 4) 예상 비용 절감 전략

현실적인 초기 서비스 단계인 월 100명 사용자를 기준으로 산출한 결과.

- 가정  
  1인당 월평균 20회 세션, 세션당 평균 600토큰(In/Out 합계)

- 총 사용량  
  100명 × 20회 × 600토큰 = 1.2M Tokens

| 모델 조합 전략 | 예상 비용 (월) | 비고 |
|----------------|---------------|------|
| GPT-4o 단독 사용 | 약 $12.00 (약 1.6만원) | 모든 기능 유료 API |
| Upstage + 로컬 하이브리드 | 약 $9.90 (약 1.3만원) | 임베딩은 로컬 처리 |
| 절감 효과 | 약 18~20% 절감 | 검색 호출 많을수록 격차 확대 |

분석: 사용자 수가 적은 초기 단계에서도 로컬 임베딩 모델(BGE-M3) 사용을 통해 검색 비용을 완전히 제거할 수 있습니다.


---

## 3. MCP 미도입 시 설계 및 확장 계획

### 1) MCP 미도입 시 인터페이스 설계 (REST/gRPC)

- 인터페이스  
  - POST `/api/v1/tutor/summary ` 
  - POST `/api/v1/search/algorithm ` 

- 관리 모듈  
  모든 외부 호출을 관리하는 'Integration Service'를 Spring 내부에 별도로 설계하여  
  예외 처리, 재시도(Retry), 속도 제한(Rate Limit)을 중앙에서 제어


---

### 2) 확장성 보장 및 장기 계획

- 모듈 분리  
  서비스 로직을 Interface 기반으로 추상화하여 설계  

- 예외 처리 로직  
  `Circuit Breaker` 패턴을 적용하여 특정 API 장애 시에도 서비스 전체가 마비되지 않도록 대비


---

## 4. 선택한 통합 방법이 서비스에 미치는 영향 분석

### 1) 확장성

- MCP 기반의 도구 분리 설계를 통해 새로운 기능 추가 시 메인 시스템의 코드를 수정할 필요가 없음.

- 구체적 사례  
  향후 '코드 에러 분석'이나 '실습 환경' 기능이 추가될 때  
  FastAPI 서버에 새로운 툴 모듈만 등록하면 Spring 서버는 동일한 인터페이스를 통해 즉시 새 기능을 사용할 수 있음.


---

### 2) 유지보수성

- 백엔드(Spring)와 AI 로직(FastAPI)의 역할을 명확히 분리하여 협업 효율을 높임

- 구체적 사례  
  백엔드 팀은 HTTP 방식의 REST 통신과 비즈니스 로직에 집중하고,  
  AI 팀은 복잡한 프롬프트 엔지니어링 및 벡터 DB 최적화에 집중할 수 있음


---

### 3) 비용 효율성

- 모든 기능을 상용 API에 의존하지 않는 하이브리드 전략

- 구체적 사례  
  단순 지식 검색(Algo/DS Tool)은 로컬 임베딩 모델(BGE-M3)로 처리하여 비용을 0원으로 유지하고,  
  고도의 추론이 필요한 요약 가이드에만 상용 API를 선택적으로 활용하여 월간 고정 지출을 최소화