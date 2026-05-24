---
description: Buy a Long Put — bearish bet OR portfolio insurance (clarify mode first)
argument-hint: [ticker] [optional: mode=hedge|speculate]
---

Use the `long-put` skill to design a Long Put trade.

If no ticker provided, ask. CRITICAL: clarify Mode A (bearish speculation) vs Mode B (insurance / hedge) before recommending anything — they have completely different mechanics.

Required flow:
1. Identify Mode (Speculation vs Insurance — 5 variants)
2. For Speculation: bear thesis (catalyst + magnitude + timing); for Insurance: identify worst-case to avoid
3. Choose Maturity (≥ thesis/danger window)
4. Choose Strike (ATM/OTM based on goal)
5. Read Greeks (negative Delta, positive Vega)
6. Position sizing
7. Pre-order checklist
8. Exit plan (different for speculation vs insurance)

User arguments: $ARGUMENTS
