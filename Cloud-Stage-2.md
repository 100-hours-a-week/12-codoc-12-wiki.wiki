# 수정중!!!
# 2. CI(지속적 통합) 파이프라인 구축 설계

## 1. CI 도입 배경

### 1.1 현재 서비스 및 개발 환경
현재 codoc(코독) 서비스는 다음과 같은 구조를 가진다.

- 단일 EC2 인스턴스(1단계 Big Bang 운영): `Nginx + React 정적 파일 + Spring Boot API + MySQL + FastAPI(AI 서비스)`

배포는 자동화된 파이프라인 없이, 담당자가 직접 SSH 접속 후 아래 과정을 순차적으로 수동 수행한다.

- 프론트엔드 빌드 → 정적 파일 교체(Nginx 반영)
- 백엔드 빌드 및 재기동
- AI 서버 재시작(또는 AI 배포 반영)

이 구조는 MVP 단계에서 빠른 기능 검증에는 적합하지만, 팀 규모 확대 및 기능 증가에 따라 개발·운영 리스크가 누적되는 한계를 가진다.

### 1.2 기존 배포·검증 방식의 문제점

#### 인프라 안정성
- Spring Boot 재기동 시 API 전체 중단
- AI 서비스 재시작 시 AI 기능(챗봇/요약 등) 동시 중단
- 배포 시점의 메모리 피크/응답 지연 가능

#### 운영 관측성 및 신뢰성 부족
- 배포 성공 여부를 정량적으로 검증할 기준/수단 부재
- 장애 발생 시 원인 추적이 로그 확인에 의존
- 즉각적인 롤백을 위한 아티팩트/버전 관리 체계 부재

#### 코드 품질 관리
- PR 병합 전 자동 테스트/정적 분석 부재
- 코드 스타일/품질 기준이 개인 판단에 의존

#### 운영 효율성 및 인적 리소스 저하
- 반복적인 빌드·배포 작업으로 피로 누적
- 배포 담당자 의존성 증가
- 실수(명령어 오타, 순서 오류)로 인한 장애 가능성

---

## 2. CI 도입 목표 및 기대 효과

- PR 단위 자동 빌드/테스트로 **머지 전 오류 사전 차단**
- 정적 분석·의존성/보안 점검으로 **품질 기준의 팀 규칙화**
- 결과(성공/실패) 히스토리화로 **운영 신뢰성 강화**
- 향후 CD(지속적 배포)로 확장 가능한 기반 확보

### 2.1 문제 해결 관점
- PR 자동 검증으로 운영 유입 전 차단
- 빌드 실패 시 즉각 피드백
- 휴먼 에러 최소화

### 2.2 서비스 운영 관점
- 배포 안정성 향상, 장애 가능성 감소
- 빌드/테스트/정적분석 지표의 정량적 관리

### 2.3 개발 문화 및 협업
- “돌아가면 OK” → “검증 통과 후 병합”
- 리뷰는 설계/로직에 집중
- 신규 인원 온보딩 비용 감소

---

## 3. CI 도구 비교 및 선택

### 3.1 평가 기준
- **비용 효율성(초기 단계 적합성)**  
  MVP 단계에서 과도한 고정비 또는 사용량 기반 과금이 발생하지 않는지,  
  무료 티어로 실험·운영이 가능한지를 중점적으로 평가한다.

- **협업/학습 비용**  
  팀원들이 빠르게 이해하고 운영할 수 있는 설정 방식(YAML 등),  
  GitHub PR 중심 개발 흐름과의 자연스러운 연계 여부를 고려한다.

- **인프라 요구사항(별도 서버 필요 여부)**  
  CI 도구 운영을 위해 별도의 서버(Jenkins 등) 구축·보안·유지보수가 필요한지,  
  관리 부담이 어느 정도인지 평가한다.

### 3.2 후보 도구 비교 (2026년 기준)

| 도구 | 비용 효율성(초기 단계) | 협업/학습 비용 | 인프라 요구사항 | 장점 | 단점 | 무료 티어 / 비용 구조 |
|---|---|---|---|---|---|---|
| **GitHub Actions** | **매우 우수** | **낮음** | **별도 서버 불필요** | GitHub 저장소와 기본 연동, 설정 간단, 러닝커브 낮음, 커뮤니티·예제 풍부 | 대규모 파이프라인 제어는 Jenkins 대비 제한 | **Public Repo: 무제한 무료** / **Private Repo: 월 2,000분 무료**, 초과분 사용량 기반 과금 |
| **GitLab CI** | 보통 | 보통 | 별도 서버 불필요 | GitLab과 완전 통합, 브랜치/환경별 파이프라인 제어 우수 | GitLab 미사용 시 도입/이전 부담 | **Free: 약 400분/월**, 초과 시 플랜/유료 minutes 필요 |
| **Jenkins** | 낮음 | 높음 | 별도 서버 필요 | 플러그인 기반 확장성, 복잡한 파이프라인 구성 가능 | 서버 구축·운영 필요, 유지보수 부담 큼 | 도구 자체는 무료이나 **서버 비용 + 운영 인력 비용** 발생 |
| **CircleCI** | 우수 | 보통 | 별도 서버 불필요 | 설정 비교적 간단, 클라우드형, 초기 무료 분량 큼 | 사용량 증가 시 비용 예측·관리 필요 | **Free: 약 6,000분/월**, 이후 크레딧(사용량) 기반 과금 |

#### 비용 관점 보충(실무 가정)
- 월간 CI 실행 시간이 **약 700~1,000분** 수준(소규모 팀, PR 중심)일 경우:
  - **GitHub Actions(Private)**: 무료 2,000분 내 → **추가 비용 없음**
  - **CircleCI**: 무료 6,000분 내 → **추가 비용 없음**
  - **GitLab CI**: 무료 400분 초과 가능 → **유료 전환 가능성 높음**
  - **Jenkins**: CI 분 자체는 무료이나 **EC2/VM 비용 + 운영·보안 관리 인력 비용**이 상시 발생

---

### 3.3 최종 도구: GitHub Actions

GitHub Actions는 본 프로젝트의 평가 기준을 가장 균형 있게 충족하는 도구로 판단하였다.

- **비용 효율성**  
  - Public 저장소: CI 실행 시간 무제한 무료  
  - Private 저장소: 월 2,000분 무료 제공으로 초기 단계 비용 0원 가능  
  → MVP 단계에서 비용 부담 없이 실험·운영 가능

- **협업/학습 비용 최소화**  
  - GitHub 기반 협업 구조와 즉시 통합  
  - YAML 기반 선언적 설정으로 문서화·유지보수 용이  
  - PR 중심 개발 흐름과 자연스럽게 연계되어 코드 리뷰·검증 프로세스 일관성 확보

- **인프라 요구사항 최소화**  
  - 별도 CI 서버 구축/운영 불필요  
  - 보안, 백업, 러너 관리 등 인프라 운영 부담 제거

> 따라서 codoc 프로젝트의 **초기 단계(비용 최소화, 빠른 도입, 낮은 운영 부담)**와 <br>
> 향후 **CD(지속적 배포) 확장 가능성**을 모두 고려할 때, <br>
> **GitHub Actions가 가장 현실적이고 효율적인 CI 도구**라고 결론내렸다.

---

## 4. CI 파이프라인 전체 설계 개요

### 4.1 브랜치 전략 연계
- `feature/*`: 기능 개발
- `develop`: 통합 검증
- `main`: 릴리즈 기준
- `hotfix/*`: 긴급 수정(필요 시)

### 4.2 트리거 전략
- **PR 기반 검증**: `pull_request`(to `develop`, `main`)
- **릴리즈 검증/산출물**: `push(main)`

### 4.3 단계 요약
1) Checkout → 2) 런타임 세팅 → 3) 의존성 설치/캐시 → 4) 빌드 → 5) 테스트 →  
6) 정적 분석(포맷/보안/의존성 포함) → 7) (main) 아티팩트 업로드

---

## 5. 브랜치별 CI 파이프라인 설계

> 원칙: “모든 브랜치 동일 CI”를 피하고 **역할별 차등 검증**으로 속도/품질 균형

### 5.1 Feature 브랜치
- 트리거: `pull_request`(to `develop`)
- 작업: 변경 영역만 빌드/테스트/정적분석(paths)
- 정책: 실패 시 병합 차단(Required checks)

### 5.2 Develop 브랜치
- 트리거: `pull_request`(to `develop`)
- 작업: 서비스별 빌드 + 테스트 + 정적 분석(필수)
- 정책: CI 실패 시 병합 불가

### 5.3 Hotfix 브랜치
- 트리거: `pull_request`(to `main`)
- 작업: 핵심 빌드/핵심 테스트
- 정책: CI 성공 시에만 반영

### 5.4 Main 브랜치
- 트리거: `push(main)` + `pull_request`(to `main`)
- 작업: 전체 검증 + 아티팩트 생성
- 정책: Required checks 필수

---

## 6. CI 파이프라인 YAML 구조 설계 및 구현

### 6.1 실행 전략
- PR에서만 검증 강제(`develop/main`)
- `paths`로 변경 서비스만 실행
- `main`에서만 산출물 업로드

### 6.2 설계 원칙
- 워크플로우 분리: `backend-ci.yml`, `frontend-ci.yml`, `ai-ci.yml`
- 초기 단계는 가독성/명시성 우선
- 캐시/조건부 실행 적극 활용

### 6.3 YAML 예시

#### 6.3.1 backend-ci.yml (Spring Boot / **Java 21**)

```yaml
name: backend-ci

on:
  pull_request:
    branches: [develop, main]
    paths:
      - "backend/**"
      - ".github/workflows/backend-ci.yml"
  push:
    branches: [main]
    paths:
      - "backend/**"
      - ".github/workflows/backend-ci.yml"

permissions:
  contents: read

jobs:
  build-test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
          cache: gradle

      - name: Gradle build
        run: ./gradlew clean build --no-daemon

      - name: Unit tests
        run: ./gradlew test --no-daemon

      # 정적 분석(스타일/버그)
      - name: Static analysis
        run: ./gradlew check --no-daemon

      # (선택) 의존성 취약점 검사(High 이상 실패)
      - name: Dependency audit (optional)
        run: |
          ./gradlew dependencyCheckAnalyze || true

      # main에서만 아티팩트 업로드
      - name: Upload artifact (JAR)
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar
          path: backend/build/libs/*.jar
          retention-days: 14
```

#### 6.3.2 frontend-ci.yml (Node / 정적 분석 확장)
```

name: frontend-ci

on:
  pull_request:
    branches: [develop, main]
    paths:
      - "frontend/**"
      - ".github/workflows/frontend-ci.yml"
  push:
    branches: [main]
    paths:
      - "frontend/**"
      - ".github/workflows/frontend-ci.yml"

permissions:
  contents: read

jobs:
  build-test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node (LTS)
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Format check
        run: npm run format:check

      - name: Dependency audit (High+)
        run: npm audit --audit-level=high

      - name: Test
        run: npm test --if-present

      - name: Build
        run: npm run build

      - name: Upload artifact (build output)
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build
          path: |
            frontend/build
            frontend/.next
          retention-days: 7

```

#### 6.3.3 ai-ci.yml (FastAPI / Python, 무거운 모델 분리)

```

name: ai-ci

on:
  pull_request:
    branches: [develop, main]
    paths:
      - "ai/**"
      - ".github/workflows/ai-ci.yml"
  push:
    branches: [main]
    paths:
      - "ai/**"
      - ".github/workflows/ai-ci.yml"

permissions:
  contents: read

jobs:
  lint-test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ai

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Lint (ruff/flake8)
        run: |
          ruff check . || flake8 .

      - name: Dependency audit (High+)
        run: |
          pip install pip-audit
          pip-audit -l

      - name: Test (pytest)
        run: pytest -q

      # 모델/가중치 빌드는 CI에서 제외(원칙)
      - name: Build package (optional)
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          python -m pip install build
          python -m build

      - name: Upload artifact (wheel)
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: ai-wheel
          path: ai/dist/*.whl
          retention-days: 7

```

## 7. 기술 스택별 CI 실행 전략

codoc 프로젝트는 단일 언어가 아닌 **다중 기술 스택(SPA + JVM + Python)** 구조를 가진다.  
따라서 기술 스택별 특성과 빌드 비용을 고려해 CI 전략을 분리 설계한다.

### 7.1 Backend (Spring Boot / **Java 21**)
- 런타임: **Java 21 (LTS)**
- 빌드 도구: Gradle Wrapper
- 기본 검증 단계:
  - `clean build` → `test` → `check`
- 정적 분석:
  - 코드 스타일/버그: `gradle check`(Checkstyle/SpotBugs 등 포함 가능)
  - (선택) 의존성 취약점: Dependency-Check 등
- 산출물:
  - `main` 브랜치에서만 JAR 업로드(릴리즈 이력/롤백 목적)

**설계 의도**
- PR 단계에서 컴파일/테스트/정적 분석으로 회귀를 차단
- `main`에서만 아티팩트 보관하여 저장 비용 및 관리 복잡도 최소화

---

### 7.2 Frontend (Node / React·Next.js)
- 런타임: Node **LTS**
- 의존성 관리: `npm ci`(재현성 보장)
- 기본 검증 단계:
  - Lint: `npm run lint`
  - Format: `npm run format:check`
  - 의존성 보안: `npm audit --audit-level=high`
  - Test: `npm test --if-present`
  - Build: `npm run build`
- 산출물:
  - `main`에서만 정적 빌드 결과 업로드

**설계 의도**
- Lint/Format/Dependency Audit을 분리해 **코드 스타일·보안·품질을 단계적으로 검증**
- 단순 `lint`에 그치지 않고 **의존성 취약점(High+)을 CI 실패 조건**으로 설정

---

### 7.3 AI Service (FastAPI / Python)
AI 서비스는 다음 특성으로 인해 **경량 검증 중심**으로 CI를 설계한다.
- PyTorch/TensorFlow 등 대형 프레임워크 사용 가능성
- 모델 가중치 및 외부 리소스로 인한 빌드 시간/용량 부담

**기본 검증 단계**
- Lint: `ruff` 또는 `flake8`
- 테스트: `pytest`
- 의존성 보안: `pip-audit`(High 이상 실패)
- (선택) 패키징: `python -m build` (오직 `main`에서만)

#### 7.3.1 Python 기반 CI 구성 시 유의사항
- **모델 가중치/대형 바이너리는 CI에서 제외**  
  → Git LFS 또는 S3 등 외부 스토리지로 관리
- **모델/이미지 빌드는 별도 파이프라인으로 분리**  
  → CI는 런타임 검증(import/단위 테스트/보안) 중심
- 대형 프레임워크(Pytorch/TensorFlow) 사용 시:
  - 캐시 적극 활용
  - `main`에서만 패키징 수행
  - 장기적으로는 릴리즈 전용 파이프라인 분리 고려

---

## 8. 정적 분석(Static Analysis) 및 품질 정책

### 8.1 정적 분석 구성(확장)
초기 단계에서도 **코드 품질·보안·의존성**을 함께 검증한다.

- **Frontend**
  - Lint: ESLint
  - Format: Prettier(`format:check`)
  - Dependency: `npm audit --audit-level=high`
- **Backend**
  - 코드/버그: `gradle check`(Checkstyle/SpotBugs 등)
  - (선택) 의존성 취약점 검사 도구
- **AI(Python)**
  - 코드: ruff/flake8
  - Dependency: `pip-audit`

> 단순 `lint`에 그치지 않고 **포맷/보안/의존성**까지 포함하는 것이 목표다.

### 8.2 SonarCloud 연계(단계적 도입)
- CI 안정화 이후 도입
- Quality Gate(coverage/bug/vulnerability) 기준을 명시
- 초기에는 과도한 병목 방지를 위해 실패 기준을 보수적으로 설정

### 8.3 오탐(False Positive) 대응 정책
정적 분석 도구는 업데이트 권고/경미 이슈로 CI가 과도하게 실패할 수 있다.

- **실패 기준**: Critical/High만 CI 실패
- Medium/Low는 기술부채로 백로그 관리
- 오탐 발생 시:
  - 규칙 예외(Allowlist) 또는 임계값 조정
  - 이슈/PR에 근거 기록 후 조치

---

## 9. 빌드 성능 최적화 전략

### 9.1 병렬 실행 구조
- 워크플로우를 서비스 단위(`backend/frontend/ai`)로 분리
- PR에서 **변경된 서비스만 실행(paths)** 하여 불필요한 실행 제거

### 9.2 의존성 캐싱 전략
- Gradle: `actions/setup-java` 캐시
- npm: `actions/setup-node` 캐시
- pip: `actions/setup-python` 캐시

### 9.3 최적화 항목 정리(표)

| 최적화 항목 | 적용 위치 | 기대 효과 |
|---|---|---|
| paths 필터 | 워크플로우 트리거 | 변경된 서비스만 실행 |
| 의존성 캐시 | setup 단계 | 설치 시간 대폭 단축 |
| 병렬 실행 | 워크플로우 분리 | 전체 대기 시간 감소 |
| 테스트 차등 | 브랜치 정책 | 속도/품질 균형 |
| 무거운 AI 분리 | AI 파이프라인 | 러너 제한/시간 초과 방지 |

---

## 10. 아티팩트 및 결과물 관리 전략

### 10.1 저장 원칙
- **`main` 브랜치에서만 아티팩트 보관**
- PR/개발 단계에서는 저장하지 않아 비용·관리 복잡도 최소화

### 10.2 보관 정책 및 스토리지 최적화
- 대용량 산출물은 **7~14일** 단기 보관
- 불필요한 누적 방지

### 10.3 재빌드 및 이력 관리
- `main` push마다 릴리즈 후보 산출물 보관
- 장애 시 직전 아티팩트로 롤백 가능

---

## 11. CI 결과 활용 및 운영 자동화

### 11.1 CI 상태 시각화
- `main` 기준 CI Badge를 README/Wiki에 노출

### 11.2 실패 알림 및 대응
- PR 작성자가 1차 수정
- Required Checks 실패 시 **병합 금지(우회 금지)**

CI 실패 시 다음과 같은 방식으로 결과를 활용한다.

- Pull Request 병합 차단
    - GitHub Required Status Check 설정을 통해 CI 실패 시 dev / main 브랜치 병합 불가
- 즉각적인 피드백 제공
    - GitHub Actions 결과를 PR 화면에서 바로 확인 가능
- 기본 알림 활용
    - GitHub 이메일 및 앱 알림을 통해 실패 상황 공유
    - Discord 연동으로 팀 실시간 알림 가능

### 11.3 PR 코멘트 자동화
- 초기에는 기본 로그 확인
- 필요 시 실패 원인 요약 코멘트 자동화 도입

---

## 12. GitHub Actions 운영 이슈 및 대응 전략

### 12.1 퍼블릭/프라이빗 저장소
- 현재는 **퍼블릭 저장소 기준**
- 프라이빗 전환 대비:
  - 캐시 적극 활용
  - 워크플로우 분리/경량화
  - AI 빌드 분리 전략 유지

### 12.2 장시간 실행 우회
- 캐시, 분리, AI 경량화
- 필요 시 러너 전략 검토(운영 비용/보안 고려)

---

## 13. GitHub 설정 및 운영 가이드

### 13.1 Branch Protection Rules
- `develop`, `main` 보호 적용

### 13.2 필수 CI Job(Required Checks)
- `backend-ci`
- `frontend-ci`
- `ai-ci`

### 13.3 운영 시 유의사항
- CI 실패 상태에서 병합 금지
- 임시 스킵 시 반드시 근거 기록

---

## 14. CI 파이프라인 전체 흐름도

1) `feature/*`에서 작업 → PR(`develop`)  
2) CI 자동 실행(경로 기반)  
3) 실패 시 병합 차단(Required Checks)  
4) 성공 시 `develop` 병합  
5) `develop → main` PR 검증  
6) `main` 병합/푸시 → 아티팩트 생성  
7) (향후) CD 파이프라인 연계