# JarvisMini

**English** | [한국어](README.ko.md)

A desktop office assistant built on **Google ADK 2.0** graph workflows. A pet character lives in a small desktop widget: ask it about bus arrivals, directions, lunch, or your calendar, and it routes the question to the right sub-agent. Your PC activity feeds the pet's EXP and stress, so it grows with your work rhythm.

## Features

| Feature | How it works |
|---|---|
| Bus arrivals | Seoul bus API. The agent asks a follow-up question when the stop is unclear |
| Directions | Kakao Map place search and web directions link |
| Lunch | Random draw, then a Tavily (MCP) search for restaurants near the office |
| Calendar | Google Calendar events, with a confirm step before setting a reminder |
| Wellness and chat | Wellness coach and general chat agents |
| Pet care | Each answer and your PC activity update the pet's EXP and stress |

## How the Chat Graph Works

The chat tab runs `pet_chat_workflow` ([`src/agent/pet_agent.py`](src/agent/pet_agent.py)), one `google.adk.Workflow` that links LLM sub-agents and plain nodes with edges.

```mermaid
flowchart TB
  START([START]) --> init[init_node]
  init --> rdec[router_decide_node<br/>keyword or LLM]
  rdec --> rfin[router_finalize_node<br/>optional confirm]
  rfin --> fork{route}
  fork --> lunch[lunch_agent]
  fork --> cal[calendar_agent]
  fork --> other[bus / wellness / navigation / general]
  lunch --> ld[lunch_draw_node]
  ld --> lrs[lunch_restaurant_search_node<br/>Tavily]
  lrs --> pp[post_process_node]
  cal --> cr[calendar_reminder_node<br/>HITL or passthrough]
  cr --> cfin[calendar_finalize_node]
  cfin --> pp
  other --> pp
  pp --> care[pet_care_node]
  care --> endn([end_node])
```

- **Router** ([`src/agent/router.py`](src/agent/router.py)): If keywords or station names match, the route is set directly with no confirmation. Otherwise an LLM guesses the route and asks the user to confirm. A short yes keeps the guess; anything else is re-classified.
- **Sub-agents** (ADK `Agent` + `FunctionTool`): `bus_agent`, `lunch_agent`, `calendar_agent`, `navigation_agent`, `wellness_coach`, `general_chat_agent`. The router's route string must match `Agent.name`.
- **Plain nodes** (no LLM): input normalization, reward policy, DB update, and final message (`init_node`, `post_process_node`, `pet_care_node`, `end_node`).
- **Two HITL styles**: Lunch, calendar, and router nodes `yield RequestInput` inside the workflow. The bus agent's `ask_user_tool` instead runs a `GetInput` node from inside a tool ([`src/agent/hitl.py`](src/agent/hitl.py)), so the LLM can ask a question mid-call.

The tab buttons (status, bus, directions, lunch, calendar) use a separate graph workflow ([`src/workflow/agent.py`](src/workflow/agent.py)) for one-shot actions and fast responses. Both paths end in the same pet EXP/stress update.

## Quick Start

Requires Python 3.11+, [uv](https://docs.astral.sh/uv/), and Docker (for PostgreSQL). On macOS, `pynput` needs Accessibility permission.

```bash
cp .env.example .env                                  # set GOOGLE_API_KEY and others
docker compose -f docker/docker-compose.yaml up -d db
uv sync
uv run python -m src.main --mode init-db              # create schema and tables
uv run python -m src.main --mode seed                 # add a test user
uv run python -m src.main --mode desktop --user-id 1  # open the widget
```

Most external APIs are optional. Without keys, bus and place search fall back to mock data, and restaurant search is skipped.

## Run Modes

| Mode | Command | Description |
|---|---|---|
| `desktop` (default) | `--mode desktop --user-id 1` | Native window with pywebview. Options: `--on-top`, `--frameless`, `--width/--height` |
| `web` | `--mode web --user-id 1` | Opens the FastAPI widget in a browser tab. Works without pywebview |
| `scheduler` | `--mode scheduler` | Runs system monitor, bus alerts, and pet stress decay on a schedule (APScheduler) |
| `seed` | `--mode seed --channel C123` | Adds a test user |
| `init-db` | `--mode init-db` | Ensures schema and tables |

## Project Structure

```
src/
├── agent/          Chat workflow, router, sub-agents, tools, HITL nodes
├── mcp_servers/    Tavily FastMCP server (started over stdio)
├── workflow/       Graph workflow for tab-button actions
├── tools/          External API clients (bus, map, calendar), system monitor, pet logic
├── db/, schema/    PostgreSQL models
├── ui/             FastAPI widget and templates
├── scheduler.py    Background jobs
└── main.py         Entry point (run modes)
docker/             PostgreSQL compose file
```
