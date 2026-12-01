![MCP Gateway & Registry 사용법 — MCP 서버를 입구 하나로 모으기](https://cdn.jsdelivr.net/gh/leejw1212/tistory-skin@main/tech/images/mcp-gateway-registry-cover.jpg)

MCP 서버를 여러 개 붙이다 보면 사람마다 설정이 다르고 토큰은 흩어지고, 누가 어떤 도구를 불렀는지도 남지 않는다. AWS 오픈소스 블로그가 소개한 **MCP Gateway & Registry** 는 MCP 서버를 **입구(게이트웨이) 하나**로 모으고 **명부(레지스트리)** 로 관리하게 해 주는 오픈소스다. 이 글은 내 PC나 EC2에 띄워서 서버를 등록하고, Claude Code 같은 AI 도구를 연결하는 기본 사용법을 정리한 것이다.

> 📌 MCP 가 처음이라면 [Claude Code MCP 사용법](https://autops.run/claude-code-mcp-basics/)을 먼저 보면 좋다.

## 왜 필요한가

MCP 서버가 서너 개를 넘어가면 이런 일이 생긴다.

| 문제 | 무슨 일이 생기나 |
|---|---|
| 설정이 제각각 | 팀원마다 `.mcp.json` 에 붙인 서버가 다르다 |
| 토큰이 흩어짐 | 서버마다 토큰이 따로라서 누가 뭘 들고 있는지 모른다 |
| 검증이 없음 | "이 MCP 서버 믿어도 되나?" 를 확인하는 단계가 없다 |
| 기록이 없음 | 누가 언제 어떤 도구를 불렀는지 남지 않는다 |

MCP Gateway & Registry 는 이걸 **입구 하나 + 명부 하나**로 푼다.

## Gateway 와 Registry 는 무엇이 다른가

| 구성 | 하는 일 | 비유 |
|---|---|---|
| **Gateway** (nginx) | 모든 MCP 요청이 지나가는 단일 입구. 로그인을 확인하고 뒤쪽 MCP 서버로 넘긴다 | 건물 출입 게이트 |
| **Registry** (FastAPI + 웹 화면) | 어떤 MCP 서버·에이전트·스킬이 있는지 등록·검색하고 권한을 관리한다 | 입주사 명부 |
| **Auth server** | Keycloak·Cognito·Entra ID·Okta 같은 로그인 서비스와 연결한다 | 출입증 발급처 |

요청은 이렇게 흐른다.

```
AI 도구 (Claude Code, Cursor …)
        │  https://내-게이트웨이/<서버이름>/mcp
        ▼
   Gateway (nginx) ──▶ Auth server : "이 사람 들어가도 되나?"
        │
        ▼
   실제 MCP 서버들 (currenttime, context7, 사내 API …)
```

AI 도구 입장에서는 서버마다 따로 붙일 필요 없이 **게이트웨이 주소 하나**만 알면 된다.

## 주요 기능

- **로그인 한 번, 그룹별 권한** — OAuth 로 로그인하면 속한 그룹에 따라 쓸 수 있는 서버·도구가 정해진다.
- **말로 도구 찾기** — "문서 찾는 도구" 처럼 검색하면 알맞은 서버·도구를 찾아 준다(시맨틱 검색).
- **등록할 때 보안 검사** — 서버·에이전트를 등록하면 Cisco AI Defense 스캐너로 검사하고, 위험해 보이면 보류한다.
- **MCP 서버 말고도** A2A 에이전트, 스킬(SKILL.md)까지 등록할 수 있다.
- **가상 MCP 서버** — 여러 서버의 도구를 골라 주소 하나로 묶는다.
- **REST API 를 MCP 서버로** (1.39.0) — OpenAPI 명세만 넣으면 코드 없이 API 하나하나가 도구가 된다.
- **감사 기록** — 누가 언제 어떤 도구를 불렀는지 남는다.
- **다른 레지스트리와 연동** — Anthropic MCP Registry, AWS Agent Registry 와 동기화할 수 있다.

> 💡 이름에 AWS 가 붙어 다니지만 AWS 가 운영해 주는 서비스가 아니라 **오픈소스(Apache 2.0)** 라서 직접 띄워 써야 한다. AWS 가 관리해 주는 쪽을 원하면 **Amazon Bedrock AgentCore Gateway** 와 **AWS Agent Registry** 가 있고, 이 오픈소스는 둘과도 연동된다.

## 띄워 보기

공식 Quick Start 그대로다. Docker, Python, [uv](https://github.com/astral-sh/uv) 가 필요하다.

### 1. 받아 오기

```bash
git clone https://github.com/agentic-community/mcp-gateway-registry.git
cd mcp-gateway-registry
cp .env.example .env

uv sync
source .venv/bin/activate
```

### 2. 검색용 임베딩 모델 받기

말로 검색하는 기능에 쓰는 작은 모델이다.

```bash
uv pip install -U huggingface_hub
hf download sentence-transformers/all-MiniLM-L6-v2 --local-dir ${HOME}/mcp-gateway/models/all-MiniLM-L6-v2
```

### 3. .env 에 비밀번호 넣기

```bash
AUTH_PROVIDER=keycloak
KEYCLOAK_ADMIN_PASSWORD=내가-정한-비밀번호
INITIAL_ADMIN_PASSWORD=내가-정한-비밀번호   # 위와 같아야 한다
KEYCLOAK_DB_PASSWORD=DB-비밀번호
```

`SECRET_KEY` 는 랜덤 값으로 만들어 넣는다.

```bash
SECRET_KEY=$(python3 -c "import secrets; print(secrets.token_urlsafe(64))")
sed -i "s/^#*\s*SECRET_KEY=.*/SECRET_KEY=$SECRET_KEY/" .env
```

> ⚠️ `.env` 는 비밀번호가 들어 있는 파일이다. 저장소에 커밋하지 않는다.

### 4. 실행

```bash
source .env
export KEYCLOAK_ADMIN="${KEYCLOAK_ADMIN:-admin}"
./build_and_run.sh --prebuilt
```

`--prebuilt` 는 직접 빌드하지 않고 Amazon ECR Public 에 올라간 이미지를 받아 온다. 로그가 흐르기 시작하면 Ctrl+C 로 빠져나와도 컨테이너는 계속 돈다. 2~3분 뒤 `docker compose ps` 에서 전부 `Up` 이면 된 것이다.

### 5. 처음 한 번만 — DB·로그인 초기화

```bash
# MongoDB 초기화
docker compose up mongodb-init
docker compose restart auth-server

# Keycloak 초기화 + 클라이언트 비밀값 받기
./keycloak/setup/init-keycloak.sh
./keycloak/setup/get-all-client-credentials.sh
cat .oauth-tokens/keycloak-client-secrets.txt
```

출력된 값을 `.env` 의 `KEYCLOAK_CLIENT_SECRET`, `KEYCLOAK_M2M_CLIENT_SECRET` 에 넣고 한 번 더 띄운 뒤, 예시 사용자·그룹을 만든다.

```bash
./build_and_run.sh --prebuilt
./cli/bootstrap_user_and_m2m_setup.sh
```

### 6. 접속

브라우저에서 `http://localhost` 를 열고 `admin` / `.env` 에 넣은 `KEYCLOAK_ADMIN_PASSWORD` 로 로그인하면 레지스트리 화면이 나온다.

> 💡 EC2 에 띄웠다면 내 PC 에서 `ssh -i key.pem -L 80:localhost:80 ubuntu@EC2-IP` 로 터널을 열고 `http://localhost` 로 들어가면 된다.

## MCP 서버 등록하기

웹 화면에서도, CLI 로도 등록할 수 있다. CLI 는 JSON 파일 한 장이면 된다. 저장소에 들어 있는 예시(`cli/examples/currenttime.json`)다.

```json
{
  "server_name": "Current Time API",
  "description": "A simple API that returns the current server time in various formats.",
  "path": "/currenttime/",
  "proxy_pass_url": "http://currenttime-server:8000/",
  "auth_scheme": "none",
  "tags": ["time", "timezone", "datetime", "api", "utility"],
  "visibility": "public"
}
```

| 칸 | 뜻 |
|---|---|
| `path` | 게이트웨이에서 이 서버를 부를 주소. → `http://localhost/currenttime/mcp` |
| `proxy_pass_url` | 실제 MCP 서버가 떠 있는 곳 |
| `auth_scheme` | 뒤쪽 서버가 따로 요구하는 인증 (여기선 없음) |
| `visibility` | 누구에게 보일지 |

웹 화면 왼쪽 위 **Get JWT Token → Copy JSON** 으로 토큰을 복사해 `.token` 파일에 저장한 뒤 등록한다.

```bash
uv run python api/registry_management.py --registry-url http://localhost --token-file .token \
    register --config cli/examples/currenttime.json
```

등록하면 보안 검사가 몇 초 돌고, 서버는 **꺼진(disabled) 상태**로 들어간다. 웹 화면에서 카드의 토글을 켜야 실제로 쓸 수 있다.

> 📌 `.token` 은 저장소의 `.gitignore` 에 이미 들어 있어서 실수로 커밋되지 않는다.

## 잘 되는지 확인하기

```bash
# 등록된 서버 목록
uv run python api/registry_management.py --registry-url http://localhost --token-file .token list

# 말로 검색
uv run python api/registry_management.py --registry-url http://localhost --token-file .token \
    server-search --query "documentation tools"

# 게이트웨이를 거쳐 도구 직접 호출
uv run python cli/mcp_client.py --url http://localhost/currenttime/mcp --token-file .token \
    call --tool current_time_by_timezone --args '{"tz_name": "Asia/Seoul"}'
```

마지막 명령이 서울 시간을 돌려주면 요청이 **게이트웨이 → 로그인 확인 → MCP 서버** 로 제대로 흐른 것이다.

## Claude Code·Cursor 연결하기

`./credentials-provider/generate_creds.sh` 를 실행하면 `.oauth-tokens/` 폴더에 AI 도구별 연결 설정이 만들어진다. 모양은 이렇다.

```json
{
  "mcp": {
    "servers": {
      "mcpgw": {
        "url": "https://내-게이트웨이/mcpgw/mcp",
        "headers": { "Authorization": "Bearer eyJ..." },
        "transport": "streamable-http"
      }
    }
  }
}
```

- `mcpgw` 는 레지스트리 자체를 MCP 서버로 연 것이다. AI 가 이걸로 **"쓸 만한 도구 찾아 줘" → 찾은 도구 바로 호출**까지 한다.
- Keycloak 을 쓰면 토큰을 파일에 넣지 않고, AI 도구가 브라우저 로그인으로 **사용자별 토큰**을 받는 방식(DCR)도 된다. 웹 화면의 Connect 버튼이 알맞은 설정을 보여 준다.

> ⚠️ `Bearer eyJ...` 토큰이 들어간 설정 파일은 비밀번호와 같다. 공유하거나 커밋하지 않는다.

## 쓰기 전에 알아 둘 것

- **최신 버전을 쓴다.** 2026년에 로그인한 사용자가 게이트웨이를 통해 내부망 주소로 요청을 보낼 수 있는 SSRF 취약점이 공지됐고, 1.35.0 에서 고쳐졌다고 알려졌다. 글 쓰는 시점 최신은 1.39.0 이다.
- **등록 권한은 믿을 수 있는 계정에만** 준다. 서버를 등록할 수 있다는 건 게이트웨이가 어디로 요청을 보낼지 정할 수 있다는 뜻이다.
- 릴리스가 **2주마다** 나온다. 올리기 전에 릴리스 노트의 breaking changes 를 확인한다.

## 정리

- **Gateway** 는 MCP 요청이 지나가는 단일 입구, **Registry** 는 MCP 서버·에이전트·스킬 명부다.
- `./build_and_run.sh --prebuilt` 로 띄우고 `http://localhost` 에서 관리한다.
- 서버 등록은 JSON 한 장 + `registry_management.py register`, 등록 후 화면에서 토글을 켠다.
- AI 도구는 `https://게이트웨이/<서버>/mcp` 주소 하나만 알면 된다.
- 오픈소스라 직접 운영해야 하고, 최신 버전을 쓴다.

참고: [GitHub 저장소](https://github.com/agentic-community/mcp-gateway-registry) · [Quick Start](https://github.com/agentic-community/mcp-gateway-registry/blob/main/docs/quickstart.md) · [AWS Open Source Blog 소개 글](https://aws.amazon.com/blogs/opensource/governing-ai-assets-at-scale-with-mcp-gateway-and-registry/)
