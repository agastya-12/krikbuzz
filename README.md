# Krikbuzz Live
Real-time match centre for a simulated cricket match.

Live link: https://krikbuzz-qw0d.onrender.com

## Setup
Needs Node 22.13+.

    npm install
    cp .env.example .env      # Windows: copy .env.example .env
    npm start

Open http://localhost:3000. Without the `LLM_` values you get template commentary,
keyword-based Ask and word-list moderation. Overs in the API are numbered from 1.

## Test logins
Demo-only accounts, created at startup from the environment variables.

| Role | Email | Password |
|---|---|---|
| Fan | fan@krikbuzz.test | fan-demo-2026 |
| Admin | admin@krikbuzz.test | admin-demo-2026 |

## Feature status
| Item | Status |
|---|---|
| M1 auth and roles | Done |
| M2 sequenced balls and scoreboard | Done |
| M3 realtime and replay | Done; 50-client, 1 s target not load-tested |
| M4 predictions and leaderboard | Done; first over of an innings has only a ~2.5 s window |
| M5 chat, rate limit, moderation | Done; AI moderation needs an LLM key |
| M6 commentary and Ask | Done; checked with a live LLM key, free-tier limits apply |
| M7 product quality | Basic |
| Contract and unit tests | Not done |
| G1 Redis, G2 innings summary, bonuses | Not done |

## AI usage log
- 27 Dec 2026: Claude (Anthropic) generated the server, web client, configuration and docs from the problem statement.
- Claude ran a smoke test of auth, predictions, chat limits, Ask, admin simulate and WebSocket ordering. It did not cover the browser UI, a real LLM key or scoring after an over.
- Claude gave setup, testing and Git instructions.
- My own checks and changes: I ran the app locally on Windows, pushed it to GitHub, deployed it on Render and, with Claude's help, fixed a missing web page. I tested login, predictions, chat and Ask.

See ARCHITECTURE.md for the design.
