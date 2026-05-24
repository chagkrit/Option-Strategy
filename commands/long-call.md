---
description: Buy a Long Call — bullish directional bet with capped risk
argument-hint: [ticker] [optional: thesis="..." dte=XX]
---

Use the `long-call` skill to design a Long Call trade on the ticker provided.

If no ticker provided, ask. ALWAYS pin down the thesis (catalyst + magnitude + timing) before recommending Strike/Maturity.

Required flow:
1. Pin Thesis (catalyst, time horizon, magnitude)
2. Choose Maturity (≥ thesis horizon + buffer)
3. Choose Strike (Delta-based; lean ITM/ATM for beginners)
4. Read Greeks (especially Theta and IV)
5. Calculate Break-Even and Implied Move (if earnings play)
6. Pre-order checklist (5 questions)
7. Position sizing (≤1–2% portfolio per trade)
8. Exit plan (profit target, thesis-broken cut, time-based cut)

User arguments: $ARGUMENTS
