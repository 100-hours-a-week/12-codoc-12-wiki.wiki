# 데이터/컨텍스트 보강 설계 (RAG) 

## 1. 전체 데이터 흐름도
사용자의 요청 유형(챗봇/추천/리포트)에 따라 문제 지식(지식 베이스)과 유저 개별 경험(장기 기억)을 결합하여 최적의 응답을 생성하는 통합 흐름 아키텍처 

### 1-1. 서비스 통합 RAG 아키텍처
```mermaid
graph LR
    %% 입력 계층
    subgraph Inputs [사용자 요청]
        In1[챗봇: 유저 메시지]
        In2[추천: 추천 요청]
        In3[리포트: 주간 분석 요청]
    end

    Inputs --> Retriever

    %% 통합 검색 계층
    subgraph Retriever [Retriever: 고성능 검색 단계]
        direction TB
        R1[Query 분석 및 임베딩]
        R2[Hybrid Search: Dense + Sparse]
        DB1[(Col 1: 문제 지식 베이스<br/>지문/단계별 정답 가이드)]
        DB2[(Col 2: 유저 메모리<br/>과거 실수/패턴/created_at)]
        R1 --> R2
        R2 --> DB1
        R2 --> DB2
    end

    Retriever --> Rerank[Re-ranking: 관련도 재정렬]
    Rerank --> Augment[Context Augmentation<br/>프롬프트 내 지식 주입]
    
    %% 생성 계층
    Augment --> Generation

    subgraph Generation [Generator: 생성 단계]
        direction TB
        G1[챗봇: 소크라테스식 개인화 가이드]
        G2[추천: 데이터 기반 추천 사유 생성]
        G3[리포트: 질적 성장 궤적 진단]
    end
```
<br> 

### 1-2. 챗봇 가이드 생성 상세 흐름 
```mermaid
graph LR
    A[입력: 유저 메시지 + Problem ID] --> B{Multi-Vector Retrieval}
    
    subgraph Search_Stage [검색 단계: Vector DB]
        B --> C[Col 1: 문제 지문/가이드 정답지]
        B --> D[Col 2: 유저 과거 실수 패턴 요약]
    end
    
    C & D --> E[증강 단계: Context Injection]
    E --> F[컨텍스트가 보강된 프롬프트 구성<br/>LangGraph State에 결합]
    
    F --> G[생성 단계: LLM 응답]
    G --> H[최종 결과: 개인화된 튜터링 가이드]
```

<br>

## 2. 사용 데이터 및 지식 소스 설명
RAG 시스템이 참조할 정적 지식(문제)와 동적 지식(유저 데이터)를 정의

소스 구분 | 데이터 내용 | 선택 이유 | 활용 기능
-- | -- | -- | --
문제 지식 베이스 | 알고리즘 문제 지문, 문단별 필수 키워드, 정답 가이드 (answer_guides), 관련 알고리즘 태그 | AI가 특정 문제의 정답과 제약사항을 정확히 인지하여 할루시네이션(환각)을 방지하기 위함 | 가이드 생성, 유사 문제 검색, 정답률 분석의 기준 데이터
유저 메모리 (Long-term) | 과거 오답 패턴 (error_summary), 챗봇 대화 로그, 성취 지표 히스토리 | "이 유저는 이전에도 N의 범위를 놓쳤음"이라는 맥락을 파악해 개인화된 가이드를 주기 위함 | 초개인화 가이드 멘트, 취약점 기반 추천, 질적 리포트 생성
알고리즘 개념 정보 | 시간 복잡도 계산법, 자료구조 특징 및 장단점 설명 | 기초 지식이 부족한 유저에게 보충 설명을 제공하기 위함 | 기초 지식 보강 및 학습 가이드라인 제시

<br>

## 3. 검색/임베딩/인덱싱 및 모델 통합 방법
### 3-1. 임베딩 및 인덱싱 
- **임베딩 모델** : BGE-M3 
- **Vector DB** : Qdrant
- **시간 가중치** : created_at 필드를 활용하여 최신 오답 기록에 더 높은 가중치 부여

### 3-2. 프롬프트 구조 
검색된 컨텍스트를 아래와 같이 구조화하여 모델에게 전달함으로써 답변의 근거를 강화
```
[System Persona]
- 당신은 코딩 테스트 튜터 'CodoC'입니다. 유저의 과거 실수를 기억하고 이를 기반으로 유도 질문을 던집니다.

[Retrieved Context: Problem]
- 현재 문제: {problem_title}
- 핵심 단계 가이드: {answer_guides}

[Retrieved Context: User Memory]
- 유저 최근 취약점: {user_error_summary}
- 과거 유사 실수: {past_relevant_errors} (시간순 정렬)

[User Input]
- 유저 답변: {user_message}

[Mission]
1. 검색된 [answer_guides]와 유저 답변을 비교하여 논리적 비약이나 키워드 누락을 확인하세요.
2. [User Memory]를 참고하여, 유저가 이전에 범했던 '경계값 실수' 등을 다시 하지 않도록 주의 깊게 유도하세요.
3. 정답을 직접 주지 말고, 스스로 생각하게 하는 소크라테스식 질문을 던지세요.
```

<br>

## 4. 컨텍스트 보강 도입 효과 및 검증 계획 
### 4-1. 도입 전후 예상 효과 

구분 | 도입 전 (일반 LLM) | 도입 후 (RAG 기반 코독)
-- | -- | --
챗봇 | "지문을 다시 읽으세요"라는 일반적인 답변 | 과거 실수를 짚어주는 1:1 과외 선생
추천 | 랜덤 혹은 단순 유형별/난이도별 문제 나열 | 유저의 오답 히스토리와 유사도가 가장 높은 '취약점 보완 문제' 추천
리포트 | 단순 문제 풀이 수 통계 | 성장 궤적과 태도를 분석하는 정성적 리포트

### 4-2. 검증 지표 
- **정량적 지표**
    - `가이드 성공률` : AI의 가이드를 받은 후 유저가 필수 키워드를 정확히 입력하여 단계 전이에 성공하는 비율
        
        $$
        Acceptance \ Rate = \frac{Success \ After \ Guide}{Total \ Guides \ Provided} \times 100
        $$
        
    - `유사도 점수` : 생성된 답변이 검색된 answer_guides와 얼마나 일치하는지 측정
    - `추천 클릭률 (CTR)` : 추천된 문제를 유저가 실제로 풀이하기 위해 선택하는 비율
- **정성적 지표**
    - `할루시네이션 지수` : 생성된 답변이 검색된 answer_guides의 사실적 범위를 벗어나는지 검증 (LLM-as-a-Judge 활용)
    - `체감 개인화 점수 (FSR)` : 사용자가 느끼는 챗봇 체감 만족도 조사

