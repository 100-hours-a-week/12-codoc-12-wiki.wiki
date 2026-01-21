# 멀티 스텝 AI 파이프라인 구현 검토 

## 1. 개요 및 파이프라인 선정 이유 
코독 서비스는 단순한 정보 전달이 아닌 교육적 가이드를 목표로 하기에 단일 모델 호출로는 해결할 수 없는 복잡한 논리 구조를 가짐

구분 | 일반적인 단일 스텝 챗봇 | 코독이 (LangGraph 기반)
-- | -- | --
작동 방식 | 질문하면 바로 답변 생성 | 질문 분석 → 정답지 대조 → 가이드 수준 결정 → 답변
흐름 제어 | 일방향 (질문-답변) | 순환형 (키워드 미달 시 다시 해당 단계로 유도)
상태 관리 | 이전 대화 기억이 가끔 흐릿함 | '현재 BACKGROUND 단계임'을 명확히 인지하고 고정
정확도 | 할루시네이션(환각) 가능성 높음 | 검증 노드를 따로 두어 정답 여부를 엄격히 체크


이에 따라 다음과 같은 이유로 멀티스텝 파이프라인을 채택함 

- **AI 챗봇 가이드 (LangGraph)** : 사용자의 사고 과정을 4단계(배경-목표-규칙-제약)로 고정하고 각 단계의 성공 여부에 따라 대화 흐름을 유연하게 제어하기 위함
- **OCR 기반 콘텐츠 생성** : 이미지 내 텍스트를 추출하고 비정형 데이터를 서비스 규격에 맞는 정형 데이터[배경-목표-규칙-제약]로 정제하는 연쇄적인 추론 과정 필요
- **개인화 추천 및 리포트** : MySQL의 정량적 로그와 VectorDB의 질적 패턴을 결합하여 분석해야하므로 “데이터 수집-분석-인사이트 생성”의 다단계 파이프라인이 필수적
- **모듈화 및 확장성** : 각 단계를 독립적인 노드로 구성함으로써 향후 특정 모델을 교체하거나 가이드 로직을 수정할 때 전체 시스템에 영향을 주지 않고 유연하게 대응하기 위함

&nbsp;

## 2. 주요 멀티스템 파이프라인 설계 
### [파이프라인 1] 지능형 튜터링 챗봇 (LangGraph 기반) 
사용자의 답변을 실시간으로 분석하여 정답을 직접 주지 않고 단계별로 사고를 유도하는 핵심 로직
```mermaid
graph LR
    %% 시작점
    Start((사용자 입력)) --> State[State: 대화 이력 +<br/>현재 단계 + 카드 정보]
    
    %% 1단계: 의도 분석 및 라우팅
    State --> Router{1. Intent Router}
    
    %% 2단계: 분기 처리 (카드 진행 vs 일반 질문)
    Router -- "카드 단계 진행" --> Validator[2. Semantic Validator]
    Router -- "일반/돌발 질문" --> Assistant[3. General Assistant]
    
    %% 3단계: 검증 및 가이드 생성
    Validator -- "키워드 충족" --> Manager[4. Stage Manager]
    Validator -- "키워드 부족" --> Socratic[5. Socratic Guider]
    
    %% 4단계: 응답 생성 및 상태 업데이트
    Manager --> Generator[6. AI Response 생성]
    Socratic --> Generator
    Assistant --> Generator
    
    %% 5단계: 다음 액션 결정
    Generator --> Next{모든 카드<br/>완료?}
    Next -- "No" --> UserNext((다음 입력 대기))
    Next -- "Yes" --> Finish([최종 요약 카드 출력])
```
1. **1단계 (Intent Router Node)** : 사용자의 입력을 분석하여 두 갈래로 나눔
    - **A: 카드 진행** (현재 단계에 맞는 답변인가?)
    - **B: 일반 질문** (”그리디가 뭐예요?” 같은 개념 질문인가?)
2. **2단계 (Semantic Validator Node):**
    - 카드 진행일 경우, DB의 필수 키워드와 의미적 유사도(Semantic Similarity)를 대조
3. **3단계 (Socratic/General Helper Node):**
    - **상황 A (키워드 부족):** 부족한 부분을 짚어주는 소크라테스식 유도 질문 생성
    - **상황 B (일반 질문):** 개념에 대해 친절히 설명한 후, 다시 "자, 이제 원래 단계로 돌아가 볼까요?"라고 유도
4. **4단계 (State/Stage Manager Node):**
    - 조건 충족 시 current_node를 업데이트하고, 요약 카드의 해당 섹션을 '완료' 상태로 저장

&nbsp;

### [파이프라인 2] OCR 기반 문제 구조화 및 퀴즈 생성 - 나만의 문제 전용
이미지로부터 텍스트를 추출하고 이를 분석하여 학습용 콘텐츠(요약 카드, 퀴즈)를 만드는 흐름 
```mermaid
graph LR
    Img[이미지 업로드] --> OCR[1. OCR Engine]
    OCR --> Refine[2. Text Refiner]
    Refine --> Structure[3. Summary Card Generator<br/>BG-Goal-Rule-Constraint]
    Structure --> Quiz[4. Quiz Generator<br/>알고리즘/자료구조/복잡도]
    Quiz --> Output([최종 결과 제공])
```
- **1단계 (OCR Engine)** : 이미지에서 원문 텍스트 추출
- **2단계 (Text Refiner)** : OCR 과정에서 발생하는 오타나 특수문자 노이즈를 LLM이 문맥을 기반으로 교정하여 데이터 품질을 높임
- **3단계 (Summary Card Generator)** : 추출된 텍스트를 분석하여 코독의 핵심 포맷인 [배경-목표-규칙-제약] 4개의 카테고리에 맞춰 요약 카드 생성
- **4단계 (Quiz Generator)** : 해당 문제를 해결하기 위해 반드시 필요한 핵심 알고리즘, 자료구조, 시간/공간 복잡도를 추론하는 퀴즈 자동 생성

&nbsp;

### [파이프라인 3] 개인화 문제 추천 
단순한 랜덤 추천이 아니라 유저의 취약점을 분석하고 최적의 문제를 골라내는 과정 
```mermaid
graph LR
    A[추천 요청] --> B[1. Persona Analyzer<br/>유저 취약점 분석]
    B --> C[2. Candidate Retrieval<br/>Vector DB 유사 문제 검색]
    C --> D[3. Re-ranking<br/>난이도 및 우선순위 조정]
    D --> E[4. Rationale Generator<br/>추천 사유 생성]
    E --> F[추천 리스트 반환]
```

- **1단계 (Analyzer)** : 유저의 최근 오답 패턴과 user_memories를 분석하여 ‘취약 알고리즘’과 ‘난이도’를 결정
- **2단계 (Retrieval)** : VectorDB에서 유저의 취약점 벡터와 가장 유사한 특징을 가진 문제 후보군을 검색
- **3단계 (Ranking)** : 후보군 중 이미 푼 문제나 너무 어려운 문제를 제외하고 우선순위를 재정렬
- **4단계 (Generator)** : 유저의 학습 이력을 언급하며 해당 문제를 추천하는 개인화된 추천 가이드 메시지 생성

&nbsp;

### [파이프라인 4] 주간 리포트 분석 (배치 작업)
한 주간의 정량/질적 데이터를 모아 성장 지표를 산출
```mermaid
graph LR
    Data[MySQL/로그 수집] --> Agg[1. Data Aggregator<br/>정량 수치 집계]
    Agg --> Qual[2. Qualitative Analysis<br/>VectorDB 패턴 분석]
    Qual --> Type[3. Personality Analyzer<br/>유형 판별 및 지표 산출]
    Type --> Gen[4. Intelligent Reporting<br/>맞춤형 코멘트/가이드 생성]
    Gen --> Save[(MySQL 저장)]
```
- **1단계 (Data Aggregator)** : MySQL에서 주간 학습 일수, 문제 풀이 수, 단계별 통과 시간 등의 정량 로그를 집계
- **2단계 (Qualitative Analysis)** : VectorDB에 저장된 챗봇 대화 기록을 분석하여 사용자가 특정 단계에서 반복적으로 가이드를 요청했는지 혹은 특정 논리적 오류를 자주 범하는지 패턴을 추출
- **3단계 (Personality Analyzer)** : 집계된 데이터를 바탕으로 4대 핵심 지표 점수를 산출하고 사용자 유형을 결정
- **4단계 (Intelligent Reporting)** : 산출된 지표와 질적 근거를 결합하여 사용자에게 직접적인 도움이 되는 리포트 본문 작성 또한 부족한 요소에 대한 맞춤형 독해 전략을 제시


&nbsp;


## 3. 사용 모델 및 프레임워크 목록

구성 요소 | 기술 스택 | 선택 이유 및 기대 효과
-- | -- | --
LLM | Qwen-2.5-32B | 코딩,논리 추론 특화 성능으로 학생의 오류를 정확히 파악 및 유도 질문 생성
Vector DB | Qdrant | 대규모 유저 세션별 학습 맥락을 초고속 필터링 검색
Embedding model | BGE-M3 | Qdrant와의 최적화된 호환성
Orchestration | LangGraph | 순환 구조 지원으로 소크라테스식 튜터링의 복잡한 상태 관리 및 흐름 제어
Analysis | Python | 풍부한 데이터 라이브러리를 통한 정교한 학습 성취도 분석 및 리포트 자동화
Vision/OCR | Qwen2-VL-7B-Instruct + Gemini 2.0 Flash |  시각 처리와 논리 추론의 분리 파이프라인을 통해 데이터 무결성 확보 및 복잡한 코딩 문제의 완벽한 구조화(JSON) 실현

자세한 선정 이유와 테스트 코드는 [7. 모델 선정 및 테스트 코드](https://github.com/100-hours-a-week/12-codoc-12-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%84%A0%EC%A0%95-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C)에서 확인 가능


&nbsp;

## 4. 코드 및 프롬프트 설계 
### 4-1. 챗봇 
- **Intent Router Node (의도 분석)** : 사용자의 입력이 현재 단계의 ‘요약 카드 키워드’를 위한 것인지 단순 ‘개념 질문’인지 분류
```
[System Prompt]
너는 사용자의 입력 의도를 분류하는 라우터야. 다음 두 카테고리 중 하나로만 응답해.
1. CARD_PROGRESS: 현재 단계(배경/목표/규칙/제약)에 대한 정보를 제공하거나 설명을 시도하는 경우
2. GENERAL_QA: "그리디가 뭐야?", "시간 복잡도가 뭐야?" 등 개념적인 질문을 하는 경우

[Input Context]
- 현재 진행 단계: {current_node}
- 사용자 메시지: {user_input}
```
- **Socratic Guide Node (소크라테스식 가이드)** : 정답을 주지 않고 부족한 키워드를 유도하는 질문 생성 
```
[System Prompt]
너는 힌트를 직접 주지 않는 코딩 튜터 '코독'이야.
사용자의 답변에서 [{missing_keywords}]가 부족해.

[지침]
1. 절대 정답 코드나 직접적인 해결책을 말하지 마.
2. 지문의 [{problem_segment}] 부분을 다시 읽어보도록 유도해.
3. 질문은 한 번에 하나만 던져서 사용자가 스스로 생각하게 해.
4. 말투는 친절하되, 논리적 사고를 자극하는 어조를 유지해.

[Context]
- 문제 지문: {problem_text}
- 현재 단계: {current_node}
- 사용자 답변: {user_input}
```

### 4-2. 추천 및 리포트 - 성장 지수 및 리포트 산출 
- **Personalized Recommender (개인화 추천)** : 취약점 분석 기반 추천 사유 생성
```
[System Prompt]
너는 학습 전략 매니저야. 사용자의 최근 오답 패턴 [{error_pattern}]을 분석한 결과, 
이 문제가 [{weak_algorithm}] 실력을 키우는 데 최적이라고 판단했어.
사용자에게 친근하게 왜 이 문제를 추천하는지, 어떤 부분에 집중해서 풀어야 할지 가이드를 작성해줘.
```
- **Intelligent Reporting (지능형 리포트)** : 수치 데이터와 대화 데이터를 결합한 인사이트 도출
    - **성장 지수 산출 공식**
$$Growth \ Index = (Accuracy \times 0.4) + (Independence \times 0.3) + (Speed \times 0.2) + (Attendance \times 0.1)$$
    - **출석 (Attendance) 산출 공식**   
$$Attendance = (\frac{Max \ Streak}{7} \times 100 \times 0.6) + (\frac{Quests \ Completed}{21} \times 100 \times 0.4)$$
```
[System Prompt]
아래 정량 지표와 질적 대화 패턴을 결합하여 주간 성장 리포트를 작성해.

[Data Context]
- 성장 지수: {growth_index} (계산 공식 반영됨)
- 대화 패턴: {qualitative_patterns} (예: CONSTRAINT 단계에서 3번 이상 막힘)

[작성 가이드]
1. 사용자의 강점과 약점을 데이터 근거로 칭찬/조언해.
2. 특히 부족했던 [{weak_index}] 지표를 올리기 위한 구체적인 독해 전략을 제시해.
3. "당신은 '세심한 분석가' 유형입니다"와 같이 흥미로운 캐릭터 부여를 포함해.
```
### 4-3. OCR 기반 문제 구조화 
-**Text Refiner (텍스트 교정)**: OCR 노이즈 제거 및 문맥 복원
```
[System Prompt]
너는 전문 교정 에디터야. 아래 OCR 추출 텍스트에서 오타나 깨진 특수문자를 수정해줘.
단, 문제의 핵심 수치(N, K 범위 등)나 알고리즘 관련 용어는 절대 임의로 변경하지 마. 
문맥이 끊긴 부분은 자연스럽게 연결하되, 원문의 의미를 훼손하지 않는 것이 가장 중요해.
```
- **Summary Card Generator (요약 카드 생성)** : 비정형 지문을 [배경-목표-규칙-제약]으로 정제
```
[System Prompt]
알고리즘 문제 지문을 분석하여 다음 4가지 카테고리로 요약해. JSON 형식으로 출력해줘.

1. BACKGROUND: 문제가 처한 상황, 가용한 자원
2. GOAL: 최종적으로 구해야 하는 것 (최솟값, 개수 등)
3. RULE: 문제 풀이 시 반드시 지켜야 하는 로직이나 규칙
4. CONSTRAINT: 입력 데이터의 범위(N, K) 및 시간/메모리 제한

[Output Format]
{{ "background": "...", "goal": "...", "rule": "...", "constraint": "..." }}
```

&nbsp;

## 5. 멀티스텝 구조 도입의 이점
1. **교육적 일관성 유지** 
    - 단계를 분리하여 AI가 정답을 미리 유출하는 것을 방지하고 순차적 학습 유도
2. **데이터 무결성 확보**
    - OCR의 노이즈가 정규 커리큘럼 분석 데이터를 오염시키지 않도록 파이프라인 분리
3. **할루시네이션 통제**
    - 각 노드가 전용 임무(검증,가이드)만 수행하게 하여 AI의 환각 현상 최소화
4. **개인화 깊이 강화** 
    - 수치 데이터와 질적 대화 데이터를 결합하여 사용자를 잘 아는 리포트 제공 가능