---
description: Socratic decision tree to pick the right option strategy for your view + position
argument-hint: [optional: ticker] [optional: view=bullish|bearish|neutral|hedge]
---

Use the `strategy-selector` skill to run the Socratic decision tree.

Ask the user 4–6 short questions:
1. Market view on the ticker (bullish/bearish/neutral/hedge/none)
2. Position state (shares owned, cash available)
3. Time horizon (days/weeks/months/years)
4. Primary goal (income/leverage/hedge/speculate/acquire)
5. Capital and risk tolerance
6. Sanity check for FOMO

Then output a clear recommendation with:
- Recommended strategy
- Why it fits
- Why NOT the alternatives
- Hand-off to the specific skill (CSP, CC, Long Call, Long Put, Wheel)
- Top 2–3 risks to remember

If unclear or FOMO-driven → recommend NO trade.

User arguments: $ARGUMENTS
