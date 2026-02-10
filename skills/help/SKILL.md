---
name: help
description: market-research 플러그인 사용 안내
user-invocable: true
---

# Help

[MARKET-RESEARCH HELP 활성화]

## 목표

market-research 플러그인의 사용 가능한 명령과 자동 라우팅 규칙을 안내함.
런타임 상주 파일(CLAUDE.md)에 라우팅 테이블을 등록하는 대신,
이 스킬이 호출 시에만 토큰을 사용하여 사용자 발견성을 제공함.

## 활성화 조건

사용자가 `/market-research:help` 호출 시 또는 "도움말", "뭘 할 수 있어", "사용법" 키워드 감지 시.

## 워크플로우

**중요: 추가적인 파일 탐색이나 에이전트 위임 없이, 아래 내용을 즉시 사용자에게 출력하세요.**

### 사용 가능한 명령

| 명령 | 설명 |
|------|------|
| `/market-research:research` | 시장조사 실행 (전체 워크플로우) |
| `/market-research:setup` | 플러그인 초기 설정 (Brave Search MCP 설치) |
| `/market-research:help` | 사용 안내 (현재 보고 있는 화면) |

### 자동 라우팅

다음과 같은 요청은 자동으로 market-research 플러그인이 처리합니다:

- "시장조사 해줘", "시장 분석", "경쟁사 분석", "SWOT 분석" → `/market-research:research`
- "market-research 설정" → `/market-research:setup`
- "도움말", "뭘 할 수 있어" → `/market-research:help`

### 시장조사 워크플로우

`/market-research:research` 실행 시 다음 단계를 순차 수행합니다:

```
Phase 1: 조사 주제 설정  ──→ 사용자 입력
Phase 2: 정보 수집       ──→ 시장 트렌드 + 경쟁사 + 타겟 고객
Phase 3: 종합 분석       ──→ SWOT 분석 + 전략적 시사점
Phase 4: 보고서 생성     ──→ 마크다운 보고서 (Mermaid 다이어그램 포함)
Phase 5: 검증 및 완료    ──→ 보고서 품질 확인
```

### 요구사항

- **Brave Search API Key**: 웹 검색을 위해 필요 (https://brave.com/search/api/)
- `/market-research:setup`으로 초기 설정 후 사용
