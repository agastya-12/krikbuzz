# Architecture
One Node process serves the API, the WebSocket hub, the simulator and the web client.

```mermaid
flowchart LR
  C[Web client] -->|REST| API[Express API]
  C <-->|/ws| HUB[WebSocket hub]
  SIM[Simulator, every 2.5 s] --> DB[(SQLite)]
  SIM -->|ball| HUB
  API --> DB
  API -->|chat| HUB
  HUB -->|replay after seq| DB
  API -.moderation, intent.-> LLM
  SIM -.commentary, async.-> LLM
```

## Data model
| Table | Columns |
|---|---|
| users | id, email (unique), name, pass (salted scrypt), role |
| balls | seq (primary key), game, inns, data (JSON: over, ball, batter, bowler, runs, extra, wicket, commentary, score) |
| preds | user, game, inns, over, bucket, points; unique per user, game, innings and over |
| chat | id, name, text, at |

`game` counts simulator loops, while `seq` never resets.

## Trade-offs
- **Synchronous SQLite:** replay on connect cannot interleave with live balls, but it blocks the event loop.
- **Single process:** simple, but no horizontal scaling.
- **State derived from balls:** survives restarts, at the cost of a query per ball.
- **Ask:** the model only picks an intent and code computes numbers, so the range of questions is narrow.
- **Commentary guard:** rejects digits; spelled-out numbers or wrong descriptions can pass.
- **Moderation:** if the LLM fails, only the word list applies.
- **Rate limit:** held in memory, so it resets on restart.
- **Tokens:** signed, valid 24 hours, no revocation.

## At 100,000 fans
Fan-out breaks first (100k sends per ball), then replays during mass reconnects.
Next steps: several hub instances behind a load balancer, Redis pub/sub, cached recent
balls, and buffering live balls while an asynchronous replay runs.
