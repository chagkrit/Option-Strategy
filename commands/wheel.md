---
description: Run The Wheel Strategy — CSP → Assignment → Covered Call → Called Away → repeat
argument-hint: [ticker] [optional: stage=csp|assigned|cc|called_away]
---

Use the `wheel-strategy` skill to orchestrate the full Wheel cycle.

If no ticker provided, ask. If no stage provided, ask which stage of the wheel the user is currently in (or starting fresh).

Required flow:
1. Pre-Wheel Stock Screening (5 must-haves, 5 disqualifiers)
2. Capital allocation check (≤25% per wheel; cash buffer)
3. Execute current leg (CSP or CC) — defer to specific skill
4. Track effective cost basis after each premium
5. Plan transitions between legs
6. Maintain ledger of premiums + cycle P&L

User arguments: $ARGUMENTS
