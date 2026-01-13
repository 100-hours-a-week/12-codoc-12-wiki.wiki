# 🤖 CODOC AI API 명세서

백엔드(Spring)와 AI 서버(FastAPI) 간의 통신 및 데이터 흐름을 정의한 명세서


## 📑 목차
1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [상세 기능별 DTO 및 로직](#2-상세-기능별-dto-및-로직)
    - [2-1. 사용자 메시지 전송 API (Chat)](#2-1-사용자-메시지-전송-api)
    - [2-2. AI 메시지 스트리밍 API (SSE)](#2-2-AI-메시지-스트리밍-api)
    - [2-3. 사용자 대화 중단 API](#2-3-사용자-대화-중단-api)
    - [2-4. 대화 세션 만료 알림 API](#2-2-대화-세션-만료-알림-api)
    - [2-5. AI 분석 리포트 API (Batch)](#2-3-ai-분석-리포트-api--배치-방식)
    - [2-6. AI 추천 문제 생성 API](#2-4-ai-추천-문제-생성-api)
    - [2-7. 이미지 업로드 및 검증 API (OCR)](#2-5-이미지-업로드-및-검증-api)
    - [2-8. 요약카드/퀴즈 생성 API](#2-6-요약카드퀴즈-생성-api)
3. [에러 처리 (Error Handling)](#3-에러처리)
4. [응답 통일 (ApiResonse)](#4-응답통일)

---

## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트 | 기능 | 기능 설명 |
| :--- | :--- | :--- | :--- |
| **POST** | `/api/v3/chatbot` | 챗봇 | 사용자 메시지 전송 API |
| **GET** | `/api/v3/chatbot/{run-id}/stream` | 챗봇 | AI 메시지 스트리밍 API |
| **POST** | `/api/v2/chatbot/session` | 챗봇 | 대화 세션 만료 알림 API |
| **DELETE** | `/api/v2/chatbot/{run-id}` | 챗봇 | 사용자 대화 중단 API |
| **POST** | `/api/v2/reports` | AI 분석 리포트 | 리포트 생성 배치 API |
| **POST** | `/api/v2/picks` | AI 추천 문제 | 추천 문제 생성 API |
| **POST** | `/api/v2/ocr` | 나만의 문제 만들기 | 이미지 업로드 및 검증 API |
| **POST** | `/api/v2/orc/problem-drafts` | 나만의 문제 만들기 | 요약카드/퀴즈 생성 API |

---

## 2. 상세 기능별 DTO 및 로직

### 2-1. 사용자 메시지 전송 API
`POST /api/v3/chatbot`

- 사용자가 정답을 바로 얻는 것이 아니라 챗봇의 가이드를 통해 스스로 문제를 분석하도록 유도

#### **기술 설명**
- **Redis + VectorDB + LangGraph + LangChain**
- Redis의 최근 대화목록 + VectorDB의 사용자별 과거 학습/실수 패턴을 기반으로 대화맥락과 사용자별 문제풀이 가이드 제공
- LangGraph 각 노드를 통해 체계적인 해당 문제에 대한 정답 가이드 제공

#### 데이터 흐름
```
신규 유저 : 유저 메세지(run_id,user_id 전달) → Redis 저장(맥락 반영) → RAG(VectorDB + Redis) → LangGraph 워크플로우 작업 예약 → Response 반환
기존 유저 : 유저 메세지(run_id,user_id 전달) → Redis 저장(맥락 반영) → (RAG 검색결과가 null 일 경우) LangGraph 워크플로우 작업 예약 → Response 반환
```
1. **메시지 수신**: 유저 메시지 수신 시 **Redis**에 저장하여 대화 맥락(Context)을 유지
2. **RAG**: 기존 유저일 경우, LLM이 Redis의 최근 대화 맥락과 **VectorDB**의 문제 데이터를 결합하여 답변을 생성
3. **세션 관리**: 세션 만료 시 Spring이 신호를 주면, LLM이 Redis의 전체 대화 로그(10~20턴)를 요약 및 분석
4. **LangGraph(백그라운드)**: 신규 유저일 경우, 기존 유저와 다른 특정 노드로 보냄.
5. **Response 반환**: AI의 작업 상태(enum type)와 run_id 반환
  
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

### 2-3. 사용자 대화 중단 API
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


### 2-5. AI 분석 리포트 API : 배치 방식
`POST - /api/v3/reports`

#### **기술 설명**
- 시스템이 한가한 시간에 미리 구워둔 후 POST 방식으로 호출해서 리포트 응답을 받아옴 / 일주일에 한 번 리포트 업데이트

#### 데이터 흐름
```
학습 로그 -> BE -> AI(사용자 분석) -> BE -> DB 저장 
```
  
#### 📥 [Spring → FastAPI] 요청

필드명 | 설명 | 타입
-- | -- | --
`user_id` | 사용자 아이디 (사용자 PK) | Long
`analysis_period` | 분석 날짜 (start_date, end_date) | String
`chatbot_msg_history` | id, user_id, problem_id, ai_message, user_message, node, `send_at` | Array
`total_chatbot_requests` | 챗봇 요청 횟수 (독립성) | Integer
`total_summary_complete_sec` | 요약 카드 클릭 ~ 완성까지의 총 시간 (속도) | Integer
`quest_clears_weekly` | 일주일동안의 퀘스트 성공 수 (성실성) | Integer
`paragraph_fail_stats` | 문단별 오답 횟수 | List[int]


```json
{
  "user_id": 1,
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
     "total_summary_complete_sec": 3600,
     "quest_clears_weekly": 14
  },
  "paragraph_fail_stats": {
     "BACKGROUND": 1,
     "GOAL": 2,
     "RULE": 4,
     "CONSTRAINT": 9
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
`growth_index` | 종합 지수 (0-100) | Double
`user_type` | 유저 유형 (ex. 예리한 매의 눈,,) | String
`summary_comment` | 문해력에 대한 한 줄 총평 | String
`weak_section` | 약한 부분 | Enum
`paragraph_fail_stats` | 문단별 오답 횟수 | List[int]
`analysis_text` | 문단별 취약점 판단 멘트 | String
`present_grwoth` | 현재 각 분야의 성장 지표 (정확도/독립성/속도/지속성) | List[int]
`metric_analysis_comment` | 성장 지수 한 줄 총평 | String
`strategy_tip` | 독해 전략 추천 멘트 | String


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
          "summary": {
            "growth_index": 78.5,
            "user_type": "예리한 매의 눈",
            "summary_comment": "정확도는 높지만 속도가 아쉬워요!"
          },
          "past_diagnosis": {
            "weak_section": "CONSTRAINT",
            "paragraph_fail_stats": {
					     "BACKGROUND": 1,
					     "GOAL": 2,
					     "RULE": 4,
					     "CONSTRAINT": 9
					   },
            "analysis_text": "당신은 지문에서 '배경'은 잘 이해하지만, 입력값의 범위(N)를 확인하기 전에 로직을 세우는 경향이 있습니다."
          },
          "present_growth": {
            "accuracy": 92,
            "independence": 60,
            "efficiency": 75,
            "consistency": 88,
            "metrics_analysis_comment": "정확도는 이미 마스터 수준입니다! 이제는 제약사항을 빠르고 독립적으로 처리하는 훈련이 필요해요."
          },
          "future_roadmap": {
            "strategy_tip": "내일은 '제약 사항' 문단에 먼저 별표를 치고 시작해보세요. 입력값의 범위를..."          
	       }
		   }
		 }
	}
```


***

### 2-6. AI 추천 문제 생성 API 
`POST - /api/v3/recommendations`

#### **기술 설명**
- 사용자의 오답 유형과 학습 이력을 분석하여 맞춤형 문제 5개를 미리 선정하여 제공

#### 데이터 흐름
```
백엔드(BE) → 사용자 학습 로그 (MySQL) → AI 서버 분석 요청 → AI 서버 처리분석 요청 → 유저 취약점 분석 및 문제 매칭 → AI 서버 응답 → 백엔드(BE) → 추천 결과 캐싱(Redis)  
```
  
#### 📥 [Spring → FastAPI] 요청


필드명 | 설명 | 타입
-- | -- | --
`user_id` | 사용자 아이디 | Long
`solved_problem_ids` | 푼 문제 아이디 | List[int]
`challenge_problem_ids` | 도전 중인 문제 아이디 | List[int]


```json
{
  "user_id": 1,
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
`version` | 버전 | String
`problem_id` | 문제 아이디 | Long
`tags` | 문제 관련 태그 | String
`reason_msg` | 추천 이유 | String


```json
{
   "code" : null,
   "message" : "OK"
   "data" : {
		  "user_id": 123,
		  "version": "v2",
		  "recommendations": [
		    {
		      "problem_id": 1001,
		      "tags": ["Dynamic Programming", "Silver"],
		      "reason_msg" : "ABC"
		    {
		      "problem_id": 1045,
		      "tags": ["BFS", "Gold"],
		      "reason_msg" : "ABC"
		    },
		    {
		      "problem_id": 2301,
		      "tags": ["Graph", "Silver"],
		      "reason_msg" : "ABC"
		    }
    // ... 총 5개
		  ]
		} 
}
```


***

### 2-7. 이미지 업로드 및 검증 API 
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

### 2-8. 요약카드/퀴즈 생성 API 
`POST - /api/v3/ocr`

#### **기술 설명**
- 인식된 텍스틑 바탕으로 요약 카드와 퀴즈 생성
- 이미지 검증 및 요약 카드, 퀴즈 생성 로직은 FastAPI 내부에서 수행

#### 데이터 흐름
```
문제 이미지 업로드(FE) → 백엔드(BE) → AI 서버(FastAPI) 전송 → OCR 및 LLM 분석 → 결과 응답(JSON) → 백엔드(BE) → MySQL 저장
```
  
#### 📥 [Spring → FastAPI] 요청

필드명 | 설명 | 타입
-- | -- | --
`user_id` | 사용자 아이디 (사용자 PK) | Long
`ocr_text` | 인식된 텍스트 원문 | String


```json
{
	"user_id" : 1,
	"ocrText" : "문제\n두 정수 A와 B를 입력받은 다음, A+B를 출력하는 프로그램을 작성하시오.\n\n입력\n첫째 줄에 A와 B가 주어진다. (0 < A, B < 10)\n\n출력\n첫째 줄에 A+B를 출력한다."
}
```

#### 📤 [FastAPI → Spring] 응답

필드명 | 설명 | 타입
-- | -- | --
`code` | 성공이면 “SUCCESS”, 실패면 에러 코드 | String
`message` | 성공이면 “OK”, 실패 시 이유 | String
`problem_detail[]` | 생성된 문제 상세 정보 | Array[]
`title` | 문제 제목 | String
`tags` | 문제 태그 | List[str]
`description` | 문제 설명 | String
`constraints` | 제약사항 | List[str]
`examples` | 예제 리스트 (입력, 출력 예시) | List
`summary_card[]` | 생성된 요약카드 (문단별로 아래 question, options, answer 생성) | List
`question` | 문단 별 질문 | String
`options` | 선택지 | List[str]
`answer` | 정답 | String
`quiz_list[]` | 생성된 퀴즈 리스트 | List
`quiz_id` | 퀴즈 아이디 | Long
`question` | 퀴즈 질문 | String
`options` | 선택지 | List[str]
`answer` | 정답 번호 | Integer
`explanation` | 정답 해설 텍스트 | String

```json
{
  "code": "SUCCESS",
  "message": "OK",
  "data": {
    "problem_detail": {
      "title": "유효한 괄호",
      "tags": ["스택", "문자열"], 
      "description": "문자열 s가 주어졌을 때, 괄호의 짝이 올바르게 맞는지...",
      "constraints": [
        "1 <= s.length <= 10^4",
        "s는 괄호 문자로만 이루어짐"
      ],
      "examples": [ 
        { "input": "s = '()'", "output": "true" },
        { "input": "s = '()[]{}'", "output": "true" },
        { "input": "s = '(]'", "output": "false" },
        { "input": "s = '([)]'", "output": "false" }
      ]
    },
    "summary_card": [
      "background": {
        "question": "이 문제는 [ ] 에서",
        "options": ["트리", "2차원배열", "문자열", "그래프"],
        "answer": "문자열"
      },
      "goal": {
        "question": "[ ] 을(를) 사용해",
        "options": ["순회", "스택", "해싱", "이분탐색"],
        "answer": "스택"
      },
      "rule": {
        "question": "[ ] 을(를) 만족하는",
        "options": ["짝이 올바르게 맞는", "길이가 가장 긴", "중복이 없는"],
        "answer": "짝이 올바르게 맞는"
      },
      "constraint": {
        "question": "[ ] 를 구하는 문제입니다.",
        "options": ["유효성 여부", "최댓값", "개수"],
        "answer": "유효성 여부"
      }
    ],
    "quiz_list": [
      {
        "id": 1, 
        "question": "이 문제를 해결하기 위해 가장 먼저 파악해야 할 것은?",
        "options": [
          "배열의 최댓값 찾기",
          "입력과 출력의 관계 이해하기",
          "스택의 LIFO 구조 활용",
          "정렬 수행하기"
        ],
        "answer": 2, 
        "explanation": "괄호의 짝을 맞추기 위해서는 가장 최근에 열린 괄호를 닫아야 하므로 스택이 적합합니다."
      },
      {
        "id": 2, 
        "question": "이 문제를 해결하기 위해 가장 먼저 파악해야 할 것은?",
        "options": [
          "배열의 최댓값 찾기",
          "입력과 출력의 관계 이해하기",
          "스택의 LIFO 구조 활용",
          "정렬 수행하기"
        ],
        "answer": 2,
        "explanation": "괄호의 짝을 맞추기 위해서는 가장 최근에 열린 괄호를 닫아야 하므로 스택이 적합합니다."
      },
      // ... 추가 퀴즈들
    ]
  }
}
```

***


## 3. 에러처리 
#### 에러코드 기본 구조
```
{
   "code" : "CUSTOM_ERRORCODE",
   "message" : "발생한 예외상황을 기술"
   "data" : null
}
```

#### 401 (분석 리포트 생성 오류)
```
{
  "code": "INTERNAL_ERROR",
  "message": "리포트 생성 중 오류가 발생했습니다.",
  "data": null
}
```

#### 424 (분석 리포트 근거 데이터 부족) 
```
{
  "code": "DEPENDENCY_NOT_READY",
  "message": "VectorDB/근거 데이터가 아직 준비되지 않았습니다.",
  "data": null
}
```

#### 500 (리포트 생성 중 오류)
```
{
  "code": "INTERNAL_ERROR",
  "message": "리포트 생성 중 오류가 발생했습니다.",
  "data": null
}
```

#### OCR 에러코드

code | 의미 | message
-- | -- | --
`INVALID_FILE` | 파일 손상/지원하지 않는 포맷 | "올바른 이미지 파일이 아닙니다."
`BLURRY_IMAGE` | 핀트가 나감 (Laplacian 값 낮음) | "사진이 흔들렸어요. 다시 촬영해주세요."
`TOO_DARK` | 조명 부족 | "너무 어둡습니다. 밝은 곳에서 찍어주세요."
`NO_TEXT` | OCR 결과 텍스트 없음 | "코드가 인식되지 않았습니다."
`LLM_FAIL` | LLM 생성 실패 | "분석 중 오류가 발생했습니다. 잠시 후 시도해주세요."

***

## 4. 응답통일
#### 1. ✅ 성공
필드명 | 타입 | 설명
-- | -- | --
`code` | String | 해당 요청의 성공 여부 판단, 성공이면 “SUCCESS”
`message` | String | 실패면 “에러코드”, 성공이면 “OK”
`data` | String | API 요청에 대해 성공하면 객체 받아옴

#### 2. ❌ 실패
필드명 | 타입 | 설명
-- | -- | --
`code` | String | CUSTOM_ERRORCODE
`message` | String | 발생한 예외상황을 기술
`data` | String | null

