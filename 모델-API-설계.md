# 🤖 CODOC AI API 명세서

백엔드(Spring)와 AI 서버(FastAPI) 간의 통신 및 데이터 흐름을 정의한 명세서


## 📑 목차
1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [상세 기능별 DTO 및 로직](#2-상세-기능별-dto-및-로직)
    - [2-1. 사용자 메시지 전송 API (Chat)](#2-1-사용자-메시지-전송-api)
    - [2-2. AI 메시지 스트리밍 API (SSE)](#2-2-AI-메시지-스트리밍-api)
    - [2-3. LangGraph 기반 챗봇 API (Chat)](#2-3-LangGraph-기반-챗봇-API-(Chat))
    - [2-4. 대화 세션 만료 알림 API](#2-4-대화-세션-만료-알림-API)
    - [2-5. 사용자 대화 중단 API](#2-5-사용자-대화-중단-API)
    - [2-6. AI 분석 리포트 API (Batch)](#2-6-AI-분석-리포트-API-배치-방식)
    - [2-7. AI 추천 문제 생성 API](#2-7-AI-추천-문제-생성-API)
    - [2-8. 이미지 업로드 및 검증 API (OCR)](#2-8-이미지-업로드-및-검증-API)
3. [에러 처리 (Error Handling)](#3-에러처리)
4. [응답 통일 (ApiResonse)](#4-응답통일)

---



## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트 | 기능 | 기능 설명 |
| :--- | :--- | :--- | :--- |
| **POST** | `/api/v3/chatbot` | 챗봇 | 사용자 메시지 전송 API |
| **GET** | `/api/v3/chatbot/{run-id}/stream` | 챗봇 | AI 메시지 스트리밍 API |
| **POST** | `/tutor/chat` | 챗봇 | LangGraph 기반 챗봇 API |
| **POST** | `/api/v2/chatbot/session` | 챗봇 | 대화 세션 만료 알림 API |
| **DELETE** | `/api/v2/chatbot/{run-id}` | 챗봇 | 사용자 대화 중단 API |
| **POST** | `/api/v2/reports` | AI 분석 리포트 | 리포트 생성 배치 API |
| **POST** | `/api/v2/recommend` | AI 추천 문제 | 추천 문제 생성 API |
| **POST** | `/api/v2/ocr` | 나만의 문제 만들기 | 이미지 업로드 및 검증 API |

> **참고** : 해당 명세는 HTTP 엔드포인트 기반입니다. <br>
v3부터는 대규모 AI 추론의 효율적인 처리를 위해 RabbitMQ 기반의 비동기 메시지 큐(Message Queue) 아키텍처로 전환되었습니다.

<br>

---




## 2. 상세 기능별 DTO 및 로직

### 2-1. 사용자 메시지 전송 API (Chat)
`POST /api/v3/chatbot`

- 사용자가 정답을 바로 얻는 것이 아니라 챗봇의 가이드를 통해 스스로 문제를 분석하도록 유도

#### **[기술 설명]**
- **Redis + VectorDB + LangGraph + MCP**
- Redis의 최근 대화목록 + VectorDB의 사용자별 과거 학습/실수 패턴을 기반으로 대화맥락과 사용자별 문제풀이 가이드 제공
- LangGraph 각 노드를 통해 체계적인 해당 문제에 대한 정답 가이드 제공

#### [데이터 흐름]
```
신규 유저 : 유저 메세지(run_id,user_id 전달) → Redis 저장(맥락 반영) → RAG(VectorDB + Redis) → LangGraph 워크플로우 작업 예약 → Response 반환
기존 유저 : 유저 메세지(run_id,user_id 전달) → Redis 저장(맥락 반영) → (RAG 검색결과가 null 일 경우) LangGraph 워크플로우 작업 예약 → Response 반환
```
1. **메시지 수신**: 유저 메시지 수신 시 **Redis**에 저장하여 대화 맥락(Context)을 유지
2. **RAG**: 기존 유저일 경우, LLM이 Redis의 최근 대화 맥락과 **VectorDB**의 문제 데이터를 결합하여 답변을 생성
3. **세션 관리**: 세션 만료 시 Spring이 신호를 주면, LLM이 Redis의 전체 대화 로그(10~20턴)를 요약 및 분석
4. **LangGraph(백그라운드)**: 신규 유저일 경우, 기존 유저와 다른 특정 노드로 보냄.
5. **Response 반환**: AI의 작업 상태(enum type)와 run_id 반환
  
<br>

#### 📥 [Spring → FastAPI] 요청 바디

| 필드명 | 설명 | 타입 |
| :--- | :--- | :--- |
| `user_id` | 사용자 고유 ID | Long |
| `problem_id` | 문제 고유 ID | Long |
| `session_id` | Redis 대화 문맥 유지용 키 | Long |
| `user_message` | 사용자 입력 메시지 | String |
| `current_node` | LangGraph 상의 현재 단계 (배경/목표/규칙/제약) | String |
| `answer_guides` | 정답 가이드 (문단별 데이터 리스트) | JSON |
| `paragraph_type` | 문단 타입 (BACKGROUND, GOAL, RULE, CONSTRAINT) | String |
| `original_text` | 해당 문단의 원문 지문 | String |


```json
{
  "user_id": 1,
  "problem_id": 1,
  "user_message": "N의 범위를 어떻게 확인해야 할지 모르겠어.",
  "session_id": "chat_session_a1b2c3",
  "current_node": "CONSTRAINT",
  "answer_guides": [
    {
      "paragraph_type": "BACKGROUND",
      "original_text": "준규가 가지고 있는 동전은 총 N종류이고, 각각의 동전을 매우 많이 가지고 있다."
    },
    {
      "paragraph_type": "GOAL",
      "original_text": "동전을 적절히 골라서 그 가치의 합을 K로 만들려고 한다."
    },
    {
      "paragraph_type": "RULE",
      "original_text": "이때 필요한 동전 개수의 최솟값을 구하는 프로그램을 작성하시오."
    },
    {
      "paragraph_type": "CONSTRAINT",
      "original_text": "첫째 줄에 N과 K가 주어진다. (1 ≤ N ≤ 10, 1 ≤ K ≤ 100,000,000)"
    }
  ]
}
```

<br>

#### 📤 [FastAPI → Spring] 응답 바디

| 필드명 | 설명 | 타입 | Required |
| :--- | :--- | :--- | :--- |
| `code` | 해당 요청 성공이면 200, 실패면 에러코드 | String | Required |
| `message` | 성공이면 OK, 실패면 “에러 코드” | String | Required |
| `run_id` | 각 답변-질문 쌍마다 고유한 아이디 | Long | Required |
| `status` | AI 작업 상태 변화 | Enum(String) | Optional |

<br>

| status 종류 | 설명 |
| :--- | :--- |
| `ACCEPTED` | 접수 완료, 작업 큐에 들어간 상태 |
| `PROCESSING` | 처리 중, 토큰 단위로 사용자 화면에 나타나고 있는 상태 |
| `COMPLETED` | 성공/완료, 완성된 답변을 볼 수 있는 상태 |
| `FAILED` | LLM API 서버가 터졌거나, 네트워크 오류 난 상태 |
| `CANCELED` | 유저가 ‘중단’ 버튼을 눌렀을 때, LangGraph 워크플로우 강제로 종료시킴 |


```json
{
   "code" : "SUCCESS",
   "message" : "OK"
   "data" : {
    "run_id" : 1025,
    "status" : "ACCEPTED"
  }
}
```

***

### 2-2. AI 메시지 스트리밍 API
`GET /api/v3/chatbot/{run-id}/stream`

- AI 응답 토큰 및 상태를 SSE 스트리밍을 통해 ai_message를 응답으로 반환한다.

#### **기술 설명**
- **SSE(Server-Sent Events) + LangChain Stream**
- 실시간 스트리밍 (SSE): text/event-stream 방식을 사용하여 AI 답변을 토큰 단위로 끊김 없이 전송.
- 단계별 이벤트 알림: status(진행 단계), token(글자 조각), final(최종 결과)로 구분하여 사용자에게 실시간 피드백 제공.
- 온디바이스 컨텍스트 결합: Redis의 **단기 기억(최근 대화)**과 VectorDB의 **장기 기억(실수 패턴)**을 즉시 조합하여 맞춤형 가이드 생성.

#### 데이터 흐름
```
SSE 연결 → AI 실시간 상태 및 스트리밍 → 최종 결과 반환
```
1. **SSE 연결**: 헤더에 Accept: text/event-stream와 함께 요청
2. **실시간 상태 및 스트리밍**: 백그라운드 작업의 현재 상태 알림(event:status)와 토큰 전송(event:token)
3. **최종 결과 반환**: ai_message, is_correct, current_node 포함한 JSON 객체 전송 + status 업데이트

#### 📥 [Spring → FastAPI] 요청 헤더
| 이름 | 타입 | 설명 | Required |
| :--- | :--- | :--- | :--- |
| `Accept` | String | text/event-stream(SSE 연결을 통해 서버로부터 실시간 스트리밍 데이터를 받기위한 표준설정) | Required |

#### 📥 [Spring → FastAPI] 응답 바디(상태알림)

| 필드명 | 타입 | 설명 |
| :--- | :--- | :--- |
| `event` | status | 현재 로직 진행 상태 |
| `data` | - | Json 구조 |
| `code` | String | 해당 요청의 성공 여부 판단, 성공이면 “SUCCESS” |
| `message` | String | 실패면 “에러코드”, 성공이면 “OK” |
| `result` | - | Json |
| `status` | AI 작업 상태 | String |
| `comment` | AI 작업 상태에 대한 상세 기술 | String |


```json
event: status
data: {
    "code": "SUCCESS",
    "message": "OK",
    "result": { 
	    "status": "PROCESSING",
	    "message" : "과거 기록 조회중..."
	   }
}
```
#### 📥 [Spring → FastAPI] 응답 바디(답변 토큰)

| 필드명 | 타입 | 설명 |
| :--- | :--- | :--- |
| `event` | token | AI가 생성 중인 실시간 단어 조각 |
| `data` | - | Json 구조 |
| `code` | String | 해당 요청의 성공 여부 판단, 성공이면 “SUCCESS” |
| `message` | String | 실패면 “에러코드”, 성공이면 “OK” |
| `result` | - | Json |
| `text` | String | ai 답변 중 토큰 단위(시간 간격으로 뱐복적으로 보내짐) |


```json
event: token
data: {
    "code": "SUCCESS",
    "message": "OK",
    "result": { 
	    "text" : "정확해요"
	   }
}

event: token
data: {
    "code": "SUCCESS",
    "message": "OK",
    "result": { 
	    "text" : "!"
	   }
}

event: token
data: {
    "code": "SUCCESS",
    "message": "OK",
    "result": { 
	    "text" : "이"
	   }
}
```

#### 📥 [Spring → FastAPI] 응답 바디(최종 결과)

| 필드명 | 타입 | 설명 |
| :--- | :--- | :--- |
| `event` | final | 현재 로직 진행 상태 | 최종 답변 및 답변 여부 포함 |
| `data` | - | Json 구조 |
| `code` | String | 해당 요청의 성공 여부 판단, 성공이면 “SUCCESS” |
| `message` | String | 실패면 “에러코드”, 성공이면 “OK” |
| `result` | - | Json |
| `status` | String | ai 작업 상태 |
| `ai_message` | String | ai 응답 |
| `current_node` | String | AI가 판단한 현재 노드(정답일 경우, 다음 노드 아니면 현재 노드 다시) |
| `is_correct` | String | 사용자가 해당 노드 단계에서 정답을 맞췄는지에 대한 여부 |
| `current_answer` | String | 정답일 경우 요약 카드의 해당 문단 빈칸에 기입할 정답 |

```json
event: fianl
data: {
    "code": "SUCCESS",
    "message": "OK",
    "result": { 
	    "status": "COMPLETED",
	    "ai_message": "정확해요! 이 문제의 핵심 제약사항인 'N은 10 이하'라는 점을 잘 캐치하셨네요. 이제 퀴즈 단계로 넘어가 볼까요?",
	    "current_node": "CONSTRAINT",
	    "is_correct": true,
	    "current_answer": "최대 10개"
	  }
}
```

***

### 2-3. LangGraph 기반 챗봇 API (Chat)
`POST - /tutor/chat`

#### **기술 설명**
- 

#### 데이터 흐름
```
 
```
  
#### 📥 [Spring → FastAPI] 요청
# 수정수정

필드명 | 설명 | 타입
-- | -- | --
`session_id` | 세션 아이디 | String
`user_id` | 사용자 아이디 | Long


```json
{
	"session_id": "chat_session_550e8400",
	"user_id": "1"
}
```

#### 📤 [FastAPI → Spring] 응답


필드명 | 설명 | 타입
-- | -- | --
`code` | 해당 요청 성공 여부 판단 | String
`message` | 실패면 “에러 코드”, 성공이면 OK | String
`session_id` | 세션 아이디 | String
`analyzed_msg_cnt` | 분석한 메시지 개수 | Integer
`vector_id` | 임베딩 벡터 아이디 | Long



```json
{
   "code" : null,
   "message" : "OK"
   "data" : {
	   "session_id": "chat_session_550e8400",
	   "analyzed_msg_cnt": 12,
	   "vector_id": "mem_xyz_998"
   }
}
```

***


### 2-4. 대화 세션 만료 알림 API
`POST - /api/v3/chatbot/session`

#### **기술 설명**
- 스프링이 세션 만료됨을 알리고 세션 아이디와 유저 아이디를 주면 FastAPI가 사용자 데이터를 임베딩화 할 수 있도록 함

#### 데이터 흐름
```
사용자 질문(FE) → 백엔드 전달 → AI 서버(FastAPI) 호출 → LangGraph/RAG 처리 → AI 서버 응답 → 백엔드(BE) → 사용자 응답(FE)   
```
  
#### 📥 [Spring → FastAPI] 요청


필드명 | 설명 | 타입
-- | -- | --
`session_id` | 세션 아이디 | String
`user_id` | 사용자 아이디 | Long


```json
{
	"session_id": "chat_session_550e8400",
	"user_id": "1"
}
```

#### 📤 [FastAPI → Spring] 응답


필드명 | 설명 | 타입
-- | -- | --
`code` | 해당 요청 성공 여부 판단 | String
`message` | 실패면 “에러 코드”, 성공이면 OK | String
`session_id` | 세션 아이디 | String
`analyzed_msg_cnt` | 분석한 메시지 개수 | Integer
`vector_id` | 임베딩 벡터 아이디 | Long



```json
{
   "code" : null,
   "message" : "OK"
   "data" : {
	   "session_id": "chat_session_550e8400",
	   "analyzed_msg_cnt": 12,
	   "vector_id": "mem_xyz_998"
   }
}
```

***


### 2-5. 사용자 대화 중단 API
`DELETE /api/v3/chatbot/{run-id}`

- 답변 생성 중, 유저가 정지 버튼을 눌러 답변생성을 중지한다.

#### **기술 설명**
- **전송 취소 요청 + 리소스 정리**
- 즉각적인 연결 해제: SSE 연결 차단
- 서버 루프 강제 종료: FastAPI 내부에서 runId를 식별 후 실행 중인 LangGraph 루프에 중단 신호를 보냄.
- 인프라 자원 최적화: LLM API 호출 취소, 사용 중인 서버 메모리 반환
- 상태 무결성 보장: 해당 작업의 상태를 CANCELED로 최종 기록

#### 데이터 흐름
```
SSE 연결 중단 → run_id로 대화 쌍 식별 → 루프중단 → 리소스 정리 → status 업데이트
```
1. **SSE 연결 중단**: 클라이언트의 요청 시 즉시 SSE 연결을 차단하여 사용자 화면의 답변 출력을 중지
2. **대화 쌍 식별 및 루프 중단**: FastAPI 내부에서 runId를 식별하고, 실행 중인 LangGraph 루프에 중단 신호를 보내 함수를 즉시 종료(Return/Raise)
3. **세션 관리**: 세션 만료 시 Spring이 신호를 주면, LLM이 Redis의 전체 대화 로그(10~20턴)를 요약 및 분석
4. **리소스 정리**: LLM API 호출을 즉시 취소하여 불필요한 토큰 비용을 절감하고, 사용 중인 서버 메모리(RAM)를 즉각 반환
5. **status 업데이트**: Redis 내 해당 작업의 상태를 CANCELED로 최종 기록하여 데이터의 일관성 유지

#### 📤 [FastAPI → Spring] 응답 바디

| 필드명 | 설명 | 타입 | Required |
| :--- | :--- | :--- | :--- |
| `code` | 해당 요청 성공이면 200, 실패면 에러코드 | String | Required |
| `message` | 성공이면 OK, 실패면 “에러 코드” | String | Required |
| `run_id` | 각 답변-질문 쌍마다 고유한 아이디 | Long | Required |
| `status` | AI 작업 상태 변화 | Enum(String) | Required |
| `comment` | 현재 취소된 상태 설명하는 텍스트 | String | Required |


```json
{
  "code": "SUCCESS",
  "message": "OK",
  "result": {
    "runId": "1025",
    "status": "CANCELED",
    "message": "사용자에 의해 답변 생성이 중단되었습니다."
  }
}
```
***


### 2-6. AI 분석 리포트 API - 배치 방식
`POST - /api/v3/reports`
#### **[기술 설명]**
- 분석 리포트를 미리 생성해두고 POST 방식으로 호출 시 저장된 분석 리포트를 응답으로 반환 
- 리포트는 주 1회 갱신

#### **[데이터 흐름]**
```
학습 로그 -> BE -> AI(사용자 분석) -> BE -> DB 저장 
```

  
#### 📥 [Spring → FastAPI] 요청

필드명 | 설명 | 타입
-- | -- | --
`user_id` | 사용자 아이디 (사용자 PK) | Long
`analysis_period` | 분석 날짜 (start_date, end_date) | String
`chatbot_msg_history` | id, user_id, problem_id, ai_message, user_message, node, send_at | Array
`total_chatbot_requests` | 챗봇 요청 횟수 (독립성) | Integer
`solve_duration_sec` | 요약 카드 클릭 ~ 완성까지의 총 시간 (속도) | Integer
`solved_problems_weekly` | 일주일동안의 퀘스트 성공 수 (성실성) | Integer
`paragraph_fail_stats` | 문단별 오답 횟수 | List[int]
`quiz_fail_stats` | 문단별 오답 횟수 | List[int]


```json
{
  "user_id": 1,
  "user_level": "pupil",
  "analysis_period": {
    "start_date": "2026-01-01",
    "end_date": "2026-01-06"
  },
  "raw_metrics": {
		 "chatbot_msg_history" : [
			 {
				 "id" : 1,
				 "user_id" : 1, 
				 "problem_id" : 1,
				 "ai_message" : "ABC",
				 "user_message" : "DEF",
				 "node" : "BACKGROUND",
				 "send_at" : "2025-09-01"
				},
				{
				 "id" : 2,
				 "user_id" : 1, 
				 "problem_id" : 1,
				 "ai_message" : "ABC",
				 "user_message" : "DEF",
				 "node" : "BACKGROUND",
				 "send_at" : "2025-09-01"
				}
			],
     "total_chatbot_requests": 5,
     "solve_duration_sec": 3600,
     "solved_problems_weekly": 14 
  },
  "paragraph_fail_stats": {
     "BACKGROUND": 1,
     "GOAL": 2,
     "RULE": 4,
     "CONSTRAINT": 9
   },
   "quiz_fail_stats": {
     "ALGORITHM": 1,
     "LOGIC_CHECK": 2,
     "DATA_STRUCTURE": 4,
     "TIME_COMPLEXITY": 9
   }
}
```

#### 📤 [FastAPI → Spring] 응답

필드명 | 설명 | 타입
-- | -- | --
`code` | 성공이면 “SUCCESS”, 실패면 에러 코드 | String
`message` | 성공이면 “OK”, 실패 시 이유 | String
`user_id` | 유저 아이디 (사용자 PK) | Long
`analysis_period` | 분석 날짜 (start_date, end_date) | Long
`report` | report_mode | List[int]
`summary` | growth_index, user_type, summary_comment | List[int]
`past_diagnosis` | weak_section, paragraph_fail_stats, analysis_text | List[int]
`present_growth` | accuracy, independence, efficiency, consistency, metrics_analysis_comment, is_imputed | List[int]
`future_roadmap` | strategy_tip, recommended_action | List[int]


```json
{
  "code": "SUCCESS",
  "message": "OK",
  "data": {
    "user_id": 1,
    "analysis_period": {
      "start_date": "2026-01-01",
      "end_date": "2026-01-06"
    },
    "report": {
      "report_mode": "WARM_UP",
      "summary": {
        "growth_index": 78.5,
        "user_type": "성실한 기록이",
        "summary_comment": "좋은 출발이에요. 정확도는 이미 강점으로 보이고, 이번 주는 풀이 속도를 조금만 다듬으면 성장 지수가 더 안정적으로 올라갈 수 있어요."
      },
      "past_diagnosis": {
        "weak_section": "CONSTRAINT",
        "paragraph_fail_stats": {
          "BACKGROUND": 1,
          "GOAL": 2,
          "RULE": 4,
          "CONSTRAINT": 9
        },
        "analysis_text": "지문 이해는 잘하고 있지만, CONSTRAINT를 확인하기 전에 풀이 방향을 먼저 정하는 패턴이 보여요. 입력 범위(N)와 제한 조건을 먼저 읽으면 시행착오를 크게 줄일 수 있습니다."
      },
      "present_growth": {
        "accuracy": 92,
        "independence": 60,
        "efficiency": 75,
        "consistency": 88,
        "metrics_analysis_comment": "현재 지표는 정확도와 꾸준함이 특히 좋습니다. 이제는 '제약 확인 → 풀이 선택' 순서를 고정해서 독립성과 속도를 함께 끌어올리면 됩니다.",
        "is_imputed": true
      },
      "future_roadmap": {
        "strategy_tip": "이번 주는 문제를 보자마자 CONSTRAINT 문단에 먼저 표시하고, 목표 시간복잡도를 한 줄로 적은 뒤 풀이를 시작해보세요.",
        "recommended_action": "오늘은 실버 난이도 2문제를 풀며 'N 범위 확인 → O(...) 결정' 루틴을 매 문제마다 1회씩 적용해보세요."
      }
    }
  }
}
```


***

### 2-7. AI 추천 문제 생성 API 
`POST - /api/v3/recommend`

#### **[기술 설명]**
- 사용자의 오답 유형과 학습 이력을 분석하여 맞춤형 문제 5개를 미리 선정하여 제공

#### **[데이터 흐름]**
```
백엔드(BE) → 사용자 학습 로그 (MySQL) → AI 서버 분석 요청 → AI 서버 처리분석 요청 → 유저 취약점 분석 및 문제 매칭(RAG) → AI 서버 응답 → 백엔드(BE) → 추천 결과 캐싱(Redis)  
```
  
#### 📥 [Spring → FastAPI] 요청


필드명 | 설명 | 타입
-- | -- | --
`user_id` | 사용자 아이디 | Long
`user_level` | 사용자 레벨 | String
`scenario` | DAILY, ON_DEMAND | String
`solved_problem_ids` | 푼 문제 아이디 | List[int]
`challenge_problem_ids` | 도전 중인 문제 아이디 | List[int]


```json
{
  "user_id": 1,
  "user_level": "PUPIL",  // NEWBIE, PUPIL, SPECIALIST
  "scenario": "DAILY", // DAILY, ON_DEMAND
  "filter_info": {
    "solved_problem_ids": [1001, 1002, 11047],
    "challenge_problem_ids" : [2001, 2012, 22047]
  }
}
```

#### 📤 [FastAPI → Spring] 응답


필드명 | 설명 | 타입
-- | -- | --
`code` | 해당 요청 성공 여부 판단 | Long
`message` | 실패면 “에러 코드”, 성공이면 OK | List[int]
`user_id` | 유저 아이디 | Long
`scenario` | DAILY, ON_DEMAND | String
`problem_id` | 문제 아이디 | Long
`tags` | 문제 관련 태그 | String
`reason_msg` | 추천 이유 | String


```json
{
  "code": 200, 
  "message": "OK",
  "data": {
    "user_id": 123,
    "scenario": "ON_DEMAND", 
    "recommendations": [
      {
        "problem_id": 1001,
        "reason_msg": "사용자님은 조건 분기가 많은 문제에서 정답률이 낮아지는 경향이 있어, 지문 해석 능력을 키울 수 있는 이 문제를 추천합니다."
      },
      {
        "problem_id": 1045,
        "reason_msg": "비슷한 수준의 유저들이 가장 많이 도전하고 있는 유형입니다."
      }
      // ... 총 5개
    ]
  }
}
```


***

### 2-8. 이미지 업로드 및 검증 API 
`POST - /api/v3/ocr`

#### **기술 설명**
- 사진을 찍거나 올리면 텍스트 정보를 추출

#### 데이터 흐름
```
문제 이미지 업로드(FE) → 백엔드(BE) → AI 서버로 전송 → OCR 및 LLM 분석 → 결과 응답 → BE → MySQL 저장
```
  
#### 📥 [Spring → FastAPI] 요청

필드명 | 설명 | 타입
-- | -- | --
`user_id` | 사용자 아이디 (사용자 PK) | Long
`image_url` | 이미지 주소 | String


```json
{
  "user_id" : 1,
  "image_url": "https://s3.bucket.../raw_image.jpg",
}
```

#### 📤 [FastAPI → Spring] 응답

필드명 | 설명 | 타입
-- | -- | --
`code` | 성공이면 “SUCCESS”, 실패면 에러 코드 | String
`message` | 성공이면 “OK”, 실패 시 이유 | String
`user_id` | 사용자 아이디 | Long
`ocr_text` | 인식된 텍스트 원문 | String


```json
{
   "code" : "SUCCESS",
   "message" : "OK"
   "result" : {
	   "user_id" : 1,
	   "ocr_text" : "문제\n두 정수 A와 B를 입력받은 다음, A+B를 출력하는 프로그램을 작성하시오.\n\n입력\n첫째 줄에 A와 B가 주어진다. (0 < A, B < 10)\n\n출력\n첫째 줄에 A+B를 출력한다."
   }
}
```


***


## 3. 에러처리 
### 3-1. 공통 에러 응답 구조 
`ChatAI`, `AnalysisAI` 모두 아래 공통 응답 포맷을 사용

```json
{
   "code" : "CUSTOM_ERRORCODE",
   "message" : "발생한 예외상황을 기술"
   "data" : null
}
```

### 3-2. 공통 예외 처리 규칙
#### 404 (FastAPI HTTP 예외) 
```json
{
  "code": "404",
  "message": "Not Found",
  "data": null
}
```

#### 422 (요청 데이터 검증 실패) 
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 데이터 형식이 올바르지 않습니다.",
  "data": [
    {
      "type": "...",
      "loc": ["body", "..."],
      "msg": "..."
    }
  ]
}
```

#### 400 (애플리케이션 레벨 검증 실패)
```json
{
  "code": "VALIDATION_ERROR",
  "message": "데이터 검증 실패",
  "data": [
    {
      "type": "...",
      "loc": ["..."],
      "msg": "..."
    }
}
```
#### 500 (서버 내부 오류) 
```json
{
  "code": "INTERNAL_SERVER_ERROR",
  "message": "실제 예외 메시지",
  "data": null
}
```

### 3-3. AnalysisAI 에러 코드
#### 400 (추천 조건 오류)
```json
{
  "code": "RECOMMEND_400",
  "message": "NEW 시나리오는 solved < 5 조건에서만 사용 가능",
  "data": null
}
```

### 424 (분석 리포트 근거 데이터 부족)
```json
{
  "code": "DEPENDENCY_NOT_READY",
  "message": "VectorDB/근거 데이터가 아직 준비되지 않았습니다.",
  "data": null
}
```

### 3-4. OCR 에러코드

code | 의미 | message
-- | -- | --
`OCR_400` | OCR 처리 실패 | "OCR 처리에 실패했습니다."
`OCR_422` | 코딩테스트 문제 이미지가 아님 | "코딩테스트 문제 이미지가 아닙니다."
`WORKBOOK_INVALID_CONTENT` | 문제 내용이 논리적으로 유효하지 않음 | "문제 내용이 논리적으로 유효하지 않거나 충분하지 않습니다."
`WORKBOOK_GENERATION_FAILED` | 요약카드/퀴즈 생성 실패 | "요약카드 및 퀴즈 생성에 실패했습니다."
`AI_TIMEOUT` | OCR 워커 처리 시간 초과 | "처리 시간이 초과되었습니다 (500s)"
`INTERNAL_ERROR` | OCR 워커 내부 처리 실패 | "실제 예외 메시지 문자열"


***

## 4. 응답통일
#### 1. ✅ 성공 응답
필드명 | 타입 | 설명
-- | -- | --
`code` | String | 성공 여부 판단, 성공이면 “SUCCESS”
`message` | String | 실패면 “에러코드”, 성공이면 “OK”
`data` | String | 요청 성공 시 응답 객체

#### 2. ❌ 실패
필드명 | 타입 | 설명
-- | -- | --
`code` | String | CUSTOM_ERRORCODE
`message` | String | 발생한 예외상황을 기술
`data` | String | null

