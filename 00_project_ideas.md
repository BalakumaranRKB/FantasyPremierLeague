# FPL Agentic AI: Project Ideas

Written: 15 Nov 2026

## Why this project

The aim is to learn agentic AI (LangChain, LangGraph, tool calling, streaming, checkpointing and memory, A2A, and later cloud deployment) by building on a topic I enjoy: the English Premier League and Fantasy Premier League (FPL).

FPL suits this well. The data is free, it changes every week, and the game itself is a scoreboard that shows whether the system is any good.

## The ideas, simplest first

### 1. FPL question-answering agent (starter) - STARTING HERE
A single agent with a handful of tools that wrap the FPL API. It answers questions like "best midfielders under 7.0m with easy fixtures over the next five gameweeks".
Teaches: tool calling and the basic agent loop.

### 2. Gameweek advisor for my own team (classic multi-agent build)
Give it a team ID. A supervisor hands the work to specialists and combines their findings into transfer, captain and bench recommendations.
- Fixtures agent: rates upcoming difficulty.
- Form agent: looks at recent points, minutes and xG.
- News agent: searches the web for injuries and press conference updates.
- Price agent: flags likely price rises and falls.

Teaches: parallel branches, shared state, a human approval step.

### 3. Captaincy debate
Two agents argue for different captain picks and a judge agent decides.
Teaches: the debate and critic patterns.

### 4. Mini-league rival scout
Pulls my mini-league, finds where my team differs from my rivals', and writes a weekly report on who is gaining on me and why.
Teaches: scheduled runs, report generation.

### 5. Prediction plus optimiser
A regular ML model predicts next-week points. A linear programming solver (for example PuLP) picks the best squad under the budget and club limits. The agent orchestrates both and explains the result.
Lesson: LLMs are poor at predicting numbers. Their job is to call the right tools and reason over the outputs.

### 6. Self-reviewing agent with memory
After each gameweek it compares its advice with what actually happened and stores the lessons for next time.
Teaches: long-term memory and evaluation.

## Learning roadmap

| Stage | What I build | What I learn |
|---|---|---|
| 1 | Q&A agent with a few FPL tools | Tool calling, the agent loop, token streaming |
| 2 | The same agent rebuilt by hand as a StateGraph | Nodes, edges, state, conditional routing |
| 3 | Add a checkpointer (in-memory, then SQLite) | Threads, resuming a conversation, memory |
| 4 | Split into a supervisor plus specialist agents | Multi-agent orchestration, parallel branches, streaming from subgraphs |
| 5 | Approval step before a recommendation is final | Interrupts and human-in-the-loop |
| 6 | Run one specialist as a separate service, call it over A2A | The A2A protocol, agent cards |
| 7 | Deploy (FastAPI or LangGraph's server, Postgres checkpointer) | Cloud deployment, durable state |

## Data sources

- FPL API. Base URL: https://fantasy.premierleague.com/api/
  - bootstrap-static/ (all players, teams, gameweeks)
  - fixtures/
  - element-summary/{player_id}/
  - entry/{team_id}/event/{gw}/picks/
  - leagues-classic/{league_id}/standings/
- Historical seasons: the vaastav/Fantasy-Premier-League repository on GitHub (needed for idea 5).
- Underlying stats: Understat for xG and xA.

## Notes on using the FPL API

- It is unofficial and undocumented, but public. The read endpoints need no key or login. It is the same feed the FPL website uses.
- The real risk is breakage: fields and paths can change between seasons with no notice.
- No rate limit is published, so be gentle. Cache bootstrap-static (about 1.8 MB) and reuse it.
- Keep all API calls in one module, so a breakage means fixing one file.
- Read-only. No FPL password in the system, no automated transfers.
- If this ever goes public or commercial, read FPL's terms first.

## Note on tutorials

LangGraph is on version 1.x. The old create_react_agent prebuilt is deprecated in favour of LangChain's create_agent, so skip guides that use the old one.
