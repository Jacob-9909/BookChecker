# JarvisMini

[English](README.md) | **한국어**

**Google ADK 2.0** 그래프 워크플로 기반 데스크톱 업무 비서입니다. 작은 데스크톱 위젯 속 펫 캐릭터에게 버스 도착, 길찾기, 점심, 일정을 물으면 질문에 맞는 Sub-agent로 연결해 줍니다. PC 활동량이 펫의 EXP와 스트레스에 반영되어 업무 리듬에 따라 함께 성장합니다.

> "나의 업무 리듬과 개발 성향을 이해하고 함께 성장하는 반려 비서."

## 주요 기능

| 기능 | 동작 |
|---|---|
| 버스 도착 | 서울시 버스 API. 정류소가 불분명하면 에이전트가 되묻습니다 |
| 길찾기 | 카카오맵 장소 검색과 웹 길찾기 링크 |
| 점심 | 랜덤 추첨 후 Tavily(MCP)로 회사 근처 맛집 검색 |
| 일정 | Google Calendar 일정 조회, 알림 설정 전 확인 단계 |
| 웰니스·잡담 | 웰니스 코치와 일반 대화 에이전트 |
| 펫 케어 | 답변과 PC 활동이 펫 EXP·스트레스를 갱신 |

## 대화 그래프 구조

대화 탭은 `pet_chat_workflow`([`src/agent/pet_agent.py`](src/agent/pet_agent.py))로 동작합니다. LLM Sub-agent와 일반 노드를 하나의 `google.adk.Workflow` 엣지로 묶은 그래프입니다.

```mermaid
flowchart TB
  START([START]) --> init[init_node]
  init --> rdec[router_decide_node<br/>키워드 또는 LLM]
  rdec --> rfin[router_finalize_node<br/>확인 생략 가능]
  rfin --> fork{route}
  fork --> lunch[lunch_agent]
  fork --> cal[calendar_agent]
  fork --> other[bus / wellness / navigation / general]
  lunch --> ld[lunch_draw_node]
  ld --> lrs[lunch_restaurant_search_node<br/>Tavily]
  lrs --> pp[post_process_node]
  cal --> cr[calendar_reminder_node<br/>HITL 또는 패스스루]
  cr --> cfin[calendar_finalize_node]
  cfin --> pp
  other --> pp
  pp --> care[pet_care_node]
  care --> endn([end_node])
```

- **라우터** ([`src/agent/router.py`](src/agent/router.py)): 키워드나 역명이 맞으면 확인 없이 바로 route를 정합니다. 아니면 LLM이 route를 추정하고 사용자에게 확인을 받습니다. 짧은 긍정이면 추정값을 쓰고, 그 외에는 다시 분류합니다.
- **Sub-agent** (ADK `Agent` + `FunctionTool`): `bus_agent`, `lunch_agent`, `calendar_agent`, `navigation_agent`, `wellness_coach`, `general_chat_agent`. 라우터의 route 문자열이 `Agent.name`과 같아야 합니다.
- **일반 노드** (LLM 없음): 입력 정규화, 보상 정책, DB 반영, 최종 메시지 (`init_node`, `post_process_node`, `pet_care_node`, `end_node`).
- **두 가지 HITL 방식**: 점심·캘린더·라우터 노드는 워크플로 안에서 `yield RequestInput`을 씁니다. 버스 에이전트의 `ask_user_tool`은 툴 안에서 `GetInput` 노드를 실행([`src/agent/hitl.py`](src/agent/hitl.py))해 LLM이 호출 도중 되물을 수 있게 합니다.

탭 버튼(상태, 버스, 길찾기, 점심, 일정)은 별도 그래프 워크플로([`src/workflow/agent.py`](src/workflow/agent.py))로 단발 액션을 빠르게 처리합니다. 두 경로 모두 같은 펫 EXP·스트레스 갱신으로 끝납니다.

## 빠른 시작

Python 3.11 이상, [uv](https://docs.astral.sh/uv/), Docker(PostgreSQL용)가 필요합니다. macOS에서 `pynput`을 쓰려면 접근성 권한이 필요합니다.

```bash
cp .env.example .env                                  # GOOGLE_API_KEY 등 입력
docker compose -f docker/docker-compose.yaml up -d db
uv sync
uv run python -m src.main --mode init-db              # 스키마·테이블 생성
uv run python -m src.main --mode seed                 # 테스트 사용자 주입
uv run python -m src.main --mode desktop --user-id 1  # 위젯 실행
```

외부 API는 대부분 선택입니다. 키가 없으면 버스·장소 검색은 mock 데이터로 동작하고 맛집 검색은 건너뜁니다.

## 실행 모드

| 모드 | 명령 | 설명 |
|---|---|---|
| `desktop` (기본) | `--mode desktop --user-id 1` | pywebview 네이티브 창. 옵션: `--on-top`, `--frameless`, `--width/--height` |
| `web` | `--mode web --user-id 1` | FastAPI 위젯을 브라우저 탭으로 열기. pywebview 없이 동작 |
| `scheduler` | `--mode scheduler` | 시스템 모니터, 버스 알림, 펫 스트레스 감소를 주기 실행 (APScheduler) |
| `seed` | `--mode seed --channel C123` | 테스트 사용자 주입 |
| `init-db` | `--mode init-db` | 스키마·테이블 보장 |

## 프로젝트 구조

```
src/
├── agent/          대화 워크플로, 라우터, Sub-agent, 툴, HITL 노드
├── mcp_servers/    Tavily FastMCP 서버 (stdio로 자동 기동)
├── workflow/       탭 버튼용 그래프 워크플로
├── tools/          외부 API 클라이언트(버스, 지도, 캘린더), 시스템 모니터, 펫 로직
├── db/, schema/    PostgreSQL 모델
├── ui/             FastAPI 위젯과 템플릿
├── scheduler.py    백그라운드 작업
└── main.py         엔트리 포인트 (실행 모드)
docker/             PostgreSQL compose 파일
```
