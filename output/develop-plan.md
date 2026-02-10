# 개발 계획서: market-research 플러그인

## 1. 플러그인 개요

| 항목 | 내용 |
|------|------|
| 플러그인명 | market-research |
| 목적 | 시장 트렌드, 경쟁사, 타겟 고객 종합 조사·분석 → 시장조사 보고서 자동 생성 |
| 에이전트 수 | 3개 (researcher, architect, writer) |
| 스킬 수 | 4개 (core, setup, help, research) |

## 2. 디렉토리 구조

```
market-research/
├── .claude-plugin/
│   ├── plugin.json              # 플러그인 매니페스트
│   └── marketplace.json         # 마켓플레이스 매니페스트
├── skills/
│   ├── core/
│   │   └── SKILL.md             # 핵심스킬: 의도 판별 및 라우팅
│   ├── setup/
│   │   └── SKILL.md             # 설정스킬: Brave Search MCP 설치
│   ├── help/
│   │   └── SKILL.md             # 유틸리티: 명령 안내
│   └── research/
│       └── SKILL.md             # 지휘자스킬: 시장조사 오케스트레이션
├── agents/
│   ├── researcher/
│   │   ├── AGENT.md             # 정보 수집 전문가
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   ├── architect/
│   │   ├── AGENT.md             # 종합 분석 전문가
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   └── writer/
│       ├── AGENT.md             # 보고서 작성 전문가
│       ├── agentcard.yaml
│       └── tools.yaml
├── gateway/
│   ├── install.yaml             # 설치 매니페스트
│   ├── runtime-mapping.yaml     # 추상→구체 매핑
│   └── mcp/
│       └── brave-search.json    # Brave Search MCP 설정
├── commands/
│   ├── setup.md                 # /market-research:setup
│   ├── help.md                  # /market-research:help
│   └── research.md              # /market-research:research
├── output/                      # 요구사항 정의서 등 산출물
│   ├── requirement-market-research.md
│   └── develop-plan.md
└── README.md                    # 사용 가이드
```

## 3. 에이전트 설계

### 3-1. researcher (MEDIUM)

| 항목 | 내용 |
|------|------|
| 역할 | 웹 검색 기반 정보 수집 전문가 |
| 티어 | MEDIUM (Sonnet) |
| 담당 Step | Step 2 (시장 트렌드), Step 3 (경쟁사), Step 4 (타겟 고객) |
| 추상 도구 | web_search, file_read, file_write |
| 금지 액션 | agent_delegate, user_interact |
| 핸드오프 | architect (분석 범위 초과 시) |

### 3-2. architect (HIGH)

| 항목 | 내용 |
|------|------|
| 역할 | 수집 정보 종합 분석 전문가 |
| 티어 | HIGH (Opus) |
| 담당 Step | Step 5 (종합 분석, SWOT) |
| 추상 도구 | file_read |
| 금지 액션 | file_write, file_delete, network_access, agent_delegate |
| 핸드오프 | writer (보고서 작성 필요 시) |

### 3-3. writer (MEDIUM)

| 항목 | 내용 |
|------|------|
| 역할 | 보고서 작성 전문가 |
| 티어 | MEDIUM (Sonnet) |
| 담당 Step | Step 6 (보고서 생성) |
| 추상 도구 | file_read, file_write |
| 금지 액션 | network_access, agent_delegate, code_execute |
| 핸드오프 | architect (분석 보완 필요 시) |

## 4. 스킬 설계

### 4-1. core (Core, 위임형)
- 시스템 전체 행동 규범 정의
- 모호한 요청의 의도 판별 및 적절한 스킬로 라우팅

### 4-2. setup (Setup, 직결형)
- Brave Search MCP 서버 설치
- CLAUDE.md에 core 스킬 라우팅 테이블 등록

### 4-3. help (Utility, 직결형)
- 사용 가능한 명령 목록 즉시 출력
- 자동 라우팅 규칙 안내

### 4-4. research (Orchestrator, 위임형)
- 시장조사 전체 워크플로우 오케스트레이션
- Phase 1: 조사 주제 수집 (사용자 입력)
- Phase 2: 정보 수집 → Agent: researcher
- Phase 3: 종합 분석 → Agent: architect
- Phase 4: 보고서 생성 → Agent: writer
- Phase 5: 검증 및 완료

## 5. Gateway 설계

### 5-1. install.yaml
- Brave Search MCP 서버 설치 (required: true)

### 5-2. runtime-mapping.yaml
- tier_mapping: 기본 4-Tier (HEAVY/HIGH→opus, MEDIUM→sonnet, LOW→haiku)
- tool_mapping: web_search → brave_web_search (MCP)
- action_mapping: 표준 액션 매핑

## 6. 공유 자원 활용

| 자원 | 출처 | 용도 |
|------|------|------|
| abra 샘플 | resources/samples/ | DMAP 플러그인 구조 참고 |
| README-plugin-template | resources/templates/plugin/ | README.md 스켈레톤 |

## 7. 외부 자원

| 자원 | 용도 | 비고 |
|------|------|------|
| Brave Search MCP | 웹 검색 | API Key 필요, setup 스킬에서 설치 |

## 8. 개발 순서

1. 플러그인 스켈레톤 생성 (.claude-plugin/, 디렉토리 구조)
2. Gateway 설정 (install.yaml, runtime-mapping.yaml, mcp/brave-search.json)
3. 에이전트 개발 (researcher, architect, writer)
4. 스킬 개발 (setup, core, help, research)
5. commands/ 진입점 생성
6. README.md 작성
