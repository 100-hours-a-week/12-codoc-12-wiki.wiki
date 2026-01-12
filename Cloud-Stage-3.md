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

---

## 4. CD 파이프라인 설계 및 명세

### 4.1 CD 파이프라인 다이어그램
<img width="761" height="1091" alt="최종본 drawio" src="https://github.com/user-attachments/assets/b4c52969-4630-4a29-b097-22ae4da9917e" />


**색상/영역 의미**

| 색상/영역 | 설명(다이어그램 내 텍스트) | 관련 기술 스택/환경 |
|---|---|---|
| 노란색 박스 | 시작 지점(개발 진행, PR/Push) | GitHub / 개발 환경 |
| 하늘색 박스 | 애플리케이션 서버 내부(프로세스 교체 등) | EC2(Ubuntu), Bash Script |
| 보라색 박스 | CI/CD 플랫폼(CI 수행, 산출물 전송 등) | GitHub Actions Runner |
| 빨간색 박스 | 실패 후처리/알람(배포 실패 알림 및 롤백) | Discord Webhook |
| 다이아몬드 | 조건부 판단/분기(CI 성공 여부, 헬스체크) | Actions 조건문 / 서버 헬스체크 |
| 연두색 박스 | 배포 성공/완료 | 성공 알림 및 종료 |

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

### 4.3 브랜치 전략 및 CD 트리거

| 환경 | 트리거 조건 | 배포 방식 | 비고 |
|---|---|---|---|
| 개발(Dev) | `dev` 브랜치 push | 자동 배포 | 개발 인스턴스 즉시 반영 및 최신 코드 검증 |
| 운영(Prod) | `main` 브랜치 tag(`v*`) | 수동 승인 후 배포 | 실수 방지(승인권자 최종 확인) |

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
- 운영 배포는 태그(`v*`) 기준으로 수행하므로, 직전 태그 버전의 산출물로 되돌린다.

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

## 8. 배포 스크립트 및 변수 관리

### 8.1 모듈별 배포 스크립트

#### 프론트엔드 CD 워크플로우
```yaml
name: frontend-cd

on:
  push:
    branches: [dev]
  workflow_dispatch: # branches 속성 제거 (기본적으로 모든 브랜치에서 수동 실행 가능)

jobs:
  deploy:
    runs-on: ubuntu-latest
    # refs/heads/main인 경우 prod, 그 외는 dev 환경의 Secrets 참조
    environment: ${{ github.ref_name == 'main' && 'prod' || 'dev' }}

    steps:
      - name: Download FE Artifact
        uses: actions/download-artifact@v4
        with:
          name: frontend-build
          path: ./artifact

      - name: Upload FE Artifact
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.FE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "artifact/*"
          target: "/home/ubuntu/fe/incoming"
          strip_components: 1

      - name: Execute FE Deploy Script
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.FE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            # 스크립트 실행 권한 보장 후 실행
            chmod +x /home/ubuntu/fe/deploy.sh
            bash /home/ubuntu/fe/deploy.sh

      - name: Notify Discord
        if: always()
        run: |
          # 2026년 기준 bash 변수 처리 안전화
          STATUS="${{ job.status == 'success' && '성공' || '실패' }}"
          COLOR="${{ job.status == 'success' && '65280' || '16711680' }}"
          ENV_NAME="${{ github.ref_name == 'main' && 'PROD' || 'DEV' }}"

          curl -X POST -H "Content-Type: application/json" \
          -d '{
            "embeds": [{
              "title": "FE 배포 알림 ('"$ENV_NAME"')",
              "description": "**상태**: '"$STATUS"'\n**브랜치**: ${{ github.ref_name }}\n**담당자**: ${{ github.actor }}",
              "color": '"$COLOR"',
              "fields": [
                { "name": "로그 확인", "value": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}" }
              ]
            }]
          }' \
          ${{ secrets.DISCORD_WEBHOOK }}
```


#### 백엔드 CD 워크플로우 

```yaml
name: backend-cd

on:
  push:
    branches: [dev]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    # 브랜치가 main이면 prod, 아니면 dev 환경의 Secrets 참조
    environment: ${{ github.ref_name == 'main' && 'prod' || 'dev' }}

    steps:
      - name: Download Artifact
        uses: actions/download-artifact@v4
        with:
          name: backend-jar
          path: ./artifact

      - name: Upload to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.BE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "artifact/*.jar"
          target: "/home/ubuntu/be/incoming"
          strip_components: 1

      - name: Execute Deploy Script with Secrets
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.BE_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            # 스크립트 권한 부여 및 실행
            chmod +x /home/ubuntu/be/deploy.sh
            bash /home/ubuntu/be/deploy.sh "${{ secrets.DB_PASSWORD }}" "${{ secrets.JWT_SECRET }}"

      - name: Notify Discord
        if: always()
        run: |
          STATUS="${{ job.status == 'success' && '성공' || '실패' }}"
          COLOR="${{ job.status == 'success' && '65280' || '16711680' }}"
          ENV_NAME="${{ github.ref_name == 'main' && 'PROD' || 'DEV' }}"

          curl -X POST -H "Content-Type: application/json" \
          -d '{
            "embeds": [{
              "title": "BE 배포 알림 ('"$ENV_NAME"')",
              "description": "**상태**: '"$STATUS"'\n**브랜치**: ${{ github.ref_name }}\n**담당자**: ${{ github.actor }}",
              "color": '"$COLOR"',
              "fields": [
                { "name": "로그 확인", "value": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}" }
              ]
            }]
          }' \
          ${{ secrets.DISCORD_WEBHOOK }}
```

#### AI CD 워크플로우 

```yaml
name: ai-cd

on:
  push:
    branches: [dev]
  workflow_dispatch: # 수동 버튼으로 관리

jobs:
  deploy:
    runs-on: ubuntu-latest
    # 브랜치가 main이면 prod, 아니면 dev 환경의 Secrets 참조 (버저닝 제거)
    environment: ${{ github.ref_name == 'main' && 'prod' || 'dev' }}

    steps:
      - name: Download AI Artifact
        uses: actions/download-artifact@v4
        with:
          name: ai-wheel
          path: ./artifact

      - name: Upload to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.AI_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "artifact/*.whl"
          target: "/home/ubuntu/ai/incoming"
          strip_components: 1

      - name: Execute AI Deploy Script with Secrets
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.AI_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            # 스크립트 권한 부여 및 실행
            chmod +x /home/ubuntu/ai/deploy.sh
            bash /home/ubuntu/ai/deploy.sh "${{ secrets.MODEL_API_KEY }}"

      - name: Notify Discord
        if: always()
        run: |
          STATUS="${{ job.status == 'success' && '성공' || '실패' }}"
          COLOR="${{ job.status == 'success' && '65280' || '16711680' }}"
          ENV_NAME="${{ github.ref_name == 'main' && 'PROD' || 'DEV' }}"

          curl -X POST -H "Content-Type: application/json" \
          -d '{
            "embeds": [{
              "title": "AI 배포 알림 ('"$ENV_NAME"')",
              "description": "**상태**: '"$STATUS"'\n**브랜치**: ${{ github.ref_name }}\n**담당자**: ${{ github.actor }}",
              "color": '"$COLOR"',
              "fields": [
                { "name": "로그 확인", "value": "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}" }
              ]
            }]
          }' \
          ${{ secrets.DISCORD_WEBHOOK }}

```

#### 프론트엔드 배포 스크립트

```bash
#!/bin/bash
set -e

# ===== 기본 설정 =====
BASE_DIR="/home/ubuntu/fe"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"

CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

#!/bin/bash
set -e

BASE_DIR="/home/ubuntu/fe"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"
CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

# 1. 환경 준비
mkdir -p "$RELEASES_DIR" "$INCOMING_DIR"

# 2. 파일 존재 여부 체크
if [ ! -d "$INCOMING_DIR" ] || [ -z "$(ls -A $INCOMING_DIR)" ]; then
  echo "Error: 배포할 파일이 Incoming 디렉토리에 없습니다."
  exit 1
fi

echo "Deploying version: $NEW_REL_NAME"

# 3. 배포 버전 생성 및 파일 이동
mkdir -p "$NEW_REL_PATH"
mv "$INCOMING_DIR"/* "$NEW_REL_PATH/"

# 4. 심볼릭 링크 교체 (Atomic Switching)
if [ -L "$CURRENT_LINK" ]; then
  ln -sfn "$(readlink -f "$CURRENT_LINK")" "$PREVIOUS_LINK"
fi
ln -sfn "$NEW_REL_PATH" "$CURRENT_LINK"

# 5. 권한 부여 및 Nginx 리로드
# 권한 문제는 배포 환경에 맞춰 조정 필요 (예: www-data 등)
sudo nginx -t && sudo nginx -s reload

# 6. 이전 릴리즈 정리 (최신 5개 유지)
(ls -dt "$RELEASES_DIR"/* | tail -n +6 | xargs rm -rf 2>/dev/null) || true

echo "FE Deploy Done: $NEW_REL_NAME"

```

#### 백엔드 배포 스크립트

```bash
#!/bin/bash
set -e

DB_PASSWORD=$1
JWT_SECRET=$2

BASE_DIR="/home/ubuntu/be"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"
CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"
PID_FILE="$BASE_DIR/app.pid"
TARGET_PORT="8080"

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

# 1. 환경 및 파일 준비
mkdir -p "$RELEASES_DIR" "$INCOMING_DIR"
if [ -z "$(ls -A $INCOMING_DIR/*.jar 2>/dev/null)" ]; then
  echo "Error: incoming에 JAR 파일이 없습니다."
  exit 1
fi

mkdir -p "$NEW_REL_PATH"
mv "$INCOMING_DIR"/*.jar "$NEW_REL_PATH/app.jar"

# 함수: 기존 프로세스 종료
stop_existing() {
    if [ -f "$PID_FILE" ]; then
        OLD_PID=$(cat "$PID_FILE")
        echo "Stopping PID: $OLD_PID"
        kill "$OLD_PID" 2>/dev/null || true
        sleep 5
    fi
    fuser -k $TARGET_PORT/tcp || true
    rm -f "$PID_FILE"
}

# 함수: 앱 기동 및 PID 기록
start_app() {
    local jar=$1
    local log=$2
    DB_PASSWORD=$DB_PASSWORD JWT_SECRET=$JWT_SECRET \
    nohup java -jar "$jar" --server.port=$TARGET_PORT > "$log" 2>&1 &
    echo $! > "$PID_FILE"
}

# 2. 기존 앱 종료 및 신규 앱 기동
stop_existing
start_app "$NEW_REL_PATH/app.jar" "$NEW_REL_PATH/app.log"
echo "New App Started (PID: $(cat $PID_FILE))"

# 3. Health Check
echo "Checking Health..."
for i in {1..12}; do
    if curl -s "http://localhost:$TARGET_PORT/api/health" | grep -q "UP"; then
        echo "Health Check Passed!"
        
        # 성공 시 링크 교체
        if [ -L "$CURRENT_LINK" ]; then
            ln -sfn "$(readlink -f "$CURRENT_LINK")" "$PREVIOUS_LINK"
        fi
        ln -sfn "$NEW_REL_PATH" "$CURRENT_LINK"

        # 릴리즈 정리 (최신 5개 유지)
        ls -dt "$RELEASES_DIR"/* | tail -n +6 | xargs rm -rf 2>/dev/null || true
        exit 0
    fi
    sleep 5
done

# 4. 실패 시 자동 롤백
echo "Health Check Failed. Rolling back..."
stop_existing

if [ -L "$PREVIOUS_LINK" ]; then
    PREV_PATH=$(readlink -f "$PREVIOUS_LINK")
    start_app "$PREV_PATH/app.jar" "$PREV_PATH/app_rollback.log"
    echo "Rollback to $PREV_PATH completed."
else
    echo "No previous version to rollback. Service is DOWN."
fi

exit 1

```

#### AI 배포 스크립트

```bash
#!/bin/bash
set -e
source /home/ubuntu/scripts/swap_handler.sh

MODEL_API_KEY=$1

BASE_DIR="/home/ubuntu/ai"
RELEASES_DIR="$BASE_DIR/releases"
INCOMING_DIR="$BASE_DIR/incoming"
CURRENT_LINK="$BASE_DIR/current"
PREVIOUS_LINK="$BASE_DIR/previous"
PID_FILE="$BASE_DIR/app.pid"
TARGET_PORT="8000" # 단일 포트로 고정 (빅뱅 방식)

NEW_REL_NAME=$(date +%Y%m%d_%H%M%S)
NEW_REL_PATH="$RELEASES_DIR/$NEW_REL_NAME"

increase_swap

# 1. 환경 및 파일 준비
mkdir -p "$RELEASES_DIR" "$INCOMING_DIR"
if [ -z "$(ls -A $INCOMING_DIR/*.whl 2>/dev/null)" ]; then
  echo "Error: incoming에 .whl 파일이 없습니다."
  decrease_swap
  exit 1
fi

mkdir -p "$NEW_REL_PATH"
mv "$INCOMING_DIR"/*.whl "$NEW_REL_PATH/"

# 2. 패키지 설치 (가상환경)
source "$BASE_DIR/venv/bin/activate"
pip install "$NEW_REL_PATH"/*.whl --force-reinstall

# 함수: 기존 프로세스 종료
stop_existing() {
    if [ -f "$PID_FILE" ]; then
        OLD_PID=$(cat "$PID_FILE")
        echo "Stopping AI process (PID: $OLD_PID)..."
        kill "$OLD_PID" 2>/dev/null || true
        sleep 5
    fi
    fuser -k $TARGET_PORT/tcp || true
    rm -f "$PID_FILE"
}

# 함수: 앱 기동 및 PID 기록
start_app() {
    local rel_path=$1
    local log_path=$2
    echo "Starting AI App at $rel_path"
    
    cd "$rel_path"
    MODEL_API_KEY=$MODEL_API_KEY \
    nohup uvicorn main:app --host 0.0.0.0 --port $TARGET_PORT > "$log_path" 2>&1 &
    
    local new_pid=$!
    echo $new_pid > "$PID_FILE"
    echo "AI App started with PID: $new_pid"
}

# 3. 기존 버전 종료 및 신규 버전 기동
stop_existing
start_app "$NEW_REL_PATH" "$NEW_REL_PATH/app.log"

# 4. Health Check
echo "Waiting for AI health check..."
for i in {1..12}; do
    # API 경로에 맞춰 /ai/health 또는 /health 확인
    if curl -s "http://localhost:$TARGET_PORT/ai/health" | grep -q "UP" || curl -s "http://localhost:$TARGET_PORT/ai/health"; then
        echo "Health check passed!"
        
        # 성공 시 링크 교체
        if [ -L "$CURRENT_LINK" ]; then
            ln -sfn "$(readlink -f "$CURRENT_LINK")" "$PREVIOUS_LINK"
        fi
        ln -sfn "$NEW_REL_PATH" "$CURRENT_LINK"

        # 정리 (최신 5개 유지)
        ls -dt "$RELEASES_DIR"/* | tail -n +6 | xargs rm -rf 2>/dev/null || true
        
        decrease_swap
        echo "AI Deploy Done: $NEW_REL_NAME"
        exit 0
    fi
    echo "Retry health check ($i/12)..."
    sleep 5
done

# 5. 실패 시 자동 롤백
echo "!!!! Health check FAILED. Starting Rollback !!!!"
stop_existing

if [ -L "$PREVIOUS_LINK" ]; then
    PREV_PATH=$(readlink -f "$PREVIOUS_LINK")
    echo "Rolling back to: $PREV_PATH"
    start_app "$PREV_PATH" "$PREV_PATH/app_rollback.log"
else
    echo "No previous version found. AI Service is DOWN."
fi

decrease_swap
exit 1

```

<details>
<summary>블루 그린 시 스왑관리, 현재는 BigBang/Re-Create방향으로 진행</summary>

#### 스왑 관리

#### 스왑 메모리 생성 스크립트

```bash
# 1. 4GB 크기의 스왑 파일 생성
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile

# 2. 스왑 활성화
sudo swapon /swapfile

# 3. 부팅 시 자동 적용
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

#### 배포상태에 따른 스왑 관리 함수화

```bash
#!/bin/bash
COUNT_FILE="/tmp/deploy_count"
LOCK_FILE="/tmp/deploy_swap.lock" # 락 파일 추가

increase_swap() {
    # 200번 파일 디스크립터로 락을 잡음 (Lock 획득 대기)
    exec 200>$LOCK_FILE
    flock -x 200

    local current_count=$(cat $COUNT_FILE 2>/dev/null || echo 0)
    
    if [ "$current_count" -eq 0 ]; then
        sudo sysctl vm.swappiness=60
        echo "[SWAP] First job: Swappiness set to 60"
    fi
    
    echo $((current_count + 1)) > $COUNT_FILE
    
    # Lock 해제
    flock -u 200
}

decrease_swap() {
    exec 200>$LOCK_FILE
    flock -x 200

    local current_count=$(cat $COUNT_FILE 2>/dev/null || echo 0)
    local new_count=$((current_count - 1))
    [ $new_count -lt 0 ] && new_count=0
    
    echo $new_count > $COUNT_FILE

    if [ "$new_count" -eq 0 ]; then
        sudo sysctl vm.swappiness=1
        echo "[SWAP] All jobs done: Swappiness set to 1"
    fi
    
    flock -u 200
}
```

</div>
</details>


## 8.2 모듈별 시크릿 정보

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

## 10. 배포 후 알림 및 도메인 연결

### 10.1 배포 결과 알림
- 모든 CD 워크플로우는 Discord(Webhook)로 성공/실패 알림 전송
- 로그 링크를 포함하여 즉시 상태 파악 가능

### 10.2 트래픽 처리
- DNS 변경 없음
- Nginx는 단일 EC2 인스턴스를 지속적으로 바라봄
- 배포는 서버 내부 프로세스 재기동(교체) 방식으로 수행됨  
  → In-Place 배포 특성상 배포 시점의 일시적 중단을 허용

---

## 11. CD 단계별 역할 및 흐름

### 11.1 단계 정의

| 단계 | 작업 내용 | 담당 | 브랜치 |
|---:|---|---|---|
| 1 | 기능 개발 | 개발자 | feature/* |
| 2 | 통합 및 개발 배포 | 개발자 | dev |
| 3 | 검증 | 개발자 | dev |
| 4 | 운영 배포 승인 | 담당자 | main |
| 5 | 운영 배포 | GitHub Actions | main |

### 11.1(상세) 운영 흐름

| 단계 | 작업 내용 | 주요 담당자 | 세부 설명 | 관련 브랜치 |
|---:|---|---|---|---|
| 1단계 | 기능 개발 | FE/BE/AI 개발자 | 기능은 feature/*에서 독립 개발하여 병합 충돌 최소화 | feature/* |
| 2단계 | 기능 통합 및 개발 배포 | 개발자 | dev로 PR/리뷰 후 병합, 병합 즉시 개발 서버 자동 배포 | dev |
| 3단계 | 통합 테스트 및 검증 | 개발자 | dev 환경에서 핵심 플로우 중심으로 통합 검증 | dev |
| 4단계 | 운영 배포 승인 | 개발자/담당자 | dev 검증 완료 후 main 병합으로 운영 배포 승인 | main |
| 5단계 | 운영 배포 | GitHub Actions | 배포 단위를 정책으로 관리하고, 수동 승인(workflow_dispatch)로 운영 배포 | main + 버튼 클릭 |

---

### 11.2 전략적 의도

- dev 환경을 통합 테스트 환경으로 활용하여 불필요한 인프라 및 운영 비용을 줄였다.
- 운영 배포는 반드시 수동 승인 과정을 거치도록 설계하여 실수로 인한 배포를 방지한다.

---

## 12. 향후 확장 계획

### 12.1 V2 이후 개선 방향

다음 조건 충족 시 배포 전략을 재검토한다.

- 사용자 수 증가로 무중단 요구 발생
- 트래픽 민감 기능 추가
- 컨테이너 기반(Docker/ECS/Kubernetes) 전환

→ 해당 시점에서 Blue-Green 또는 Rolling 배포 전략으로 확장한다.

---

## 13. 결론

본 프로젝트의 V1 단계는 기능 완성도보다 **검증 속도와 단순한 운영 구조**가 핵심 목표이다.

따라서 복잡한 무중단 배포 전략 대신,  
**In-Place(Big-Bang) 배포 + CI/CD 자동화 구조**를 채택하여

- 빠른 배포
- 낮은 운영 복잡도
- 최소 비용

을 동시에 만족하는 현실적인 CD 파이프라인을 구축한다.