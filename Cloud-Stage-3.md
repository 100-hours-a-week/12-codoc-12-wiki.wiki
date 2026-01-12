# 3단계: CD(지속적 배포) 파이프라인 구축 설계

---

## 1. CD 도입 개요

### 1.1 CD 도입 배경

Codoc(코독) 서비스는 모바일 기반 코딩테스트 학습 플랫폼으로,  
사용자가 **문제 풀이 / AI 챗봇 보조 / 퀴즈** 기능을 이용하는 동안 서비스 중단이 발생하면 학습 몰입도가 저하될 수 있다.

다만 **V1(MVP) 단계는 “무중단 운영”보다 “핵심 기능 흐름 검증”을 우선**하는 단계로, 다음과 같은 특징을 가진다.

- 단일 EC2 인스턴스 기반 운영
- 소규모 사용자 및 제한된 트래픽
- 기능 범위 최소화
- 빠른 반복 배포와 기능 검증이 핵심 목표

따라서 **Blue-Green, Canary 등 무중단 배포 전략은 운영 복잡도 및 인프라 비용 대비 실효성이 낮은 과설계**로 판단하였다.  
이에 따라 V1 단계에서는 구조가 단순하고 구현 난이도가 낮은 **In-Place(Big-Bang) 배포 방식**을 채택하고,  
배포 자동화(CD)를 통해 **배포 신뢰성과 반복 속도**를 확보하고자 한다.

---

### 1.2 기대 효과

- CI 산출물 기반 자동 배포로 수작업 배포 제거
- 배포 절차 표준화로 휴먼 에러 감소
- 빠른 기능 반영으로 피드백 루프 단축
- 무중단이 아닌 대신 구현 단순성·운영 안정성 확보

---

## 2. CD 도구 선택 및 도입 필요성

### 2.1 CD 도구 선정 기준

현 시점에서 CD 도구 선정 시 다음 기준을 우선 고려하였다.

**필수 요구사항**
- Cloud 기반으로 별도 서버 운영이 필요 없을 것
- GitHub와 연동 가능할 것
- EC2 기반 애플리케이션 배포를 지원할 것
- 무료 또는 소규모 서비스 기준 저비용으로 운영 가능할 것

**선택 요구사항**
- AWS 환경과의 친화성
- 향후 컨테이너 기반 배포로 확장 가능성
- 배포 결과 알림 자동화 가능

> ※ 현재는 Docker/Kubernetes 기반 배포를 사용하지 않으므로 이를 전제로 한 도구는 우선순위에서 제외하였다.

---

### 2.2 후보 도구 비교

#### 2.2.1 CD 도구 비교

| 도구 | 장점 | 단점(현실적 리스크) | 비용 구조(Private/설치형) | 예상 비용(월) |
|---|---|---|---|---:|
| GitHub Actions | GitHub 완전 통합, CI 연계 쉬움, 설정 단순, SaaS형 | 복잡한 승인 절차 구현 어려움, 배포 이력 가독성 저하, GitHub 장애 시 배포 불가 | 2,000분 무료, 초과 시 $0.008/분 | 0원(초기) |
| Jenkins | 자유도 매우 높음 | 운영 공수 과다, 서버 운영 필수 | SW 무료(인프라 비용 발생) | 4~6만원+ |
| AWS CodeDeploy | AWS 환경 최적화, Blue-Green 및 자동 롤백 강력 지원 | 설정 러닝커브, AWS 종속성, 빌드 기능 부재 | 배포 1회당 $0.02 | 1~2천원 미만 |
| CircleCI | 병렬 처리 강점, UI/UX 직관 | 무료 소진 시 비용 급증, 설정 파편화 시 디버깅 어려움 | 6,000분 무료 이후 과금 | 1.5만원+ |
| Travis CI | 설정 간단, 오픈소스 친화 | 상용 지원 부실, 생태계 위축, 확장성 한계 | 유료 중심 | 9만원+ |
| Argo CD | GitOps 표준, K8s 상태 동기화/가시성 우수 | Kubernetes 필수, VM(EC2) 배포 불가, 초기 구축 난이도 높음 | SW 무료(클러스터 비용 필수) | 10만원+ |

#### 2.2.2 인스턴스 접근 도구 비교

| 구분 | SSM (Systems Manager) | IAM 기반 전송(S3/CodeDeploy) | SSH Action (appleboy 등) | Self-hosted Runner |
|---|---|---|---|---|
| 작동 원리 | EC2 에이전트가 AWS 명령 수행 | S3 업로드 후 CodeDeploy 에이전트 호출 | GitHub Runner → EC2로 SSH 접속 | EC2 내부 Runner가 GitHub에서 작업 수신 |
| 보안성 | 높음(인바운드 포트 폐쇄, IAM 제어) | 높음(IAM 기반, AWS 내부 통신) | 보통/낮음(22번 포트 개방 필요) | 최고(인바운드 완전 차단 가능) |
| 설정 난이도 | 보통(IAM Role 및 에이전트 확인) | 보통/높음(AppSpec 등 단계 많음) | 낮음(IP 허용 및 Key 등록) | 낮음(설치 및 토큰 등록) |
| 주요 특징 | 중앙 통제형/감사 로그 | 배포 이력/자동 롤백 강점 | 구축이 빠르나 보안 이슈 관리 필요 | 러너 자원/권한을 유연히 활용 |
| 비용 | 무료(기본 기능) | 무료/유료(배포당 비용 등) | 무료(Actions 시간 차감) | 무료(인프라 비용 별도) |

---

### 2.3 최종 도구 선정

**선정 도구: GitHub Actions + SSH(SCP) 기반 배포**

**선정 근거**
- 기존 CI 파이프라인과 자연스럽게 연계 가능
- 별도 인프라(Jenkins 등) 구축 불필요
- EC2 서버에 직접 산출물을 전송하여 즉시 배포 가능
- MVP 기간(2주) 동안 비용 부담 없이 운영 가능

결론적으로, **빠른 구축·낮은 비용·운영 단순성** 측면에서 GitHub Actions + SSH 방식이 V1 단계에 가장 현실적인 선택이다.

---

## 3. 배포 전략 선택

### 3.1 배포 전략 후보 비교

| 전략 | 특징 | 장점 | 단점 | 채택 |
|---|---|---|---|:--:|
| Recreate (In-Place / Big-Bang) | 기존 종료 후 신규 실행 | 구조 단순, 구현 용이 | 배포 시 다운타임 발생 | ⭕ |
| Blue-Green | 신규 환경 준비 후 전환 | 무중단, 롤백 용이 | 포트/리소스 이중화 필요 | ❌ |
| Canary | 일부 트래픽만 신규 전달 | 안정성 높음 | 트래픽 제어 구조 필요 | ❌ |
| Rolling | 순차 배포 | 클러스터 환경 적합 | 단일 인스턴스 불가 | ❌ |

---

### 3.2 In-Place(Big-Bang) 배포 전략 채택 근거

본 서비스의 V1 환경은 다음과 같은 제약을 가진다.

1) **단일 EC2 인스턴스 구조**  
- Rolling/Canary는 다중 인스턴스 또는 오케스트레이션 환경을 전제로 하므로 구조적으로 적용이 어렵다.

2) **무중단 요구 수준이 낮음**  
- MVP 단계의 목적은 “완성도 높은 서비스 제공”이 아니라 **기능 흐름 검증과 사용자 반응 수집**이므로  
  수 분 이내의 일시적 다운타임은 허용 가능하다.

3) **운영 단순성 우선**  
- Blue-Green은 포트 관리, 리소스 이중화, 헬스체크 로직 등으로 운영 복잡도가 급격히 증가한다.  
- V1 단계에서는 비용 대비 효과가 낮다고 판단하였다.

따라서 본 프로젝트는 **In-Place(Big-Bang) 방식으로 배포를 단순화**하고,  
CI 산출물을 기반으로 서버에 직접 반영하는 자동 CD 구조를 채택한다.

### 3.3 Continuous Delivery 선택 배경

> 운영 배포를 완전 자동화(Continuous Deployment)하지 않고,  
> **dev 환경에서 충분한 통합 검증 이후 main 브랜치 병합 및 수동 승인(workflow_dispatch)을 통해 운영 배포를 수행**하도록 설계하였다.

이러한 선택의 이유는 다음과 같다.

#### 1. 서비스 단계 특성 (V1 / MVP)

Codoc 서비스는 현재 초기 MVP 단계로, 기능 완성도와 안정성보다  
**핵심 사용자 플로우 검증**과 **빠른 개선**이 중요한 단계이다.  

이 과정에서 운영 환경 배포는 개발자가 직접 한 번 더 검증하고 통제하는 구조가 적합하다.  
따라서 모든 변경 사항을 자동으로 운영에 반영하기보다는,  
검증 이후 명시적인 승인 절차를 거쳐 배포하는 방식이 서비스 성숙도에 부합한다.

#### 2. 단일 EC2 기반 인프라 구조

본 프로젝트는 **단일 EC2 인스턴스 기반 인프라**에서 운영된다.  
이 구조에서는 배포 실패가 곧바로 서비스 중단으로 이어질 수 있으며,  
롤링 배포나 트래픽 분산을 통한 무중단 대응이 구조적으로 어렵다.

따라서 모든 커밋이 자동으로 운영 환경에 반영되는 Continuous Deployment는 리스크가 크며,  
운영 배포 전 **사람의 판단이 개입되는 Continuous Delivery 방식**이 보다 안전한 선택이다.


#### 3. 실수 방지 및 책임 명확화

main 브랜치 병합을 운영 배포 승인으로 간주함으로써  
다음과 같은 운영 원칙을 구조적으로 보장한다.

- “누가, 언제, 어떤 변경을 운영에 반영했는지”에 대한 **책임 주체 명확화**
- 리뷰 및 검증되지 않은 변경 사항의 **운영 반영 차단**
- 실수 또는 실험성 코드의 **비의도적 배포 방지**

이는 MVP 단계에서 안정적인 운영 품질을 유지하기 위한 핵심 안전장치로 작동한다.

## 4. CD 파이프라인 설계 및 명세

### 4.1 CD 파이프라인 다이어그램

```mermaid
flowchart TB
  START["Trigger<br/>main 배포(자동/수동)"] --> CD["CD (GitHub Actions)"]

  subgraph CD["CD (GitHub Actions)"]
    FE["FE CD<br/>Artifact ↓ → SCP → SSH"]
    BE["BE CD<br/>Artifact ↓ → SCP → SSH"]
    AI["AI CD<br/>Artifact ↓ → SCP → SSH"]
  end

  FE --> FE_S["FE Deploy Script<br/>(In-Place)"]
  BE --> BE_S["BE Deploy Script<br/>(In-Place)"]
  AI --> AI_S["AI Deploy Script<br/>(In-Place)"]

  FE_S --> FE_H{"FE Health"}
  BE_S --> BE_H{"BE Health"}
  AI_S --> AI_H{"AI Health"}

  FE_H -->|Fail| FE_R["FE Rollback"]
  BE_H -->|Fail| BE_R["BE Rollback"]
  AI_H -->|Fail| AI_R["AI Rollback"]

  FE_H -->|Pass| NOTI["Notify (Discord)"]
  BE_H -->|Pass| NOTI
  AI_H -->|Pass| NOTI

  FE_R --> NOTI
  BE_R --> NOTI
  AI_R --> NOTI

  NOTI --> END["Done"]
```

### 배포 방식 요약
본 프로젝트의 CD는 **Artifact 기반(SCP 전송) + 서버 배포 스크립트 실행**을 핵심으로 한다.

- **CI에서 검증된 산출물(Artifact)을 생성**
- **CD에서 Artifact를 다운로드**
- **SCP로 서버에 전송**
- **SSH로 서버 배포 스크립트를 실행하여 In-Place(Big-Bang) 배포 수행**
- **백업/롤백은 서버에 누적 저장**(jar / 정적파일 / wheel)하여 직전 버전으로 즉시 복구 가능

### 배포 결과 Discord 알림 예시
[BE 배포 알림] <br>
상태: 성공 <br>
브랜치: develop <br>
담당자: twelve <br>
로그 확인: (로그 링크)

---

### 4.2 전체 흐름

1. 개발자가 `dev` 또는 `main` 브랜치에 코드 푸시  
2. GitHub Actions CI 실행(빌드·테스트·정적 분석)  
3. CI 성공 시 산출물(Artifact) 생성  
4. GitHub Actions가 SSH(SCP)로 EC2 서버에 산출물 전송  
5. 서버 내 배포 스크립트 실행  
6. **In-Place 방식으로 프로세스 교체**
   - 기존 종료 → 신규 기동 **또는**
   - 신규 기동 → 확인 → 기존 종료 (서비스별로 선택)
7. 배포 결과 Discord 알림 전송

---

## 5. In-Place 배포 방식 구조

### 5.1 기본 배포 방식

- 신규 버전 배포 시 **기존 애플리케이션 프로세스를 종료**
- CI에서 전달된 산출물을 기준으로 **신규 프로세스 기동**
- 배포 시점에 **서비스는 일시적으로 중단(다운타임 발생)**

---

### 5.2 서비스별 적용

| 서비스 | 배포 방식 | 특징 |
|---|---|---|
| Frontend | 정적 파일 교체 후 Nginx Reload | 반영 빠름, 프로세스 재기동 부담 낮음 |
| Backend(Spring) | 기존 프로세스 종료 → 신규 JAR 실행 | 배포 시 다운타임 발생 |
| AI(FastAPI) | 기존 프로세스 종료 → 신규 실행 | 모델 제외(경량 구조), 다운타임 발생 |

---

## 6. 배포 실패 대응 전략

### 6.1 기본 원칙

- 배포 실패 시 즉시 중단
- 신규 버전 기동 실패 시 **이전 버전 유지 또는 재기동**
- Discord 알림으로 배포 실패 즉시 공유

---

### 6.2 실패 상황별 대응

| 상황 | 대응 전략 |
|---|---|
| 빌드 실패 | 배포 미수행 |
| 실행 실패 | 이전 버전 재기동 |
| 기능 오류 | 이전 릴리즈 수동 재배포 |

---

## 6.3 롤백 전략 (V1 기준)
### 6.3.1 롤백 대상

- **Backend(Spring Boot)**: 직전 배포 버전의 실행 파일(JAR)로 복구
- **Frontend(정적 파일)**: 직전 배포 버전의 정적 파일 세트로 복구
- **AI(FastAPI)**: 직전 배포 버전의 코드/패키지로 복구  
  - 모델/가중치는 V1 범위에서 CI/CD 대상에서 제외

---

### 6.3.2 롤백 트리거

롤백은 다음 상황에서 수행한다.

1) **배포 직후 기동 실패**
- 프로세스가 실행되지 않음 / 즉시 종료됨

2) **헬스체크 실패**
- 배포 후 `/health` 또는 핵심 엔드포인트가 정상 응답하지 않음

3) **치명 기능 오류 발견**
- 로그인, 문제 상세, 챗봇 호출 등 **핵심 사용자 플로우가 깨짐**

---

### 6.3.3 롤백 절차

1) **이전 배포본 확보**
- 서버에 저장된 직전 산출물(Backend JAR / FE 정적 파일 / AI 패키지)을 “이전 버전”으로 간주한다.
- 서버 backups/에 누적된 가장 최근 백업본을 직전 버전으로 간주한다.

2) **서비스별 복구 수행**
- Frontend: 이전 정적 파일 세트로 교체 → Nginx reload
- Backend: 현재 프로세스 종료 → 이전 JAR 실행
- AI: 현재 프로세스 종료 → 이전 코드/패키지로 실행

3) **복구 검증**
- `/health` 확인
- 핵심 플로우(로그인/문제 상세/챗봇 호출) 최소 1회 점검

4) **알림**
- Discord에 “롤백 수행/결과”를 공유하여 팀이 동일한 상태를 인지한다.

---

## 7. 배포 스크립트 및 변수 관리

### 7.1 모듈별 배포 스크립트

#### 프론트엔드 CD 워크플로우
```yaml
name: frontend-cd

on:
  push:
    branches: [develop]   # develop 브랜치 푸시 시 자동 배포
  workflow_dispatch: {}  # 수동 실행 허용

permissions:
  contents: read         # 레포 콘텐츠 읽기 권한

concurrency:
  group: frontend-cd-${{ github.workflow }}-${{ github.ref }}  # 동일 브랜치 중복 배포 방지
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Download FE Artifact
        uses: actions/download-artifact@v4
        with:
          name: frontend-build     # CI에서 생성한 FE 빌드 산출물
          path: ./artifact         # 로컬 임시 디렉터리에 저장

      - name: Upload FE Build Folder to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.FE_HOST }}          # FE 서버 주소
          username: ${{ secrets.DEPLOY_USER }} # 배포 계정
          key: ${{ secrets.SSH_PRIVATE_KEY }}  # SSH 키
          source: "artifact/*"                 # 업로드 대상
          target: "/home/ubuntu/fe/incoming/release" # 서버 수신 경로
          strip_components: 1                  # 상위 디렉터리 제거

      - name: Execute FE Deploy Script
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.FE_HOST }}          # FE 서버 접속
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            chmod +x /home/ubuntu/fe/deploy.sh  # 배포 스크립트 실행 권한 부여
            bash /home/ubuntu/fe/deploy.sh      # 배포 스크립트 실행

      - name: Notify Discord
        if: always()                            # 성공/실패 무관 알림
        run: |
          STATUS="${{ job.status == 'success' && '성공' || '실패' }}"
          COLOR="${{ job.status == 'success' && '65280' || '16711680' }}"

          curl -X POST -H "Content-Type: application/json" \
          -d '{
            "embeds": [{
              "title": "FE 배포 알림",
              "description": "**상태**: '"$STATUS"'\n**브랜치**: ${{ github.ref_name }}\n**담당자**: ${{ github.actor }}",
              "color": '"$COLOR"',
              "fields": [{
                "name": "로그 확인",
                "value": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
              }]
            }]
          }' \
          ${{ secrets.DISCORD_WEBHOOK }}         # 디스코드 웹훅 전송
```

#### 백엔드 CD 워크플로우 

```yaml
name: backend-cd

on:
  push:
    branches: [dev]        # dev 브랜치 푸시 시 자동 배포
  workflow_dispatch: {}   # 수동 실행 허용

permissions:
  contents: read          # 레포 읽기 권한

concurrency:
  group: backend-cd-${{ github.workflow }}-${{ github.ref }}  # 중복 배포 방지
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Download Backend Artifact
        uses: actions/download-artifact@v4
        with:
          name: backend-jar        # CI에서 생성한 JAR
          path: ./artifact         # 임시 저장 위치

      - name: Upload JAR to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.BE_HOST }}           # BE 서버 주소
          username: ${{ secrets.DEPLOY_USER }}  # 배포 계정
          key: ${{ secrets.SSH_PRIVATE_KEY }}   # SSH 키
          source: "artifact/*.jar"              # 전송 대상 JAR
          target: "/home/ubuntu/be/incoming"    # 서버 수신 디렉터리
          strip_components: 1

      - name: Execute Backend Deploy Script
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.BE_HOST }}           # BE 서버 접속
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            chmod +x /home/ubuntu/be/deploy.sh   # 실행 권한 부여
            bash /home/ubuntu/be/deploy.sh \     # 배포 스크립트 실행
              "${{ secrets.DB_PASSWORD }}" \     # DB 비밀번호 전달
              "${{ secrets.JWT_SECRET }}"        # JWT 시크릿 전달

      - name: Notify Discord
        if: always()                             # 항상 알림
        run: |
          STATUS="${{ job.status == 'success' && '성공' || '실패' }}"
          COLOR="${{ job.status == 'success' && '65280' || '16711680' }}"

          curl -X POST -H "Content-Type: application/json" \
          -d '{
            "embeds": [{
              "title": "BE 배포 알림",
              "description": "**상태**: '"$STATUS"'\n**브랜치**: ${{ github.ref_name }}\n**담당자**: ${{ github.actor }}",
              "color": '"$COLOR"',
              "fields": [{
                "name": "로그 확인",
                "value": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
              }]
            }]
          }' \
          ${{ secrets.DISCORD_WEBHOOK }}          # 디스코드 알림 전송
```

#### AI CD 워크플로우 

```yaml
name: ai-cd

on:
  push:
    branches: [dev]        # dev 브랜치 푸시 시 자동 배포
  workflow_dispatch: {}   # 수동 실행 허용

permissions:
  contents: read          # 레포 읽기 권한

concurrency:
  group: ai-cd-${{ github.workflow }}-${{ github.ref }}  # 중복 배포 방지
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Download AI Artifact
        uses: actions/download-artifact@v4
        with:
          name: ai-wheel          # CI에서 생성한 wheel
          path: ./artifact       # 임시 저장

      - name: Upload AI Artifact to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.AI_HOST }}          # AI 서버 주소
          username: ${{ secrets.DEPLOY_USER }} # 배포 계정
          key: ${{ secrets.SSH_PRIVATE_KEY }}  # SSH 키
          source: "artifact/*.whl"             # 전송 대상 wheel
          target: "/home/ubuntu/ai/incoming"   # 서버 수신 디렉터리
          strip_components: 1

      - name: Execute AI Deploy Script
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.AI_HOST }}          # AI 서버 접속
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            chmod +x /home/ubuntu/ai/deploy.sh # 실행 권한 부여
            bash /home/ubuntu/ai/deploy.sh "${{ secrets.MODEL_API_KEY }}" # 배포 실행

      - name: Notify Discord
        if: always()                            # 항상 알림
        run: |
          STATUS="${{ job.status == 'success' && '성공' || '실패' }}"
          COLOR="${{ job.status == 'success' && '65280' || '16711680' }}"

          curl -X POST -H "Content-Type: application/json" \
          -d '{
            "embeds": [{
              "title": "AI 배포 알림",
              "description": "**상태**: '"$STATUS"'\n**브랜치**: ${{ github.ref_name }}\n**담당자**: ${{ github.actor }}",
              "color": '"$COLOR"',
              "fields": [{
                "name": "로그 확인",
                "value": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
              }]
            }]
          }' \
          ${{ secrets.DISCORD_WEBHOOK }}         # 디스코드 알림 전송
```

#### 프론트엔드 배포 스크립트

```bash
#!/bin/bash
set -euo pipefail   # 오류 발생 시 즉시 종료

BASE_DIR="/home/ubuntu/fe"
INCOMING_DIR="$BASE_DIR/incoming"          # 업로드 수신 경로
RELEASE_DIR="$INCOMING_DIR/release"        # 배포 대상 디렉터리
DEPLOY_DIR="/var/www/html"                 # 실제 서비스 경로
BACKUP_DIR="$BASE_DIR/backups"             # 백업 저장소
LOG_DIR="$BASE_DIR/logs"                   # 로그 저장소
TMP_DIR="$BASE_DIR/tmp_deploy"             # 임시 작업 디렉터리

TS="$(date +%Y%m%d_%H%M%S)"                 # 배포 타임스탬프
LOG_FILE="$LOG_DIR/deploy_${TS}.log"       # 배포 로그 파일
BACKUP_TGZ="$BACKUP_DIR/fe_${TS}.tgz"      # 백업 파일명

mkdir -p "$BACKUP_DIR" "$LOG_DIR" "$TMP_DIR"  # 디렉터리 생성
exec > >(tee -a "$LOG_FILE") 2>&1             # 로그 파일로 출력 리다이렉트

echo "[FE] Starting In-Place Deploy... ($TS)"

rollback_latest() {                          # 최근 백업으로 복구
  echo "[FE] Rolling back to latest backup..."
  LAST_BACKUP="$(ls -t "$BACKUP_DIR"/fe_*.tgz 2>/dev/null | head -n 1 || true)"
  if [ -z "$LAST_BACKUP" ]; then
    echo "[FE] Error: No backup found."
    return 1
  fi

  rm -rf "$TMP_DIR"
  mkdir -p "$TMP_DIR"
  tar -xzf "$LAST_BACKUP" -C "$TMP_DIR"     # 백업 압축 해제

  sudo rm -rf "${DEPLOY_DIR:?}/"*           # 기존 파일 제거
  sudo cp -r "$TMP_DIR"/* "$DEPLOY_DIR/"    # 백업 파일 복원
  sudo chown -R www-data:www-data "$DEPLOY_DIR" # 소유권 설정

  sudo nginx -t                             # 설정 검증
  sudo nginx -s reload                      # nginx 재시작

  echo "[FE] Rollback completed: $LAST_BACKUP"
  return 0
}

# 1) 배포 파일 존재 확인
if [ ! -d "$RELEASE_DIR" ]; then
  echo "[FE] Error: release dir not found"
  exit 1
fi

if [ -z "$(ls -A "$RELEASE_DIR" 2>/dev/null)" ]; then
  echo "[FE] Error: release dir is empty."
  exit 1
fi

# 2) 기존 배포본 백업
echo "[FE] Backing up current deploy dir..."
if [ -d "$DEPLOY_DIR" ] && [ -n "$(ls -A "$DEPLOY_DIR" 2>/dev/null)" ]; then
  sudo tar -czf "$BACKUP_TGZ" -C "$DEPLOY_DIR" .
  echo "[FE] Backup created: $BACKUP_TGZ"
else
  echo "[FE] No existing files to backup."
fi

# 3) 정적 파일 교체
echo "[FE] Replacing static files..."
sudo rm -rf "${DEPLOY_DIR:?}/"*
sudo cp -r "$RELEASE_DIR"/* "$DEPLOY_DIR/"
sudo chown -R www-data:www-data "$DEPLOY_DIR"

# 4) nginx 검증 및 재시작
echo "[FE] Reloading nginx..."
sudo nginx -t
sudo nginx -s reload

# 5) 업로드 디렉터리 정리
rm -rf "$RELEASE_DIR"
mkdir -p "$RELEASE_DIR"

echo "[FE] Deploy completed successfully."
exit 0

# 오류 발생 시 롤백 수행
trap 'echo "[FE] Deploy failed -> rollback"; rollback_latest || true' ERR
```

#### 백엔드 배포 스크립트

```bash
#!/bin/bash
set -euo pipefail

DB_PASSWORD="${1:-}"
JWT_SECRET="${2:-}"

BASE_DIR="/home/ubuntu/be"
INCOMING_DIR="$BASE_DIR/incoming"
APP_JAR="$BASE_DIR/app.jar"
BACKUP_DIR="$BASE_DIR/backups"
LOG_DIR="$BASE_DIR/logs"
PID_FILE="$BASE_DIR/app.pid"

PORT=8080
HEALTH_URL="http://localhost:${PORT}/api/health"
HEALTH_EXPECT="UP"

TS="$(date +%Y%m%d_%H%M%S)"
LOG_FILE="$LOG_DIR/deploy_${TS}.log"

mkdir -p "$BACKUP_DIR" "$LOG_DIR"

exec > >(tee -a "$LOG_FILE") 2>&1

echo "[BE] Starting In-Place Deploy... ($TS)"

# 1) 신규 JAR 확인
NEW_JAR="$(ls "$INCOMING_DIR"/*.jar 2>/dev/null | head -n 1 || true)"
if [ -z "$NEW_JAR" ]; then
  echo "[BE] Error: new jar not found in $INCOMING_DIR"
  exit 1
fi

# 2) 기존 프로세스 종료 (PID 우선)
stop_old() {
  if [ -f "$PID_FILE" ]; then
    OLD_PID="$(cat "$PID_FILE" || true)"
    if [ -n "$OLD_PID" ] && ps -p "$OLD_PID" >/dev/null 2>&1; then
      echo "[BE] Stopping old process PID=$OLD_PID"
      kill "$OLD_PID" || true
      sleep 5
    fi
  fi

  # 포트 점유 정리 (최후 수단)
  if lsof -iTCP:"$PORT" -sTCP:LISTEN >/dev/null 2>&1; then
    echo "[BE] Port $PORT still in use -> forcing release"
    fuser -k "${PORT}/tcp" || true
    sleep 2
  fi
}

# 3) 헬스체크 함수
health_check() {
  echo "[BE] Health check: $HEALTH_URL (expect contains '$HEALTH_EXPECT')"
  for i in {1..12}; do
    if curl -s "$HEALTH_URL" | grep -q "$HEALTH_EXPECT"; then
      echo "[BE] Health check OK"
      return 0
    fi
    sleep 5
  done
  echo "[BE] Health check FAILED"
  return 1
}

# 4) 백업 (기존 app.jar 있으면 누적 저장)
backup_current() {
  if [ -f "$APP_JAR" ]; then
    local BK="$BACKUP_DIR/app_${TS}.jar"
    cp "$APP_JAR" "$BK"
    echo "[BE] Backup saved: $BK"
  else
    echo "[BE] No existing app.jar to backup."
  fi
}

# 5) 신규 반영 + 실행
start_new() {
  echo "[BE] Applying new jar..."
  mv "$NEW_JAR" "$APP_JAR"
  rm -rf "$INCOMING_DIR"/*

  echo "[BE] Starting new process..."
  DB_PASSWORD="$DB_PASSWORD" JWT_SECRET="$JWT_SECRET" \
  nohup java -jar "$APP_JAR" --server.port="$PORT" > "$BASE_DIR/app.log" 2>&1 &

  NEW_PID="$!"
  echo "$NEW_PID" > "$PID_FILE"
  echo "[BE] New PID=$NEW_PID"
}

# 6) 롤백 (가장 최근 백업 1개)
rollback_latest() {
  echo "[BE] Rolling back to latest backup..."

  # 신규 프로세스 종료
  if [ -f "$PID_FILE" ]; then
    PID="$(cat "$PID_FILE" || true)"
    if [ -n "$PID" ] && ps -p "$PID" >/dev/null 2>&1; then
      echo "[BE] Killing failed new PID=$PID"
      kill "$PID" || true
      sleep 3
    fi
  fi

  LAST_BACKUP="$(ls -t "$BACKUP_DIR"/app_*.jar 2>/dev/null | head -n 1 || true)"
  if [ -z "$LAST_BACKUP" ]; then
    echo "[BE] Error: No backup jar found. Manual intervention required."
    return 1
  fi

  cp "$LAST_BACKUP" "$APP_JAR"
  echo "[BE] Restored: $LAST_BACKUP -> $APP_JAR"

  echo "[BE] Restarting with restored jar..."
  DB_PASSWORD="$DB_PASSWORD" JWT_SECRET="$JWT_SECRET" \
  nohup java -jar "$APP_JAR" --server.port="$PORT" > "$BASE_DIR/rollback.log" 2>&1 &

  ROLLBACK_PID="$!"
  echo "$ROLLBACK_PID" > "$PID_FILE"
  echo "[BE] Rollback PID=$ROLLBACK_PID"

  health_check
}

# === 실행 플로우 ===
stop_old
backup_current
start_new

if health_check; then
  echo "[BE] Deploy completed successfully."
  exit 0
else
  echo "[BE] Deploy failed -> rollback"
  if rollback_latest; then
    echo "[BE] Rollback completed successfully."
    exit 1   # 배포는 실패(롤백 성공)로 남기는 게 운영상 더 명확함
  else
    echo "[BE] Rollback failed."
    exit 1
  fi
fi
```

#### AI 배포 스크립트

```bash
#!/bin/bash
set -euo pipefail

MODEL_API_KEY="${1:-}"

BASE_DIR="/home/ubuntu/ai"
INCOMING_DIR="$BASE_DIR/incoming"
BACKUP_DIR="$BASE_DIR/backups"
LOG_DIR="$BASE_DIR/logs"
PID_FILE="$BASE_DIR/app.pid"

VENV_DIR="$BASE_DIR/venv"
PORT=8000

# 실제 AI 헬스 엔드포인트로 맞춰서 변경
HEALTH_URL="http://localhost:${PORT}/ai/health"
# 예: {"status":"UP"} 또는 "OK" 같은 기대값으로 강화 권장
HEALTH_EXPECT="OK"

TS="$(date +%Y%m%d_%H%M%S)"
LOG_FILE="$LOG_DIR/deploy_${TS}.log"

mkdir -p "$BACKUP_DIR" "$LOG_DIR"

exec > >(tee -a "$LOG_FILE") 2>&1

echo "[AI] Starting In-Place Deploy... ($TS)"

# 1) 신규 wheel 확인
NEW_WHEEL="$(ls "$INCOMING_DIR"/*.whl 2>/dev/null | head -n 1 || true)"
if [ -z "$NEW_WHEEL" ]; then
  echo "[AI] Error: new wheel not found in $INCOMING_DIR"
  exit 1
fi

# 2) 공통 함수
stop_old() {
  if [ -f "$PID_FILE" ]; then
    OLD_PID="$(cat "$PID_FILE" || true)"
    if [ -n "$OLD_PID" ] && ps -p "$OLD_PID" >/dev/null 2>&1; then
      echo "[AI] Stopping old process PID=$OLD_PID"
      kill "$OLD_PID" || true
      sleep 5
    fi
  fi

  if lsof -iTCP:"$PORT" -sTCP:LISTEN >/dev/null 2>&1; then
    echo "[AI] Port $PORT still in use -> forcing release"
    fuser -k "${PORT}/tcp" || true
    sleep 2
  fi
}

health_check() {
  echo "[AI] Health check: $HEALTH_URL (expect contains '$HEALTH_EXPECT')"
  for i in {1..12}; do
    if curl -s "$HEALTH_URL" | grep -q "$HEALTH_EXPECT"; then
      echo "[AI] Health check OK"
      return 0
    fi
    sleep 5
  done
  echo "[AI] Health check FAILED"
  return 1
}

activate_venv() {
  if [ ! -d "$VENV_DIR" ]; then
    echo "[AI] Error: venv not found: $VENV_DIR"
    exit 1
  fi
  # shellcheck disable=SC1091
  source "$VENV_DIR/bin/activate"
}

backup_new_wheel() {
  BK="$BACKUP_DIR/ai_${TS}.whl"
  cp "$NEW_WHEEL" "$BK"
  echo "[AI] Backup wheel saved: $BK"
}

install_wheel() {
  local WHEEL_PATH="$1"
  echo "[AI] Installing wheel: $WHEEL_PATH"
  activate_venv
  python -m pip install --upgrade pip
  pip install "$WHEEL_PATH" --force-reinstall
}

start_new() {
  echo "[AI] Starting uvicorn..."
  MODEL_API_KEY="$MODEL_API_KEY" \
  nohup uvicorn main:app --host 0.0.0.0 --port "$PORT" > "$BASE_DIR/app.log" 2>&1 &
  NEW_PID="$!"
  echo "$NEW_PID" > "$PID_FILE"
  echo "[AI] New PID=$NEW_PID"
}

rollback_latest() {
  echo "[AI] Rolling back to latest backup wheel..."

  # 신규 프로세스 종료
  if [ -f "$PID_FILE" ]; then
    PID="$(cat "$PID_FILE" || true)"
    if [ -n "$PID" ] && ps -p "$PID" >/dev/null 2>&1; then
      echo "[AI] Killing failed new PID=$PID"
      kill "$PID" || true
      sleep 3
    fi
  fi

  LAST_BACKUP="$(ls -t "$BACKUP_DIR"/ai_*.whl 2>/dev/null | head -n 1 || true)"
  if [ -z "$LAST_BACKUP" ]; then
    echo "[AI] Error: No backup wheel found. Manual intervention required."
    return 1
  fi

  install_wheel "$LAST_BACKUP"
  start_new
  health_check
}

# === 실행 플로우 ===
stop_old
backup_new_wheel

# 신규 wheel 설치
install_wheel "$NEW_WHEEL"

# incoming 정리
rm -rf "$INCOMING_DIR"/*

# 기동 + 헬스체크
start_new

if health_check; then
  echo "[AI] Deploy completed successfully."
  exit 0
else
  echo "[AI] Deploy failed -> rollback"
  if rollback_latest; then
    echo "[AI] Rollback completed successfully."
    exit 1
  else
    echo "[AI] Rollback failed."
    exit 1
  fi
fi
```


## 7.2 모듈별 시크릿 정보

**저장 방법**
- SSH Private Key, DB 비밀번호, JWT Secret 등 민감 정보는 GitHub Secrets로 암호화 저장
- 런타임/배포 시점에 환경변수로 주입

| Secret 항목 명칭 | 내용 및 용도 | 비고 |
|---|---|---|
| SSH_PRIVATE_KEY | EC2 접속용 SSH Private Key(PEM) | 배포 유저 권한 |
| BE_HOST / FE_HOST / AI_HOST | 배포 대상 서버 IP/도메인 | 단일 서버면 동일 |
| DEPLOY_USER | 서버 접속 계정명(예: ubuntu) | 최소 권한 권장 |
| DISCORD_WEBHOOK | Discord 알림 Webhook URL | 성공/실패 가시성 |
| DB_PASSWORD | MySQL 접속 비밀번호 | BE 런타임 주입 |
| JWT_SECRET | Backend JWT 서명 키 | BE 런타임 주입 |
| VITE_API_URL | Frontend가 참조할 API 주소 | FE 빌드 시 주입 |
| MODEL_API_KEY | AI 외부 API 인증 키 | AI 런타임 주입 |

---

## 9. 배포 후 알림 및 도메인 연결

### 9.1 배포 결과 알림
- 모든 CD 워크플로우는 Discord(Webhook)로 성공/실패 알림 전송
- 로그 링크를 포함하여 즉시 상태 파악 가능

### 9.2 트래픽 처리
- DNS 변경 없음
- Nginx는 단일 EC2 인스턴스를 지속적으로 바라봄
- 배포는 서버 내부 프로세스 재기동(교체) 방식으로 수행됨  
  → In-Place 배포 특성상 배포 시점의 일시적 중단을 허용

---

## 10. CD 단계별 역할 및 흐름

### 10.1 단계 정의

| 단계 | 작업 내용 | 담당 | 브랜치 |
|---:|---|---|---|
| 1 | 기능 개발 | 개발자 | feature/* |
| 2 | 통합 및 개발 배포 | 개발자 | dev |
| 3 | 검증 | 개발자 | dev |
| 4 | 운영 배포 승인 | 담당자 | main |
| 5 | 운영 배포 | GitHub Actions | main |

### 10.1 운영 흐름

| 단계 | 작업 내용 | 주요 담당자 | 세부 설명 | 관련 브랜치 |
|---:|---|---|---|---|
| 1단계 | 기능 개발 | FE/BE/AI 개발자 | 기능은 feature/*에서 독립 개발하여 병합 충돌 최소화 | feature/* |
| 2단계 | 기능 통합 및 개발 배포 | 개발자 | dev로 PR/리뷰 후 병합, 병합 즉시 개발 서버 자동 배포 | dev |
| 3단계 | 통합 테스트 및 검증 | 개발자 | dev 환경에서 핵심 플로우 중심으로 통합 검증 | dev |
| 4단계 | 운영 배포 승인 | 개발자/담당자 | dev 검증 완료 후 main 병합으로 운영 배포 승인 | main |
| 5단계 | 운영 배포 | GitHub Actions | 배포 단위를 정책으로 관리하고, 수동 승인(workflow_dispatch)로 운영 배포 | main + 버튼 클릭 |

---

### 10.2 전략적 의도

- dev 환경을 통합 테스트 환경으로 활용하여 불필요한 인프라 및 운영 비용을 줄였다.
- 운영 배포는 반드시 수동 승인 과정을 거치도록 설계하여 실수로 인한 배포를 방지한다.

---

## 11. 향후 확장 계획

### 11.1 V2 이후 개선 방향

다음 조건 충족 시 배포 전략을 재검토한다.

- 사용자 수 증가로 무중단 요구 발생
- 트래픽 민감 기능 추가
- 컨테이너 기반(Docker/ECS/Kubernetes) 전환

→ 해당 시점에서 Blue-Green 또는 Rolling 배포 전략으로 확장한다.

---

## 12. 결론

본 프로젝트의 V1 단계는 기능 완성도보다 **검증 속도와 단순한 운영 구조**가 핵심 목표이다.

따라서 복잡한 무중단 배포 전략 대신,  
**In-Place(Big-Bang) 배포 + CI/CD 자동화 구조**를 채택하여

- 빠른 배포
- 낮은 운영 복잡도
- 최소 비용

을 동시에 만족하는 현실적인 CD 파이프라인을 구축한다.