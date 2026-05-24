---
description: Sell a Covered Call against shares you own — strike at or above cost basis
argument-hint: [ticker] [optional: shares=XX strike=YY dte=ZZ]
---

Use the `covered-call` skill to help the user sell a Covered Call on the ticker provided.

If no ticker is provided, ask which ticker. ALWAYS verify the user owns at least 100 shares before proceeding.

Required flow:
1. Verify Portfolio (shares ≥ 100, cost basis, current price)
2. Pick Strike (≥ cost basis, aligned with sell-target)
3. Pick Maturity (30–45 DTE default)
4. Read Greeks
5. Run pre-order checklist (5 questions)
6. Plan all 4 post-trade scenarios

User arguments: $ARGUMENTS
