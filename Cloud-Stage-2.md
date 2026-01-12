# 2. CI(지속적 통합) 파이프라인 구축 설계

## 1. CI 도입 배경

### 1.1 현재 서비스 및 개발 환경
현재 codoc(코독) 서비스는 다음과 같은 구조를 가진다.

- 단일 EC2 인스턴스(1단계 Big Bang 운영): `Nginx + React 정적 파일 + Spring Boot API + MySQL + FastAPI(AI 서비스)`

현재 배포는 자동화된 파이프라인 없이, 담당자가 운영 서버에 SSH로 접속해 아래 절차를 순차적으로 수동 수행한다.

| 단계 | 수동 수행 작업 | 대표 리스크 |
|---|---|---|
| FE 배포 | 빌드 → 정적 파일 교체 → Nginx 반영 | 파일 누락/경로 오류 |
| BE 배포 | 빌드 → 프로세스 재기동 | 재기동 중 API 중단 |
| AI 반영 | 서버 재시작 또는 코드 반영 | AI 기능 동시 중단 |
| 검증 | 브라우저/수동 API 호출 | 누락/편차 발생 |

> 결론적으로, MVP 단계에서는 빠른 배포가 가능하지만 <br>
> **재현 가능한 검증 체계**가 부재하여 변경이 누적될수록 운영 리스크가 증가한다.

---

### 1.2 기존 배포·검증 방식의 문제점

#### 인프라 안정성 리스크
- Spring Boot 재기동 시 API 전체 중단
- AI 서비스 재시작 시 AI 기능(챗봇/요약 등) 동시 중단
- 배포 시점의 메모리 피크/응답 지연 가능

#### 운영 관측성 및 변경 신뢰성 부족
- 배포 성공 여부를 정량적으로 검증할 기준/수단 부재
- 장애 발생 시 원인 추적이 로그 확인에 의존
- 즉각적인 롤백을 위한 아티팩트/버전 관리 체계 부재

#### 사전 품질 게이트 부재
- PR 병합 전 자동 테스트/정적 분석 부재
- 코드 스타일/품질 기준이 개인 판단에 의존

#### 운영 효율 및 인적 리소스 비효율
- 반복적인 빌드/배포 작업으로 피로 누적
- 배포 담당자 의존성 증가
- 실수(명령어 오타, 순서 오류)로 인한 장애 가능성

**문제 요약(원인-영향 정리)**

| 문제 영역 | 핵심 원인 | 운영 영향 |
|---|---|---|
| 안정성 | 운영 서버에서 재기동/작업 집중 | 배포 중 다운타임/성능 저하 |
| 신뢰성 | 표준 검증/기록 부재 | 배포 성공 여부 판단 어려움 |
| 품질 | 자동 테스트/정적 분석 부재 | 회귀/컨벤션 이탈 유입 |
| 효율 | 수동 절차 의존 | 반복 비용 증가, 개인 의존 |

---

## 2. CI 도입 목표 및 기대 효과

CI 도입의 목적은 단순 자동화가 아니라, **운영 서버와 분리된 Runner에서 표준 검증을 수행**하고 
**병합 전 품질 게이트를 강제**하여 **변경의 신뢰성을 확보**하는 것을 목표로 한다.

### 2.1 문제 해결 관점

| 항목 | CI 도입 전 | CI 도입 후(목표) |
|---|---|---|
| 머지 전 오류 차단 | 로컬/수동 검증에 의존 | PR에서 빌드/테스트/정적분석 자동 실행 |
| 피드백 속도 | 이슈 발견 시점이 늦음 | PR 단위로 즉시 실패 피드백 |
| 휴먼 에러 | 명령/순서 실수 가능 | 표준 YAML로 절차 고정 |

### 2.2 서비스 운영 관점

| 항목 | CI 도입 전 | CI 도입 후(목표) |
|---|---|---|
| 운영 서버 가용성 | 배포 시점에 작업 집중 | Runner에서 검증 수행(운영 부담 감소) |
| 변경 신뢰성 | 성공/실패 근거 부족 | 로그/결과 히스토리로 정량 관리 |
| 롤백 준비 | 아티팩트/버전 체계 불명확 | main 기준 아티팩트 보관 + 태깅 기반 복원 |

### 2.3 개발 문화 및 협업
- 검증 통과 후 병합(Required Checks 기반)
- 리뷰는 포맷/스타일이 아니라 **설계·로직·도메인**에 집중
- 신규 인원은 문서 + 파이프라인으로 동일한 품질 기준을 빠르게 학습

---

## 3. CI 도구 비교 및 선택

### 3.1 평가 기준
- **비용 효율성(초기 단계 적합성)**  
  MVP 단계에서 추가 고정비/운영비 없이 무료 티어 범위 내 운영 가능 여부
- **협업/학습 비용**  
  GitHub PR 기반 개발 흐름과의 자연스러운 통합, YAML 구성 난이도/레퍼런스
- **인프라 요구사항(별도 서버 필요 여부)**  
  CI 서버 구축/보안/운영(업데이트/권한/장애 대응) 부담 유무

### 3.2 후보 도구 비교 (2026년 기준)

| 도구 | 비용 효율성(초기 단계) | 협업/학습 비용 | 인프라 요구사항 | 장점 | 단점 | 무료 티어 / 비용 구조 |
|---|---|---|---|---|---|---|
| **GitHub Actions** | **매우 우수** | **낮음** | **별도 서버 불필요** | GitHub 저장소와 기본 연동, 설정 간단, 러닝커브 낮음, 커뮤니티·예제 풍부 | 대규모 파이프라인 제어는 Jenkins 대비 제한 | **Public Repo: 무제한 무료** / **Private Repo: 월 2,000분 무료**, 초과분 사용량 기반 과금 |
| **GitLab CI** | 보통 | 보통 | 별도 서버 불필요 | GitLab과 완전 통합, 브랜치/환경별 파이프라인 제어 우수 | GitLab 미사용 시 도입/이전 부담 | **Free: 약 400분/월**, 초과 시 플랜/유료 minutes 필요 |
| **Jenkins** | 낮음 | 높음 | 별도 서버 필요 | 플러그인 기반 확장성, 복잡한 파이프라인 구성 가능 | 서버 구축·운영 필요, 유지보수 부담 큼 | 도구 자체는 무료이나 **서버 비용 + 운영 인력 비용** 발생 |
| **CircleCI** | 우수 | 보통 | 별도 서버 불필요 | 설정 비교적 간단, 클라우드형, 초기 무료 분량 큼 | 사용량 증가 시 비용 예측·관리 필요 | **Free: 약 6,000분/월**, 이후 크레딧(사용량) 기반 과금 |

#### 비용 관점 보충(실무 가정)
월간 CI 실행 시간이 **약 700~1,000분**(소규모 팀, PR 중심)이라면:
- **GitHub Actions**: public 저장소 기준 추가 비용 없음
- **CircleCI**: 무료 6,000분 내 운영 가능(이후 크레딧 과금)
- **GitLab CI**: 무료 400분 초과 가능 → 유료 전환 가능성 높음
- **Jenkins**: 분당 비용은 무료지만 서버 비용 + 운영 비용이 상시 발생
---
### 3.3 최종 도구: GitHub Actions

GitHub Actions는 프로젝트의 평가 기준을 가장 균형 있게 충족한다.

- **비용 효율성**
  - Public 저장소: CI 실행 시간 무제한 무료
  - Private 저장소: 월 2,000분 무료 제공(초기 비용 0원 가능)
  - → MVP 단계에서 비용 부담 없이 실험/운영 가능

- **협업/학습 비용 최소화**
  - GitHub 기반 협업 구조와 즉시 통합
  - YAML 기반 선언형 설정으로 문서화/유지보수 용이
  - PR 중심 개발 흐름과 자연스럽게 연계되어 검증/리뷰 흐름이 일관됨

- **인프라 운영 부담 최소화**
  - 별도 CI 서버 구축/운영 불필요
  - 러너 관리, 보안 패치 등 운영 부담 제거

> 따라서 codoc 프로젝트의 초기 단계(비용 최소화, 빠른 도입, 낮은 운영 부담)와  
> 향후 CD 확장 가능성까지 고려할 때, **GitHub Actions가 가장 현실적인 선택**이라고 결론 내렸다.
---

## 4. CI 파이프라인 전체 설계 개요

### 4.1 브랜치 전략 연계
| 브랜치 | 역할 | 생성/병합 흐름 |
|---|---|---|
| feature/* | 기능 개발 단위 | feature/* → PR → develop |
| develop | 통합 검증 브랜치 | develop → PR → main |
| main | 릴리즈 기준 브랜치 | main push 시 산출물 생성(아티팩트) |
| hotfix/* | 긴급 수정(필요 시) | hotfix/* → PR → main (+ develop 반영) |

커밋 컨벤션
- `feat:` 기능
- `fix:` 버그 수정
- `chore:` 설정/빌드/문서
- `refactor:` 리팩토링(동작 변경 없음 또는 최소화)

#### 실무적 브랜치 흐름(Git-flow 기반)

- **Main**: 실제 사용자에게 제공되는 운영 코드(가장 엄격히 관리)
- **Develop**: 다음 버전 통합 공간(테스트 서버 배포용)
- **Feature**: 개별 기능 개발 후 develop으로 병합

#### 보안 관점에서의 Develop 브랜치(간략)

- **위험 관리**: develop은 변경이 잦아 사고 가능성이 상대적으로 높음  
- **격리 전략**: develop(테스트 서버)과 main(운영 서버)을 물리적으로 분리  
- **권장 설정**: Branch Protection Rules 적용 — develop이라도 **리뷰 승인(Approve) 없이는 병합 불가**  

> 요약: **develop은 운영에 직접 영향 없이 실험·통합하는 “공용 작업실”**이며,  
> 충분히 검증된 코드만 **main으로 이동해 운영 서버에 반영**한다.


### 4.2 트리거 전략
| 트리거 | 대상 브랜치 | 목적 |
|---|---|---|
| pull_request | to develop / main | 병합 전 사전 검증(품질 게이트) |
| push | main | 릴리즈 기준 산출물 생성 + 이력 보관 |


본 프로젝트는 pull_request 기반 CI를 기본 전략으로 채택한다.  
이는 코드가 실제 브랜치에 반영되기 전에 품질 검증을 강제하고, 병합 시점을 명확한 의사결정 지점으로 만들기 위함이다.  

> **운영 서버에서 빌드하지 않는다.** 검증은 Runner에서 수행한다
> (빌드/테스트는 Runner에서, 서비스는 운영 서버에서)

### 4.3 단계 요약
1) Checkout → 2) 런타임 세팅 → 3) 의존성 설치/캐시 → 4) 빌드 → 5) 테스트 →  
6) 정적 분석(포맷/보안/의존성 포함) → 7) (main) 아티팩트 업로드

| 단계 | 목적 | 주요 작업 |
|---|---|---|
| Checkout | 소스 확보 | actions/checkout |
| Runtime setup | 빌드 환경 통일 | Java/Node/Python 설정 |
| Dependency install + Cache | 시간 최적화 | Gradle/npm/pip 캐시 |
| Build | 컴파일/빌드 검증 | gradle build / npm build |
| Test | 회귀 차단 | JUnit/Jest/pytest |
| Static Analysis | 품질/보안/의존성 | lint/format/audit(High+) |
| Artifact(조건부) | 이력/롤백 준비 | main에서만 업로드 |

---

## 5. 브랜치별 CI 파이프라인 설계

> 모든 브랜치 동일 CI를 피하고 **역할별 차등 검증**으로 속도/품질 균형을 맞춘다.

### 5.1 Feature 브랜치
- 트리거: `pull_request`(to `develop`)
- 목표: 빠른 피드백(수 분 내), 변경 범위 중심 검증
- 정책: Required checks 실패 시 병합 차단

| 검증 범주 | 수행 내용 | 실패 시 처리 |
|---|---|---|
| Build | FE/BE/AI 해당 영역 빌드 확인 | PR merge 차단 |
| Test | 단위 테스트(가능한 범위) | PR merge 차단 |
| Static | lint/format, dependency audit(High+) | PR merge 차단 |

### 5.2 Develop 브랜치
- 트리거: `pull_request`(to `develop`)  
- 목표: 통합 전 검증의 표준화(품질 게이트 강화)
- 정책: develop 병합은 “검증 통과”를 전제

| 검증 범주 | 수행 내용 | 비고 |
|---|---|---|
| Build/Test | 서비스별 빌드 + 단위 테스트 | 기본 필수 |
| Static | 린트/포맷/의존성 취약점 검사 | High 이상 실패 |
| 선택(추후) | SonarCloud/커버리지 | 파이프라인 안정화 후 도입 |

### 5.3 Hotfix 브랜치
- 트리거: `pull_request`(to `main`)
- 목표: 운영 영향 최소화(핵심 경로 보호)
- 정책: 최소 검증이지만 **운영 반영 전 필수 통과**

| 검증 범주 | 수행 내용(최소) |
|---|---|
| Build | 운영 빌드 성공 여부 |
| Test | 핵심 테스트(스모크/크리티컬) |
| Static | lint + 보안(High) |

### 5.4 Main 브랜치
- 트리거: `push(main)` + `pull_request(to main)`
- 목표: 릴리즈 기준 검증 + 산출물 보관
- 정책: 아티팩트는 main에서만 생성/업로드

| 산출물 | 생성 위치 | 보관 목적 |
|---|---|---|
| backend JAR | main push | 롤백/이력 |
| frontend build 결과 | main push | 배포 패키지/검증 |

---

## 6. CI 파이프라인 YAML 구조 설계 및 구현

### 6.1 실행 전략
- PR에서만 검증 강제(`develop/main`)
- `paths`로 변경 서비스만 실행
- `main`에서만 산출물 업로드

### 6.2 설계 원칙
| 원칙 | 적용 이유 |
|---|---|
| 워크플로우 분리(서비스 단위) | 변경된 영역만 실행하여 시간/비용 절감 |
| 명시성 우선(초기 단계) | 유지보수/온보딩 비용 감소 |
| 캐시 적극 활용 | 의존성 설치가 병목이므로 최우선 최적화 |
| 보안/의존성 검증 포함 | 단순 lint를 넘어 품질 기준을 팀 규칙으로 고정 |

워크플로우 파일 구조
- `.github/workflows/backend-ci.yml`
- `.github/workflows/frontend-ci.yml`
- `.github/workflows/ai-ci.yml`

### 6.3 YAML 예시
> 아래 예시는 “구조/원칙”을 보여주기 위한 템플릿이며, 실제 경로/명령은 레포 구조에 맞게 조정한다.

#### 6.3.1 backend-ci.yml (Spring Boot / Java 21)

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
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: backend-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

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

      - name: Grant execute permission for gradlew
        run: chmod +x ./gradlew

      # (빌드 + 테스트 + 정적 분석)
      - name: Build & Test & Check
        run: ./gradlew clean build --no-daemon

      # 의존성 취약점 검사 (실패해도 CI는 통과)
      - name: Dependency Vulnerability Scan (optional)
        run: ./gradlew dependencyCheckAnalyze || true

      # main 브랜치에 push된 경우만 아티팩트 업로드
      - name: Upload Artifact (JAR) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}
          path: backend/build/libs/*.jar
          if-no-files-found: error
          retention-days: 14
```

#### 6.3.2 frontend-ci.yml (Node / 정적 분석 확장)
```yaml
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
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: frontend-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  verify:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js (20)
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json

      - name: Install
        run: npm ci

      - name: Lint (if present)
        run: npm run lint --if-present

      - name: Format Check (if present)
        run: npm run format:check --if-present

      - name: Typecheck (if present)
        run: npm run typecheck --if-present

      - name: Dependency Audit (warn-only)
        run: npm audit --audit-level=high || true

      - name: Test (if present)
        run: npm test --if-present

      - name: Build
        run: npm run build

      - name: Detect build output
        id: out
        run: |
          OUT=""
          [ -d dist ] && OUT="$OUT dist"
          [ -d build ] && OUT="$OUT build"
          [ -d .next ] && OUT="$OUT .next"
          OUT="$(echo $OUT | xargs)"
          echo "paths=$OUT" >> $GITHUB_OUTPUT
          echo "Detected: $OUT"

      - name: Upload Artifact - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build-${{ github.sha }}
          path: |
            frontend/${{ steps.out.outputs.paths }}
          if-no-files-found: error
          retention-days: 14
```

> 고민 내용

## 의존성 취약점 검사(npm audit) 처리 방식
### 선택지 비교

| 옵션 | 설정 예시 | PR 차단 여부 | 장점 | 단점 | 추천 상황 |
|---|---|---:|---|---|---|
| Warn-only | `npm audit --audit-level=high \|\| true` | ❌ | 개발 흐름 유지, 취약점은 로그로 인지 | 취약점이 있어도 머지 가능 | 초기/소규모 팀, 의존성 변경이 잦은 FE |
| Always fail | `npm audit --audit-level=high` | ✅ | 취약점 기준을 강하게 강제 | transitive 취약점으로 PR이 자주 막힘 | 규제/보안 기준 엄격, 운영 정책 강함 |
| Main only fail | main push에서만 fail | 조건부 | PR 흐름 유지 + 운영 반영 전 차단 | 구성 복잡도 증가 | CI/CD 성숙 단계 |

### 이번 결정
- PR 단계 생산성을 우선하여 **Warn-only** 채택  
  - `npm audit --audit-level=high || true`

-> 취약점은 항상 보이되, PR을 과도하게 막지 않도록 설계했다.  
(향후 운영/배포 파이프라인이 정착되면 main/CD 단계에서 fail로 강화 가능)

#### 6.3.3 ai-ci.yml (FastAPI / Python, 무거운 모델 분리)

```yaml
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
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: ai-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  verify:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ai

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: |
            ai/requirements.txt
            ai/requirements-dev.txt

      - name: Install deps
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          if [ -f requirements-dev.txt ]; then pip install -r requirements-dev.txt; fi
          pip install ruff build

      - name: Lint (ruff)
        run: ruff check .

      - name: Tests (pytest, if present)
        run: |
          if python -c "import importlib.util; import sys; sys.exit(0 if importlib.util.find_spec('pytest') else 1)"; then
            pytest -q
          else
            echo "pytest not installed. Skipping tests."
          fi

      # 초기엔 깨짐 방지 위해 warn-only로 했음
      - name: Dependency Audit (pip-audit, warn-only)
        run: |
          pip install pip-audit
          pip-audit -l || true

      - name: Build (wheel/sdist) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          python -m build
          ls -al dist

      - name: Upload Artifact (dist) - main only
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: ai-dist-${{ github.sha }}
          path: ai/dist/*
          if-no-files-found: error
          retention-days: 14
```

## 7. 기술 스택별 CI 실행 전략

codoc 프로젝트는 **Frontend(SPA) + Backend(JVM) + AI(Python)** 로 구성된 다중 스택 구조를 가진다.  
각 스택의 빌드 비용·의존성 특성·검증 목적이 다르기 때문에, **단일 파이프라인이 아닌 스택별 분리 전략**을 채택한다.

> 공통 원칙  
> - PR 단계: **빠른 실패(Fail Fast)** + **병합 차단(Required Checks)**  
> - main 단계: **릴리즈 기준 산출물(artifact) 생성/보관**  
> - 모델/대형 바이너리/가중치는 CI에서 제외(원칙), 별도 파이프라인로 분리(향후)

---

### 7.1 Backend

#### 7.1.1 목표
- PR 단계에서 **컴파일/테스트/정적 분석**을 강제하여 회귀를 차단한다.
- `main`에서만 JAR를 보관하여 **롤백/이력 관리**를 가능하게 한다.

#### 7.1.2 기본 실행 단계

| 단계 | 명령/도구(예시) | 목적 | PR 적용 | main 적용 |
|---|---|---|---:|---:|
| Build | `./gradlew clean build` | 빌드 가능 여부 검증 | ✅ | ✅ |
| Unit Test | `./gradlew test` | 회귀 차단 | ✅ | ✅ |
| Static(코드 품질) | `./gradlew check` | 스타일/잠재 버그 탐지 | ✅ | ✅ |
| Dependency Audit | OWASP Dependency-Check | 의존성 취약점 탐지 | ✅ | ✅ |

> ./gradlew clean build -> 이전 빌드 결과 다 삭제하고 처음부터 다시 컴파일 + 패키징 해서 숨겨진 파일/캐시 때문에 성공하는 경우를 방지 <br>
> ./gradlew test -> 모든 단위 테스트 실행(회귀 차단)<br>
> ./gradlew check -> 지금은 에러가 아니지만 나중에 버그 날 수 있는 코드를 탐지 <br>
> Dependency-Check -> 코드 말고 의존성 자체가 위험한지 확인 <br>

#### 7.1.3 정적 분석/보안 점검 설계(초기 → 확장)
- **초기(필수)**: `check`(Checkstyle/SpotBugs 포함)
- **확장**: OWASP Dependency-Check, SonarCloud(품질 게이트/커버리지)

> 실패 기준(초기 권장)  
> - 코드 규칙 위반: 실패  
> - 취약점 스캔: **High/Critical 위주 차단**, Medium/Low는 백로그 관리

#### 7.1.4 산출물(artifact) 정책

| 항목 | 정책 |
|---|---|
| 업로드 브랜치 | `main`에서만 |
| 대상 파일 | `build/libs/*.jar` |
| 보관 기간 | 14일 |
| 이유 | PR 아티팩트 난립 방지 + 롤백 최소 보관 |

---

### 7.2 Frontend

#### 7.2.1 목표
- PR 단계에서 **lint/format/보안/audit + 빌드 검증**으로 품질 기준을 고정한다.
- `main`에서만 빌드 산출물을 보관하여 배포 기준점을 만든다.

#### 7.2.2 기본 실행 단계

| 단계 | 명령/도구(예시) | 목적 | PR 적용 | main 적용 |
|---|---|---|---:|---:|
| Install | `npm ci` | 환경 재현성 | ✅ | ✅ |
| Lint | `npm run lint` | 코드 오류/스타일 | ✅ | ✅ |
| Format Check | `npm run format:check` | 포맷 통일 | ✅ | ✅ |
| Dependency Audit | `npm audit --audit-level=high` | 취약점 차단 | ✅ | ✅ |
| Test(선택) | `npm test --if-present` | 회귀 차단 | ✅ | ✅ |
| Build | `npm run build` | 배포 가능성 검증 | ✅ | ✅ |

#### 7.2.3 “정적 분석 확장” 범위

| 범주 | 예시 | CI에서의 의미 |
|---|---|---|
| 스타일/규칙 | ESLint | 리뷰 전 자동 차단 |
| 포맷 | Prettier | 코드 일관성 강제 |
| 의존성/보안 | npm audit | 취약점(High+) 유입 차단 |
| 타입(선택) | TypeScript typecheck | 런타임 오류 예방 |

> 실패 기준 권장  
> - Format/Lint: 실패 시 PR 차단  
> - Audit: High 이상 실패(초기 기준)  
> - 타입체크: 초기에는 완화 가능, 점진 강화

#### 7.2.4 산출물(artifact) 정책

| 항목 | 정책 |
|---|---|
| 업로드 브랜치 | `main`에서만 |
| 대상 | `build/`, `dist/`, `.next/` 등 |
| 보관 기간 | 7일 |
| 이유 | 재생성 용이 + 저장량 통제 |

---

### 7.3 AI Service (FastAPI / Python)

#### 7.3.1 목표
- PR 단계에서 **경량 검증(lint/test/audit)** 중심으로 신뢰성을 확보한다.
- 모델/가중치/대형 프레임워크로 인한 CI 폭발(시간/용량)을 방지한다.

#### 7.3.2 기본 실행 단계

| 단계 | 명령/도구(예시) | 목적 | PR 적용 | main 적용 |
|---|---|---|---:|---:|
| Install | `pip install -r requirements.txt` | 환경 구성 | ✅ | ✅ |
| Lint | `ruff check .` | 코드 규칙 | ✅ | ✅ |
| Format Check | `ruff format --check .` | 포맷 통일 | ✅ | ✅ |
| Dependency Audit | `pip-audit` | 취약점 탐지 | ✅ | ✅ |
| Test | `pytest -q` | 회귀 차단 | ✅ | ✅ |
| Package Build | `python -m build` | 패키징 | ❌ | ✅ |

#### 7.3.3 Python CI 유의사항(중요)
1) **모델/가중치/대형 바이너리 CI 제외(원칙)**  
   - `.pt`, `.bin`, `.safetensors` 등은 레포/CI에 포함하지 않는다.  
   - 필요 시 외부 스토리지(S3, LFS) 또는 런타임 다운로드로 분리한다.
2) **PyTorch/TensorFlow 사용 시 러너 부담 관리**  
   - 설치/빌드가 길어질 수 있으므로 의존성 최소화, 캐시 활용, PR 단계에서는 단위 테스트 위주로 제한한다.
3) **Import/Startup 최소 검증 권장**  
   - 예: `python -c "from app.main import app"` 로 기본 기동 여부 확인.

#### 7.3.4 산출물(artifact) 정책

| 항목 | 정책 |
|---|---|
| 업로드 브랜치 | `main`에서만 |
| 대상 | `dist/*.whl` |
| 보관 기간 | 7일 |
| 이유 | 모델 제외 전제 하 최소 보관 |

---

## 8. 정적 분석(Static Analysis) 및 품질 정책

> Lint: 코드 규칙, Format: 포맷 규칙, Dependency Audit: 취약 라이브러리 검사

### 8.1 정적 분석 구성

| 스택 | 범주 | 도구/명령 | 실패 기준 |
|---|---|---|---|
| FE | Lint | `npm run lint` | 실패 |
| FE | Format | `npm run format:check` | 실패 |
| FE | Dependency | `npm audit --audit-level=high` | High 이상 |
| BE | Static | `./gradlew check` | 실패 |
| BE | Dependency | Dependency-Check | High/Critical |
| AI | Lint | `ruff check .` | 실패 |
| AI | Format | `ruff format --check .` | 실패 |
| AI | Dependency | `pip-audit` | High 위주 |

### 8.2 SonarCloud 연계(단계적 도입)
- 초기: 가시화 중심(리포트)  
- 안정화 후: Quality Gate 강화

### 8.3 오탐(False Positive) 대응

| 항목 | 정책 |
|---|---|
| 실패 기준 | 초기에는 Critical/High 중심 |
| Medium/Low | 백로그 관리 |
| 예외 처리 | 근거 남기고 Allowlist |
| 규칙 변경 | 이슈/PR 기록 후 적용 |

---

## 9. 빌드 성능 최적화 전략

### 9.1 병렬 실행 구조
- 서비스 단위 워크플로우 분리(FE/BE/AI)
- `paths`로 변경 영역만 실행

### 9.2 의존성 캐싱 전략

| 스택 | 캐시 대상 | 방식 | 효과 |
|---|---|---|---|
| BE | `~/.gradle` | setup-java/gradle cache | 빌드 단축 |
| FE | `~/.npm` | setup-node cache | 설치 단축 |
| AI | `~/.cache/pip` | setup-python cache | 설치 단축 |

### 9.3 실행 시간 개선 우선순위
1) `paths` 필터  
2) PR/MAIN 차등 검증  
3) AI 무거운 작업 분리

---

## 10. 아티팩트 및 결과물 관리 전략

### 10.1 저장 원칙
- `main`에서만 업로드
- PR/feature 단계는 업로드하지 않음(원칙)
- 실패 리포트는 필요 시에만 저장

### 10.2 보관 정책
> 아티팩트(Artifact) 보관 정책 — GitHub Actions 기준 설계

GitHub Actions에서는 아티팩트가 저장 용량을 차지하고,
업로드/다운로드 과정이 CI 실행 시간(minutes)에 영향을 준다.
또한 아티팩트는 개수 제한은 없지만 총 저장 용량(500MB)에는 제한이 있으며,
보관 기간을 별도로 설정하지 않으면 자동으로 정리되지 않는다.

따라서 본 프로젝트는 GitHub Actions의 이러한 특성을 고려하여,
**아티팩트를 “배포/롤백을 위한 최소한의 결과물”로만 제한적으로 보관하는 정책**을 채택한다.

---

### 설계 원칙

1. **속도 저하 방지**
   - 아티팩트 업로드는 네트워크 I/O를 동반하므로 CI 실행 시간이 늘어날 수 있다.
   - 성능 최적화는 cache로 처리하고, artifact는 결과물 보관에만 사용한다.

2. **저장 용량 관리**
   - 아티팩트는 누적될수록 저장 용량을 지속적으로 소모한다.
   - 보관 기간을 명시적으로 제한하여 용량 초과 및 비용 이슈를 예방한다.

3. **역할 분리(캐시 vs 아티팩트)**
   - Cache: 의존성/중간 산출물 → CI 속도 개선
   - Artifact: 빌드 결과물 → 배포 기준점, 롤백, 이력 관리

4. **운영 단순화**
   - PR 단계에서는 산출물을 남기지 않고,
   - `main` 기준 결과물만 보관하여 “배포 가능한 상태”를 명확히 한다.

---

### 결론

> **GitHub Actions의 저장/실행 정책을 고려하여,  
> 아티팩트는 “배포 기준점과 롤백”에만 최소로 보관하고,  
> 성능 최적화는 캐시로 분리한다.**

---

### 보관 정책

| 대상 | 브랜치 | 기간 | 이유 |
|---|---|---:|---|
| Backend JAR | main | 14일 | 롤백 대비 |
| Frontend 빌드 | main | 7일 | 재생성 용이 |
| AI wheel | main | 7일 | 최소 보관(모델 제외 전제) |
| 테스트/리포트 | 실패 시 | 3일 | 디버깅 목적 |


### 왜 스택별(Backend/Frontend/AI) 보관 기간이 다른가?

- **Backend**: 운영 장애 시 즉시 롤백 가치가 가장 커서 더 길게 보관  
- **Frontend/AI**: 외부 의존이 거의 없고 재생성이 비교적 쉬워 짧게 보관하여 저장/시간 누수를 최소화

### 왜 하필 14일인가?

- **개발 사이클이 2주(V1)**이므로, **한 스프린트 전체를 커버하는 최소 롤백 기간**으로 14일을 선택했다.

### 참고
- GitHub Actions 아티팩트는 **개수 제한은 없지만 총 저장 용량에는 제한**이 있다.
- **자동 정리되지 않으므로** `retention-days`로 보관 기간을 명시한다.

---

### 10.3 이력 관리
- main 기준 “배포 가능 상태” 아티팩트 유지
- 태그 전략은 CD 단계에서 확장

---

## 11. CI 결과 활용 및 운영 자동화

### 11.1 시각화
- `main` CI Badge 노출

### 11.2 실패 알림
- PR 작성자 1차 책임
- Required Checks 실패 시 병합 금지
- Discord/Slack 연동(선택)

### 11.3 PR 코멘트 자동화
- 초기: 로그 확인
- 추후: 실패 요약 자동화

---

## 12. GitHub Actions 운영 이슈 및 대응

### 12.1 퍼블릭/프라이빗 고려
- 현재 퍼블릭 기준
- 프라이빗 전환 대비: `paths/캐시/분리`로 비용 통제

### 12.2 장시간 실행 우회
- 캐시
- 워크플로우 분리
- AI 무거운 작업 분리
- 필요 시 self-hosted runner

---

## 13. GitHub 설정 및 운영 가이드

### 13.1 Branch Protection
- `develop`, `main` 보호
- 직접 push 금지, PR 기반 병합

### 13.2 Required Checks
- `backend-ci`
- `frontend-ci`
- `ai-ci`

### 13.3 운영 유의사항
- CI 실패 상태 병합 금지
- 보안/정적 분석 임계값 변경 시 근거 기록
- 런타임/락파일 버전 통일

---

## 14. CI 파이프라인 전체 흐름

1) `feature/*` 개발  
2) `develop` 대상 PR  
3) CI 자동 실행(`paths` 기반)  
4) 실패 시 병합 차단  
5) 성공 시 `develop` 병합  
6) `develop → main` PR  
7) `main` 병합 시 릴리즈 검증 + 아티팩트 업로드  
8) (향후) CD 연계

---

## 15. CI 파이프라인 전체 흐름도
```mermaid
flowchart TB
    %% Trigger (Event-based)
    TRIGGER["[ Trigger (Event) ]<br/>✔ pull_request → (to develop / main)<br/>✔ push → (main only)<br/><br/>✔ paths 기반 실행 → 변경된 서비스만 CI 실행<br/>✔ Required Checks 실패 시 병합 불가"]

    %% PR Stage
    PR_STAGE["[ PR 단계 : 사전 검증(품질 게이트) ]<br/>목적: Fail Fast + 병합 차단"]

    subgraph PR_VERIFY["PR 검증 (서비스별 병렬 실행)"]
        BE_PR["Backend (Java21)<br/>- Build<br/>- Unit Test<br/>- Static Check"]
        FE_PR["Frontend (Node)<br/>- npm ci<br/>- Lint<br/>- Format Check<br/>- Audit (High+)<br/>- Test (Optional)<br/>- Build"]
        AI_PR["AI (Python)<br/>- pip install<br/>- ruff check<br/>- ruff format<br/>- Dependency Audit<br/>- Test<br/>- Import Check"]
    end

    FAIL_PR["❌ CI 실패(PR)<br/>→ 병합 차단"]
    PASS_PR["✅ CI 성공(PR)<br/>→ 병합 가능"]

    %% Develop Stage (merge target)
    DEV_MERGE["PR Merge → develop<br/>(통합 브랜치)"]
    DEV_STAGE["[ develop 단계 : 통합 안정화 ]<br/>- 통합 테스트(필요 시)<br/>- 보안 스캔 확장(선택)<br/>- 성능/리그레션 검증(선택)"]
    DEV_OK["develop 기준 안정화 완료<br/>→ main 릴리즈 PR 생성"]

    %% Main Stage
    MAIN_PR["PR → main<br/>(릴리즈 승인 지점)"]
    MAIN_PUSH["Merge 완료 → main push 발생<br/>(릴리즈 기준 산출물 생성)"]
    MAIN_STAGE["[ main 단계 : 릴리즈 기준 검증 + 아티팩트 ]"]

    subgraph MAIN_VERIFY["릴리즈 검증 (main)"]
        BE_MAIN["Backend<br/>- Build/Test<br/>- Static Check<br/>- Artifact (JAR)<br/>(14일 보관)"]
        FE_MAIN["Frontend<br/>- Lint/Format<br/>- Audit/Test<br/>- Build<br/>- Artifact<br/>(7일 보관)"]
        AI_MAIN["AI<br/>- Lint/Format<br/>- Audit/Test<br/>- Package (선택)<br/>- Artifact<br/>(7일 보관)"]
    end

    FAIL_MAIN["❌ CI 실패(main)<br/>→ 릴리즈 중단"]
    PASS_MAIN["✅ CI 성공(main)<br/>→ 배포 준비 완료"]

    AI_NOTE["※ AI 모델/가중치/GPU 작업은 CI에서 제외<br/>→ 외부 스토리지 / 별도 파이프라인로 분리"]

    FINAL["배포 준비 완료<br/>- main 기준 artifact 확보<br/>- 장애 시: 직전 artifact로 롤백 가능"]

    %% Notifications (Optional)
    NOTI_NOTE["[ 알림(선택) ]<br/>- GitHub 기본 알림(메일/앱)<br/>- Discord/Slack 연동"]
    NOTI_FAIL["🔔 실패 알림<br/>PR 작성자/팀 채널로 통지"]
    NOTI_OK["🔔 성공 알림<br/>릴리즈/검증 성공 통지"]

    %% Flow
    TRIGGER --> PR_STAGE
    PR_STAGE --> PR_VERIFY

    PR_VERIFY --> FAIL_PR
    PR_VERIFY --> PASS_PR

    PASS_PR --> DEV_MERGE
    DEV_MERGE --> DEV_STAGE
    DEV_STAGE --> DEV_OK

    DEV_OK --> MAIN_PR
    MAIN_PR --> MAIN_PUSH
    MAIN_PUSH --> MAIN_STAGE
    MAIN_STAGE --> MAIN_VERIFY

    MAIN_VERIFY --> FAIL_MAIN
    MAIN_VERIFY --> PASS_MAIN

    PASS_MAIN --> AI_NOTE
    AI_NOTE --> FINAL

    %% Optional notification wiring
    FAIL_PR --> NOTI_NOTE --> NOTI_FAIL
    FAIL_MAIN --> NOTI_NOTE --> NOTI_FAIL
    FINAL --> NOTI_NOTE --> NOTI_OK
```

## 16. CI의 한계와 향후 확장 계획

### 16.1 현황 및 문제 정의

현재 프로젝트는 CI(빌드/테스트) 자동화는 완료되었으나,

**배포는 여전히 수동 스크트에 의존**하고 있다.

이로 인해 CI만으로는 해결할 수 없는 다음과 같은 구조적 문제가 발생하고 있다.

### 운영 상의 병목

- **피드백 지연**  
  2주 MVP 특성상 빠른 기능 검증과 피드백이 필수적이지만,  
  수동 배포는 개발 서버 반영을 지연시켜 팀의 피드백 루프를 방해한다.

- **비효율적인 리소스 점유**  
  현재 배포 스크립트는 모듈별로 최소 2분~최대 5분이 소요되며,  
  배포 시 개발자가 과정을 직접 모니터링해야 해 업무 집중도가 저하된다.

- **협업 비동기화**  
  팀원들의 작업 시간대가 다른 상황에서 특정 인원이 배포를 전담하거나 수동으로 관리해야 하는 구조는  
  업무 공백과 배포 누락 가능성을 증가시킨다.

### 16.2 CI의 구조적 한계

1. **배포 자동화 부재**  
   - CI는 검증과 아티팩트 생성까지 담당하지만,  
   - 운영 서버 반영(배포)은 사람이 수행하므로 **휴먼 에러, 배포 누락, 야간 대응 부담**이 남는다.

2. **운영 환경 재현의 한계**  
   - GitHub Actions Runner는 운영 환경과 100% 동일한 네트워크, 환경변수, Nginx 라우팅을 완전하게 재현하기 어렵다.  
   - 따라서 **“CI 통과 = 운영 정상”을 보장할 수 없으며**, 실제 장애는 주로 **환경·설정·기동·라우팅** 영역에서 발생한다.

3. **Big Bang 단일 EC2 구조의 리스크**  
   - Nginx / Frontend / Backend / DB / AI가 하나의 인스턴스에 공존하는 구조에서는,  
   - 배포나 재기동이 곧바로 서비스 전체 영향으로 이어진다.

---

## 16.2 향후 확장 계획

### CD(지속적 배포) 구축

- **즉각적인 가시성 확보**  
  dev/develop 브랜치 기준 CI 통과 시 개발 서버에 자동 반영되도록 구성하면,  
  팀원 모두가 최신 기능을 즉시 확인할 수 있다.

- **배포 프로세스 추상화**  
  2~5분 소요되는 배포 작업을 자동화 영역으로 넘김으로써,  
  개발자는 `push` 이후 배포 과정에 개입하지 않고 다음 작업에 집중할 수 있다.

- **휴먼 에러 구조적 차단**  
  수동 동기화 과정에서 발생하는 설정 오류, 파일 누락, 순서 실수 등을  
  **자동화된 배포 파이프라인으로 원천 차단**할 수 있다.

---