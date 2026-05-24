---
description: Sell a Cash-Secured Put — disciplined workflow with strike/maturity/Greeks/checklist
argument-hint: [ticker] [optional: strike=XX dte=YY]
---

Use the `cash-secured-put` skill to walk the user through selling a Cash-Secured Put on the ticker provided in the arguments.

If no ticker is provided, ask which ticker the user wants to sell a Put on.

Required flow:
1. Verify intent (income vs ownership focused)
2. Pick Maturity (30–45 DTE recommended)
3. Pick Strike (based on Delta target)
4. Read Greeks (Delta, Theta, IV, ITM%)
5. Run pre-order checklist (5 questions)
6. Plan all 4 post-trade scenarios

User arguments: $ARGUMENTS
