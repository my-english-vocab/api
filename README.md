# MyEnglishVocab Server

Spring Boot 기반 영어 단어장 API 서버입니다.  
JWT Access Token + Redis Refresh Token 인증, 사용자별 단어장, 첫 단어장 온보딩, 퀴즈 완료 기록, AI 예문 생성과 관리자 통계 API를 제공합니다.

로컬에서는 Docker Compose로 백엔드·PostgreSQL·Redis를 함께 실행할 수 있습니다. 운영 환경은 FIREBAT 홈서버에서 Spring Boot·PostgreSQL·Redis를 `docker-compose.home.yml`로 실행하고, 별도 Traefik 스택이 HTTPS 요청을 전달합니다.

## Tech Stack
- Java 21, Spring Boot 4.0.7
- Spring Security + JWT (jjwt)
- Spring Data Redis (Refresh Token · AI 일일 사용량)
- Spring Data JPA, H2, PostgreSQL
- Flyway (DB 스키마 마이그레이션)
- OpenAI / Gemini (예문·뜻 생성, provider 전환 가능)
- SpringDoc OpenAPI
- Spring Boot Actuator, Micrometer Prometheus (Health Check · Metrics)
- Docker · Docker Compose (백엔드, Redis, PostgreSQL)
- GitHub Actions CI/CD (PR/`main` 테스트, GHCR 이미지와 self-hosted runner를 이용한 홈서버 자동 배포)
- 관리자 역할, 가입·로그인·활동 이력과 운영 통계 API

현재 홈서버 운영 기준은 [`ops/home-server.md`](ops/home-server.md), 관리자 통계의 지표 정의와 운영 절차는 [`ops/admin-statistics.md`](ops/admin-statistics.md), 첫 단어장 API와 콘텐츠 수정 규칙은 [`docs/onboarding.md`](docs/onboarding.md)에 정리했습니다.

## 로컬 실행

Docker Desktop을 먼저 실행한 뒤, `server/` 디렉터리에서 아래를 진행하세요.

### 1) Redis와 PostgreSQL (Docker Compose)
Refresh Token·AI 일일 사용량에는 Redis가 필요하고, PostgreSQL 프로필 실습에는 PostgreSQL이 필요합니다. Compose로 함께 기동합니다.

```bash
docker compose up -d redis postgres
```

상태 확인:

```bash
docker compose ps
```

종료 (컨테이너만 중지·삭제, 데이터 volume은 유지):

```bash
docker compose down
```

데이터 volume까지 삭제하려면:

```bash
docker compose down -v
```

> `docker compose up -d redis postgres`는 Redis와 PostgreSQL만 실행합니다. 애플리케이션은 아래 `./gradlew bootRun`으로 실행합니다. 백엔드까지 컨테이너로 실행하려면 [운영 유사 컨테이너 실행](#운영-유사-컨테이너-실행)을 사용하세요.

### 2) 환경변수
```bash
cp .env.example .env
```

`.env`에서 아래를 설정하세요.  
또는 `application-local.yaml`(gitignore)을 사용해도 됩니다.

| 변수 | 필수인 경우 | 설명 |
|---|---|---|
| `JWT_SECRET` | 항상 | 최소 32자 이상 JWT 서명 키 |
| `SPRING_PROFILES_ACTIVE` | 아니오 | `local`(기본), `postgres`, `prod` |
| `REDIS_HOST` / `REDIS_PORT` | 아니오 | 기본 `localhost` / `6379` |
| `DB_URL` / `DB_USERNAME` / `DB_PASSWORD` | `prod` | 운영 PostgreSQL 연결 정보 |
| `CORS_ALLOWED_ORIGINS` | `prod` | 허용할 프론트 origin 목록. 여러 값은 쉼표로 구분 |
| `AI_PROVIDER` | 아니오 | `openai`(기본) 또는 `gemini` |
| `OPENAI_API_KEY` | `AI_PROVIDER=openai` | OpenAI API 키 |
| `GEMINI_ENABLED` / `GEMINI_API_KEY` | `AI_PROVIDER=gemini` | Gemini 활성화 여부와 API 키 |

Spring Boot는 `.env` 파일을 자동으로 읽지 않으므로, 실행 전에 아래 명령으로 현재 터미널의 환경 변수로 불러옵니다.

```bash
set -a
source .env
set +a
```

### 3) 서버 실행
```bash
./gradlew bootRun
```

- API: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 Console (`local` 프로필): http://localhost:8080/h2-console
  - JDBC URL: `jdbc:h2:file:./vocabdb`
  - Username: `sa`
  - Password: (비움)

### PostgreSQL 프로필로 실행

Docker PostgreSQL을 사용하려면 `.env`에서 아래처럼 설정합니다.

```dotenv
SPRING_PROFILES_ACTIVE=postgres
```

그 후 환경 변수를 불러오고 서버를 실행합니다.

```bash
set -a
source .env
set +a
./gradlew bootRun
```

첫 실행 시 Flyway V1~V5가 PostgreSQL에 `users`, `words`, `quiz_set_attempts`, `user_activity_events`, `account_lifecycle_events`, `flyway_schema_history` 테이블을 생성합니다.

### 운영 유사 컨테이너 실행

백엔드·PostgreSQL·Redis를 모두 컨테이너로 실행해 배포 환경과 비슷하게 확인할 수 있습니다.

`.env` 파일은 선택 사항입니다. 새로 clone한 뒤에도 Compose는 로컬 PostgreSQL 프로필과 컨테이너 전용 JWT 기본값으로 실행됩니다. 단, 기본값은 로컬 학습용이므로 실제 운영 배포에 사용하면 안 됩니다.

AI 예문 생성까지 사용하려면 `.env`에 사용할 Provider의 API Key를 설정하세요. `.env` 파일은 Git과 Docker 이미지에 포함되지 않습니다.

그 다음 이미지를 빌드하고 모든 컨테이너를 시작합니다.

```bash
docker compose up --build -d
```

Compose의 `app` 서비스는 기본으로 `postgres` 프로필로 실행됩니다. 컨테이너 내부에서는 `localhost` 대신 서비스 이름인 `postgres`, `redis`로 연결합니다.

실제 운영 설정을 점검하려면 실제 JWT Secret, AI API Key, CORS Origin을 환경 변수로 설정한 뒤 `prod` 프로필을 명시합니다.

```bash
COMPOSE_SPRING_PROFILE=prod docker compose up --build -d
```

`prod` 프로필은 필수 운영 환경 변수가 없으면 시작하지 않습니다. 이 검증은 실제 배포에서 설정 누락을 조기에 발견하기 위한 것입니다.

상태를 확인합니다.

```bash
docker compose ps
```

`vocab-server`, `vocab-postgres`, `vocab-redis`가 모두 `healthy`가 되면 정상입니다.

Health Check는 인증 없이 호출할 수 있습니다.

```bash
curl -i http://localhost:8080/actuator/health
```

정상 응답에는 `status: UP`이 포함됩니다. `groups`는 Spring Boot의 상태 그룹 이름이며, DB·Redis 등의 상세 구성요소는 외부에 노출하지 않습니다.

```json
{"groups":["liveness","readiness"],"status":"UP"}
```

반대로 다른 관리 경로는 인증 없이는 접근할 수 없습니다.

```bash
curl -i http://localhost:8080/actuator
```

이 요청은 `403 Forbidden`이 기대 결과입니다.

앱 로그는 다음 명령으로 확인합니다.

```bash
docker compose logs -f app
```

종료 시 데이터 volume을 유지하려면 아래 명령을 사용합니다.

```bash
docker compose down
```

처음부터 다시 검증해야 할 때만 volume까지 삭제합니다. 이 명령은 PostgreSQL·Redis 데이터를 삭제합니다.

```bash
docker compose down -v
```

## 운영 배포

로컬용 `docker-compose.yml`은 학습과 통합 실행을 위해 PostgreSQL, Redis, Spring Boot 포트를 호스트에 공개합니다. 홈서버 운영에서는 `docker-compose.home.yml`을 사용합니다. 이전 AWS EC2용 `docker-compose.prod.yml`, Nginx·Certbot 설정과 `ops/deploy-production.sh`는 현재 배포 경로가 아닌 레거시 자료입니다.

### 저장소 기준 운영 구성

아래 구성은 `docker-compose.home.yml`, 배포 Workflow와 기준일이 표시된 [`ops/home-server.md`](ops/home-server.md)를 바탕으로 합니다. 문서만으로 현재 홈서버의 실행 컨테이너·이미지·timer·백업 파일 상태를 증명할 수는 없으므로 운영 판단 전에는 호스트에서 다시 확인해야 합니다.

- 프론트엔드: Vercel (`https://app.myenglishvocab.com`)
- 백엔드: FIREBAT 홈서버 (`https://api.myenglishvocab.com`)
- 앱 스택: Spring Boot, PostgreSQL 17, Redis 7
- HTTPS: 별도 Traefik v3 스택과 Let's Encrypt Cloudflare DNS-01
- 네트워크: Traefik만 호스트 `80`, `443`을 사용하고 앱·DB·Redis 포트는 공개하지 않음
- 배포: GitHub-hosted runner 빌드 → GHCR push → 홈서버 self-hosted runner 배포
- 관측: Actuator·Micrometer, Prometheus, Grafana, node-exporter, cAdvisor
- 데이터 보호: PostgreSQL·Redis named Volume과 매일 실행되는 PostgreSQL 백업 유지

홈서버의 배포 저장소는 `/home/hyungyu/services/myenglishvocab-api`에 있습니다. 앱 컨테이너는 외부 `proxy` Docker 네트워크를 통해 Traefik과 연결되고, `/actuator/prometheus`는 공개 라우터에서 제외되어 내부 Prometheus만 수집할 수 있습니다.

### 운영 환경 변수

운영 비밀값은 Git, GitHub Actions 설정, GHCR 이미지에 넣지 않습니다. 홈서버 배포 디렉터리의 `.env.production`에만 두고 파일 권한을 제한합니다.

```bash
cp .env.production.example .env.production
chmod 600 .env.production
```

`.env.production`에는 강한 DB 비밀번호, 32자 이상의 JWT Secret, 선택한 AI Provider의 API Key를 입력합니다. `CORS_ALLOWED_ORIGINS`에는 정확히 `https://app.myenglishvocab.com`을 설정합니다.

### Traefik과 HTTPS 흐름

`api.myenglishvocab.com`의 A 레코드는 Cloudflare Proxy를 사용합니다. 홈서버의 DDNS systemd timer는 약 5분마다 공인 IP를 확인하고, 주소가 바뀌면 Proxy 설정을 유지한 채 IP만 갱신합니다. 공유기는 외부 `80`, `443`만 홈서버로 전달하고 SSH `22`는 인터넷에 공개하지 않습니다.

Traefik은 `/home/hyungyu/infra/traefik`의 별도 Compose 프로젝트에서 동작합니다. Cloudflare DNS-01 challenge로 Let's Encrypt 인증서를 발급·갱신하므로, 애플리케이션 저장소의 옛 Nginx·Certbot 설정을 현재 인증서 관리에 사용하지 않습니다.

### 자동 배포 흐름

`.github/workflows/home-server-deploy.yml`은 다음 두 작업으로 나뉩니다.

1. GitHub-hosted runner가 Docker 이미지를 빌드해 `ghcr.io/my-english-vocab/api:sha-<commit>`와 `latest` 태그로 push합니다.
2. `self-hosted`, `home-server` 라벨의 FIREBAT runner가 해당 커밋을 checkout하고 이미지를 pull한 뒤 `app` 서비스만 `--no-build`로 교체합니다.
3. `https://api.myenglishvocab.com/actuator/health`가 정상 응답할 때까지 확인하고 Compose 상태를 Actions 로그에 남깁니다.

홈서버는 운영 이미지를 직접 빌드하지 않습니다. AWS OIDC, IAM Role, Systems Manager와 EC2 배포 Workflow는 모두 현재 경로에서 제거되었습니다.

### 수동 상태 확인과 장애 대응

일상적인 배포는 GitHub Actions의 **Home Server Deploy**를 다시 실행하는 방식이 우선입니다. 홈서버에서 상태를 직접 확인할 때는 다음 명령을 사용합니다.

```bash
cd /home/hyungyu/services/myenglishvocab-api

docker compose \
  --env-file .env.production \
  -f docker-compose.home.yml \
  ps

docker compose \
  --env-file .env.production \
  -f docker-compose.home.yml \
  exec app curl -fsS http://localhost:8080/actuator/health

curl -fsS https://api.myenglishvocab.com/actuator/health
```

정상 응답에는 `"status":"UP"`이 포함됩니다.

배포 직후 문제가 생기면 먼저 Actions 로그와 현재 컨테이너 상태·로그를 확인합니다.

```bash
docker compose \
  --env-file .env.production \
  -f docker-compose.home.yml \
  logs --tail=200 app
```

문제 커밋은 Revert Pull Request로 되돌린 뒤 배포 Workflow를 다시 실행하는 편이 코드와 배포 이력을 일치시키기 쉽습니다. DB Migration에 컬럼 삭제나 의미 변경이 포함됐다면 코드 이미지만 되돌릴 수 있는지 별도로 확인해야 합니다. 복구 과정에서도 PostgreSQL·Redis Volume을 삭제하는 `docker compose down -v`는 사용하지 않습니다.

### 백업·모니터링·재부팅 복구

다음 항목은 홈서버 운영 문서에 기록된 구성과 확인 이력입니다. 현재 실행 상태와 최근 성공 시각은 해당 호스트의 systemd timer, 컨테이너와 로그에서 별도로 확인합니다.

- PostgreSQL은 `/home/hyungyu/infra/backup-myenglishvocab-postgres.sh`와 systemd timer로 매일 `18:00 UTC`에 custom-format dump를 만듭니다.
- 백업은 `/home/hyungyu/backups/myenglishvocab/postgres`에 보관하며 오래된 파일을 자동 정리합니다. 별도 테스트 DB에 `pg_restore`한 복원 검증까지 완료했습니다.
- Prometheus, Grafana, node-exporter, cAdvisor는 `/home/hyungyu/infra/monitoring`에서 운영합니다. Grafana만 LAN에 `3000`으로 공개하고 나머지는 호스트 포트를 공개하지 않습니다.
- 재부팅과 완전 종료 후 수동 전원 켜기에서 Traefik, 앱 스택, 모니터링, DDNS·백업 timer, Actions runner의 자동 복구를 확인했습니다.
- 정전 후 전원이 돌아왔을 때 자동으로 켜지는 BIOS의 Restore on AC Power Loss 설정은 아직 남아 있습니다.

## 테스트
```bash
./gradlew test --rerun-tasks
```

테스트 프로필(`test`)에서는 Redis 대신 인메모리 Refresh Token Store와 AI 사용량 Limiter를 사용합니다. 현재 자동 테스트는 다음 영역을 다룹니다.

- 회원가입·로그인·Refresh Token 교체·로그아웃·표시 이름 수정·회원 탈퇴와 계정 상태 검증
- 사용자별 단어 CRUD·즐겨찾기·학습 레벨과 AI 생성 실패 처리
- 첫 단어장 카탈로그 품질, 인증·계정 분리, 선택 저장, 재시도와 동시 완료 요청
- 퀴즈 세트 완료 기록의 사용자 분리와 `attemptId` 중복 방지
- 관리자 권한, 활동·가입·탈퇴 통계와 페이지 방문 기록
- CORS, 운영 필수 환경변수, 외부 AI 연결 제한 시간
- 운영 프로필의 H2·Swagger 비활성화, `/actuator/health` 상세 정보 비노출과 기본 사용자 미생성

JPA의 `open-in-view`는 모든 프로필에서 `false`로 둡니다. 자동 테스트는 실제 Redis·PostgreSQL, 외부 AI Provider, Docker 이미지, 홈서버 배포·백업·복원과 공개 네트워크를 검증하지 않으므로 해당 계층은 별도로 확인해야 합니다.

## CORS

브라우저에서 프론트엔드가 API를 호출하려면 CORS가 필요합니다.  
기본으로 로컬 프론트 Origin을 허용합니다.

```yaml
cors:
  allowed-origins:
    - http://localhost:3000   # Next.js
    - http://localhost:5173   # Vite
```

운영에서는 `application-prod.yaml`이 `CORS_ALLOWED_ORIGINS` 환경 변수를 읽습니다.

```dotenv
CORS_ALLOWED_ORIGINS=https://myenglishvocab.example.com
```

여러 프론트 주소를 허용해야 한다면 쉼표로 구분합니다.

```dotenv
CORS_ALLOWED_ORIGINS=https://app.example.com,https://www.example.com
```

같은 Wi-Fi의 모바일 기기에서 로컬 프론트엔드에 접속한다면 컴퓨터의 LAN IP를 정확한 origin으로 추가합니다. 예를 들어 컴퓨터의 IP가 `192.168.0.10`이면 다음과 같이 설정합니다.

```dotenv
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://192.168.0.10:3000
```

Docker Compose 통합 실행은 저장소 루트의 `.env`를 읽으므로 값을 변경한 뒤 `app` 컨테이너를 재생성해야 합니다. 프론트엔드도 API 주소와 Next.js 개발 origin을 같은 LAN IP 기준으로 설정해야 합니다.

`*`로 모든 origin을 허용하지 않습니다. 이 서버는 refresh token 쿠키를 사용하므로, 허용할 프론트 주소를 명시해야 합니다.

## Refresh Token Cookie 배포 정책

Refresh token은 JavaScript가 읽을 수 없는 httpOnly 쿠키로 저장합니다. 현재 정책은 다음과 같습니다.

| 속성 | 현재 값 | 의미 |
|---|---|---|
| `HttpOnly` | `true` | JavaScript로 token 값을 읽을 수 없음 |
| `Secure` | local: `false`, prod: `true` | 운영에서는 HTTPS 연결에서만 쿠키 전송 |
| `SameSite` | `Lax` | 같은 site 요청에서만 기본적으로 쿠키 전송 |
| `Path` | `/api/auth` | refresh·logout 등 인증 API에만 쿠키 전송 |

현재 운영 주소인 `app.myenglishvocab.com`과 `api.myenglishvocab.com`은 같은 site로 취급되므로 이 정책과 맞습니다. 프론트는 refresh·logout 요청에 반드시 `credentials: include`를 설정해야 합니다.

```ts
fetch("https://api.myenglishvocab.com/api/auth/refresh", {
  method: "POST",
  credentials: "include"
});
```

프론트와 API를 완전히 다른 site로 옮긴다면(예: Vercel 기본 도메인과 별도 API 도메인), 현재 `SameSite=Lax` 정책으로는 refresh cookie가 전송되지 않을 수 있습니다. 그때는 `SameSite=None`과 `Secure=true`로 변경하고, CORS allowlist·CSRF 위험·브라우저의 third-party cookie 제한을 함께 검토해야 합니다.

## 운영 배포 설정

`prod` 프로필은 H2 Console과 Swagger UI/API Docs를 비활성화합니다. 시작 시 다음 값을 검증합니다.

- `JWT_SECRET`: 32자 이상
- `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`: 운영 PostgreSQL 연결 정보
- `CORS_ALLOWED_ORIGINS`: 실제 프론트 origin
- `AI_PROVIDER=openai`: `OPENAI_API_KEY`
- `AI_PROVIDER=gemini`: `GEMINI_ENABLED=true`, `GEMINI_API_KEY`, Gemini model

운영 Compose용 `.env.production` 예시는 다음과 같습니다. `SPRING_PROFILES_ACTIVE`, `DB_URL`, `REDIS_HOST`, `REDIS_PORT`는 `docker-compose.home.yml`이 컨테이너 내부 값으로 설정하므로 이 파일에 중복해서 넣지 않습니다.

```dotenv
CORS_ALLOWED_ORIGINS=https://app.myenglishvocab.com
DB_USERNAME=vocab_app
DB_PASSWORD=change-me-to-a-long-random-password
JWT_SECRET=change-me-to-a-long-random-secret-at-least-32-characters
AI_PROVIDER=openai
OPENAI_API_KEY=your-openai-api-key
GEMINI_ENABLED=true
GEMINI_API_KEY=
```

프론트와 API는 `app.myenglishvocab.com`, `api.myenglishvocab.com`처럼 같은 최상위 도메인의 HTTPS 주소를 사용합니다. 홈서버에서 PostgreSQL `5432`, Redis `6379`, Spring Boot `8080` 포트는 인터넷에 직접 공개하지 않고, 외부 요청은 HTTPS가 적용된 Traefik을 통해 전달합니다.

배포 후에는 `/actuator/health`뿐 아니라 회원가입, 로그인, 새로고침 후 로그인 복구, 로그아웃, 단어 CRUD, AI 생성과 퀴즈까지 Smoke Test를 진행합니다.

## CI/CD

### CI

GitHub Actions가 `main`에 대한 push와 pull request마다 테스트를 실행합니다.

- 워크플로: `.github/workflows/ci.yml`
- 실행 내용: JDK 21 설정 후 `./gradlew test --no-daemon`
- Redis는 테스트 프로필에서 InMemory Store를 쓰므로 CI에 Redis가 필요하지 않습니다.

PR 페이지의 **Checks / Actions** 탭에서 결과를 확인할 수 있습니다.

### CD

- 워크플로: `.github/workflows/home-server-deploy.yml`
- 실행 조건: `main` push 또는 수동 `workflow_dispatch`
- 빌드 작업: GitHub-hosted runner가 Docker 이미지를 빌드해 GHCR에 push
- 배포 작업: 홈서버 self-hosted runner가 커밋별 이미지를 pull하고 `app` 서비스 교체
- 검증: 외부 `/actuator/health` 확인과 Compose 상태 출력
- 비밀값: 홈서버 `.env.production`에만 저장하며 GitHub Actions나 이미지에 포함하지 않음

`Backend Deploy`와 `Home Server Runner Test` Workflow는 운영에서 제거했습니다. self-hosted runner는 `/home/hyungyu/actions-runner`에 설치되어 systemd service로 재부팅 후 자동 시작하고 GitHub에 다시 연결됩니다.

## DB 마이그레이션 (Flyway)

스키마 변경은 Hibernate `ddl-auto`가 아니라 **Flyway SQL**로 관리합니다.

- 마이그레이션 위치: `src/main/resources/db/migration/`
  - `V1__create_users.sql` — users 테이블
  - `V2__create_words.sql` — words 테이블
  - `V3__add_favorite_to_words.sql` — 기존 단어와 호환되는 즐겨찾기 컬럼 추가
  - `V4__create_quiz_set_attempts.sql` — 퀴즈 세트 완료 이력 추가
  - `V5__add_admin_and_analytics.sql` — 사용자 역할·상태·가입/로그인 시각과 활동 통계 테이블 추가
- 앱 기동 시 Flyway가 아직 적용되지 않은 버전만 순서대로 실행합니다.
- JPA `ddl-auto`는 `validate`입니다. (엔티티와 DB 스키마 일치만 검사)
- 적용 이력은 현재 사용하는 DB(H2 또는 PostgreSQL)의 `flyway_schema_history` 테이블에서 확인할 수 있습니다.

로컬에서 스키마를 처음부터 다시 적용하려면 서버를 끈 뒤 H2 파일을 삭제하세요.

```bash
rm -f vocabdb.mv.db vocabdb.trace.db
```

그다음 앱을 다시 실행하면 V1부터 V5까지 다시 적용됩니다. (로컬 데이터는 삭제됩니다.)

## 인증 흐름
1. `POST /api/auth/signup` — 회원가입
2. `POST /api/auth/login` — body에 `accessToken`, **httpOnly 쿠키**에 `refreshToken`
3. `Authorization: Bearer {accessToken}` 헤더로 보호 API 호출
4. Access 만료 시 `POST /api/auth/refresh` — 쿠키의 refresh로 재발급 (RTR, Set-Cookie로 새 refresh)
5. `POST /api/auth/logout` — Redis refresh 삭제 + 쿠키 만료
6. `GET /api/auth/me` — 인증된 사용자 정보 조회
7. `PATCH /api/auth/me` — 표시 이름 수정
8. `POST /api/auth/withdraw` — 현재 비밀번호 확인 후 단어·퀴즈 데이터 삭제, 계정 탈퇴 처리와 기존 refresh 무효화

Access Token이 유효하더라도 서버는 인증 요청마다 현재 사용자의 `role`과 `status`를 DB에서 확인합니다. 프런트도 앱 시작 시 `/api/auth/me`로 최신 역할을 동기화합니다.

### Swagger UI에서 Bearer 인증하기

1. `POST /api/auth/login`을 실행하고 응답 body의 `accessToken` 값을 복사합니다.
2. Swagger UI 오른쪽 위의 **Authorize** 버튼을 누릅니다.
3. `bearerAuth` 입력칸에 **`Bearer`를 제외한 accessToken 값만** 붙여넣습니다.
4. Authorize를 누른 뒤 보호 API를 호출합니다.

Swagger의 HTTP Bearer 보안 방식은 `Authorization: Bearer {accessToken}` 헤더를 자동으로 만듭니다. 따라서 입력칸에 `Bearer `까지 넣으면 `Bearer Bearer ...`가 되어 인증에 실패할 수 있습니다.

브라우저/프론트는 refresh·logout 시 `credentials: include`로 쿠키를 전송합니다. Bruno는 쿠키 jar를 켜면 됩니다.

### 토큰 역할
| 토큰 | 수명(기본) | 저장 | 용도 |
|---|---|---|---|
| Access Token (JWT) | 30분 | 클라이언트 메모리 | API 인증 (Bearer) |
| Refresh Token (UUID) | 7일 | Redis + **httpOnly 쿠키** | Access 재발급 / 로그아웃 |

## 첫 단어장 온보딩 API

모든 온보딩 API는 JWT 인증이 필요합니다. 서버가 관리하는 카탈로그의 ID만 클라이언트에서 받고, 뜻·예문·해석 원본은 서버 카탈로그에서 가져옵니다.

| Method | Path | 설명 |
|---|---|---|
| `GET` | `/api/onboarding/status` | 현재 계정의 단어가 0개인지 확인 |
| `GET` | `/api/onboarding/catalog` | 카탈로그 버전과 목적별 추천 단어 조회 |
| `POST` | `/api/onboarding/complete` | 선택한 추천 단어를 한 트랜잭션으로 저장 |

현재 카탈로그는 버전 3이며 7개 학습 목적마다 초급 2개·중급 3개·고급 5개, 총 70개 단어를 제공합니다. 같은 계정의 동시 완료 요청은 계정 행 잠금으로 직렬화하고, 기존 단어와 앞뒤 공백·대소문자를 무시해 중복되는 항목은 건너뜁니다. 완료 여부나 사용자의 테스트 답변은 별도로 저장하지 않습니다.

카탈로그 수정, 버전 관리, 검증 범위는 [`docs/onboarding.md`](docs/onboarding.md)를 참고합니다.

## 단어장 API

모든 Word API는 **JWT 인증 필수**입니다. URL에 userId를 넣지 않으며, JWT의 `userId`로 본인 단어만 접근합니다.

| Method | Path | 설명 |
|---|---|---|
| `GET` | `/api/words` | 내 단어 목록 (저장 순서) |
| `GET` | `/api/words/{id}` | 내 단어 단건 조회 |
| `POST` | `/api/words` | 단어 추가 (level은 0, favorite은 false로 시작) |
| `PUT` | `/api/words/{id}` | 단어 내용 수정 (level 변경 불가) |
| `DELETE` | `/api/words/{id}` | 단어 삭제 |
| `POST` | `/api/words/{id}/mark-learned` | 외웠음 처리 (level + 1) |
| `PATCH` | `/api/words/{id}/favorite` | 즐겨찾기 상태 변경 |
| `POST` | `/api/words/generate-example` | AI로 뜻·예문·해석 생성 (저장하지 않음) |

### 단어 생성 예시
```bash
curl -X POST http://localhost:8080/api/words \
  -H "Authorization: Bearer {accessToken}" \
  -H "Content-Type: application/json" \
  -d '{
    "term": "apple",
    "definition": "사과",
    "exampleSentence": "I like apples.",
    "meaningOfExampleSentence": "나는 사과를 좋아한다."
  }'
```

### 즐겨찾기 변경 예시

현재 상태를 반대로 뒤집는 toggle 요청이 아니라 원하는 상태를 명시합니다. 같은 요청을 다시 보내도 결과가 달라지지 않습니다.

```bash
curl -X PATCH http://localhost:8080/api/words/{id}/favorite \
  -H "Authorization: Bearer {accessToken}" \
  -H "Content-Type: application/json" \
  -d '{ "favorite": true }'
```

### 퀴즈와의 역할 분리
- **서버**: 단어 목록 제공, `mark-learned`로 level 증가, 세트 완료 이력과 완료 횟수 저장
- **프론트**: 등록 순서 기반 세트 구성, 세트 안의 무작위 출제, 뜻 보기와 결과 UI

## 퀴즈 세트 API

퀴즈 문제 구성과 출제 순서는 프론트엔드가 담당하고, 서버는 인증 사용자별 완료 기록을 저장합니다.

| Method | Path | 설명 |
|---|---|---|
| `GET` | `/api/quiz/sets/attempts` | 세트별 완료 횟수와 마지막 완료 시각 조회 |
| `POST` | `/api/quiz/sets/{setNumber}/attempts` | 마지막 문제까지 완료한 세트 기록 |

완료 요청은 UUID 형식의 `attemptId`를 받습니다. 같은 사용자가 동일한 `attemptId`를 다시 보내도 중복 집계하지 않으며, 다른 사용자의 기록과 분리합니다.

## 활동 기록과 관리자 API

| Method | Path | 설명 |
|---|---|---|
| `POST` | `/api/analytics/page-views` | 인증 사용자의 pathname 기록. 쿼리 문자열은 허용하지 않음 |
| `GET` | `/api/admin/statistics/**` | `ADMIN` 전용 서비스·사용자·활동 통계 조회 |

활동 이벤트에는 로그인, 페이지 방문, 단어 생성, AI 요청, 퀴즈 세트 완료가 포함됩니다. 관리자 지표 정의, 최초 관리자 지정과 개인정보 경계는 [`ops/admin-statistics.md`](ops/admin-statistics.md)를 참고합니다.

## AI 예문 생성

`POST /api/words/generate-example`은 JWT 인증이 필요합니다.  
결과는 DB에 저장되지 않으므로, 확인 후 `POST /api/words`로 저장하세요.

`GET /api/ai/usage`는 현재 계정의 일일 한도, 사용 횟수와 남은 횟수를 반환합니다.

### 동작
1. `term` 필수, `definition` 선택
2. `definition`이 없으면 영어 단어를 짧은 한국어 뜻으로 번역
3. 미국 일상 회화 느낌의 예문 + 한국어 해석 생성
4. 계정당 하루 사용량 차감 (`ai.daily-limit`, 기본 10회, 한국 시간 기준)

### Provider 전환
환경 변수 `AI_PROVIDER`로 전환합니다. 변경 후 서버를 재시작하세요.

```dotenv
AI_PROVIDER=gemini
GEMINI_ENABLED=true
GEMINI_API_KEY=your-gemini-api-key
```

| provider | 필요 키 | 구현 |
|---|---|---|
| `openai` (기본) | `OPENAI_API_KEY` | OpenAI Chat Completions |
| `gemini` | `GEMINI_API_KEY` | Google Gemini generateContent |

### 요청 / 응답 예시
```bash
curl -X POST http://localhost:8080/api/words/generate-example \
  -H "Authorization: Bearer {accessToken}" \
  -H "Content-Type: application/json" \
  -d '{ "term": "apple" }'
```

```json
{
  "definition": "사과",
  "exampleSentence": "I bought a fresh apple from the market.",
  "meaningOfExampleSentence": "나는 시장에서 신선한 사과를 샀다."
}
```

### Redis 키 (참고)
| 키 | 값 | 설명 |
|---|---|---|
| `refresh:{uuid}` | userId | Refresh Token |
| `ai:daily:{userId}:{yyyy-MM-dd}` | 사용 횟수 | AI 일일 한도 (당일 자정까지 TTL) |

## 에러 응답 형식
```json
{
  "code": "AUTH_INVALID_CREDENTIALS",
  "message": "아이디 또는 비밀번호가 올바르지 않습니다.",
  "timestamp": "2026-07-22T16:00:00",
  "path": "/api/auth/login"
}
```

### 주요 에러 코드
| code | HTTP | 설명 |
|---|---|---|
| `USER_DUPLICATE_USERNAME` | 409 | 중복 username |
| `USER_NOT_FOUND` | 404 | 사용자 없음 |
| `AUTH_INVALID_CREDENTIALS` | 401 | 로그인 실패 |
| `AUTH_INVALID_REFRESH_TOKEN` | 401 | 유효하지 않은 refresh token |
| `WORD_NOT_FOUND` | 404 | 단어 없음 또는 소유자 아님 |
| `AI_GENERATION_FAILED` | 502 | AI 생성/번역 실패 |
| `AI_NOT_CONFIGURED` | 503 | API 키 미설정 |
| `AI_DAILY_LIMIT_EXCEEDED` | 429 | 하루 AI 사용량 초과 |
| `COMMON_INVALID_INPUT` | 400 | 입력값 검증 실패 |
| `COMMON_INTERNAL_ERROR` | 500 | 서버 내부 오류 |

## Profiles
| profile | 용도 |
|---|---|
| `local` | 로컬 개발 기본값, 파일 기반 H2 + Redis |
| `postgres` | 로컬 Docker PostgreSQL + Redis |
| `test` | 메모리 H2, InMemory Refresh Token·AI Limiter |
| `prod` | 환경 변수 PostgreSQL, H2·Swagger 비활성화, 오류 메시지 숨김 |

## 프로젝트 구조
```
.github/workflows/ci.yml      # GitHub Actions CI
.github/workflows/home-server-deploy.yml # GHCR + 홈서버 운영 CD
docker-compose.yml            # 로컬 Redis, PostgreSQL, Spring Boot
docker-compose.home.yml       # 현재 홈서버 운영 Compose
docker-compose.prod.yml       # 이전 EC2 운영 Compose(레거시)
ops/deploy-production.sh      # 이전 EC2 배포 스크립트(레거시)
src/main/resources/db/migration/
  V1__create_users.sql
  V2__create_words.sql
  V3__add_favorite_to_words.sql
  V4__create_quiz_set_attempts.sql
  V5__add_admin_and_analytics.sql
src/main/resources/onboarding/catalog.json # 버전 관리되는 추천 단어 원본
docs/onboarding.md             # 첫 단어장 API·콘텐츠 관리
user/
  controller/AuthController
  service/UserService
  entity/User
  entity/UserRole
  entity/UserStatus
admin/
  controller/AdminStatisticsController
  service/AdminStatisticsService
analytics/
  controller/AnalyticsController
  service/ActivityService
onboarding/
  OnboardingController
  OnboardingService
  OnboardingCatalog
quiz/
  controller/QuizSetAttemptController
  service/QuizSetAttemptService
  entity/QuizSetAttempt
word/
  controller/WordController
  service/WordService
  entity/Word
  repository/WordRepository
ai/
  ExampleGenerator / OpenAiExampleGenerator / GeminiExampleGenerator
  translation/ (Translator, OpenAI/Gemini)
  quota/ (Redis · InMemory AiUsageLimiter)
  service/ExampleGenerationService
  config/AiProperties
auth/jwt/
  JwtTokenProvider
  JwtAuthenticationFilter
auth/token/
  RefreshTokenStore
  RedisRefreshTokenStore
  InMemoryRefreshTokenStore
common/exception/
  GlobalExceptionHandler
config/
  SecurityConfig
  CorsConfig
  CorsProperties
  OpenApiConfig
  RestClientConfig
```
