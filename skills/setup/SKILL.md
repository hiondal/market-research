---
name: setup
description: market-research 플러그인 초기 설정
user-invocable: true
---

# Setup

[MARKET-RESEARCH SETUP 활성화]

## 목표

market-research 플러그인의 필수 도구(Brave Search MCP 서버)를 설치하고
런타임 상주 파일에 core 스킬의 라우팅 테이블을 등록함.

## 활성화 조건

사용자가 `/market-research:setup` 호출 시.

## 사용자 상호작용

AskUserQuestion 도구를 활용하여 설정 옵션을 확인함:
- Brave Search API Key 입력 안내
- 설치 범위 선택 (모든 프로젝트 / 이 프로젝트만)

## 워크플로우

### Step 1: 사전 확인

1. `gateway/install.yaml`을 읽어 설치 대상 확인
2. 이미 설치된 MCP 서버가 있는지 확인 (`claude mcp list`)

### Step 2: Brave Search MCP 서버 설치

1. 사용자에게 Brave Search API Key 보유 여부 확인
   - 미보유 시: https://brave.com/search/api/ 에서 API Key 발급 안내
2. `gateway/mcp/brave-search.json` 설정 파일을 참조하여 MCP 서버 등록
3. 설치 명령 실행:
   ```bash
   claude mcp add-json brave-search '{"command":"npx","args":["-y","@anthropic-ai/brave-search-mcp"],"env":{"BRAVE_API_KEY":"<사용자 입력 API Key>"}}'  --scope user
   ```
4. 설치 결과 확인 (`claude mcp list`)

### Step 3: 라우팅 테이블 등록

사용자에게 적용 범위를 질문:

| 선택지 | 설명 | 대상 파일 |
|--------|------|----------|
| 모든 프로젝트 | 어디서든 이 플러그인 사용 | `~/.claude/CLAUDE.md` |
| 이 프로젝트만 | 현재 프로젝트에서만 사용 | `./CLAUDE.md` |

대상 파일 끝에 다음 라우팅 테이블 추가 (기존 내용 유지):

```markdown
## market-research 플러그인

다음 요청은 market-research 플러그인이 처리합니다:
- "시장조사", "시장 분석", "경쟁사 분석", "SWOT" → `/market-research:research`
- "market-research 설정", "setup" → `/market-research:setup`
- "market-research 도움말" → `/market-research:help`
```

### Step 4: 설치 완료 확인

설치 결과 요약 보고:
- Brave Search MCP 서버 설치 상태
- 라우팅 테이블 등록 상태
- `/market-research:help`로 사용 가능한 명령 확인 안내

## 문제 해결

| 문제 | 해결 방법 |
|------|----------|
| npx 미설치 | `npm install -g npx` 실행 안내 |
| API Key 오류 | https://brave.com/search/api/ 에서 재발급 안내 |
| MCP 등록 실패 | `claude mcp remove brave-search` 후 재등록 안내 |
