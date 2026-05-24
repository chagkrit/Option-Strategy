---
name: strategy-selector
description: Use this skill when the user is unsure WHICH option strategy fits their situation, or asks for help choosing between Cash-Secured Put, Covered Call, Long Call, Long Put, or the Wheel. Triggers include "which strategy should I use", "ควรใช้ strategy ไหน", "เลือกกลยุทธ์", "what option strategy fits", "I'm bullish/bearish what should I do", "อยากเก็บ premium แต่ไม่รู้เริ่มยังไง", "/strategy-select", or any decision-tree question about option strategy choice. Routes to the right specific skill once chosen.
---

# Strategy Selector

## What this skill does / สกิลนี้ทำอะไร

**EN:** A Socratic decision tree that asks the user 4–6 short questions and recommends the most appropriate option strategy (or recommends NO trade / "stay flat"). Hands off to the specific strategy skill once chosen.

**TH:** Decision tree แบบ Socratic ที่ถามผู้ใช้ 4–6 คำถามสั้นๆ แล้วแนะนำกลยุทธ์ Option ที่เหมาะที่สุด (หรืออาจแนะนำว่า "ยังไม่ควรเทรด") พร้อมส่งต่อไปยังสกิลเฉพาะเมื่อเลือกแล้ว

---

## When to use / ใช้เมื่อไหร่

Trigger on:
- "Which option strategy fits my view?"
- "ควรใช้ Option แบบไหนดี"
- "ไม่รู้จะเริ่มยังไง"
- "/strategy-select"
- "/strategy-select [ticker]"
- "I'm bullish on X — Long Call or CSP?"
- "อยาก hedge แต่ไม่รู้เลือกอะไร"

Do NOT use for:
- User already knows the strategy → use that specific skill
- Detailed Greeks analysis → use `risk-greeks-analyzer`

---

## Decision Tree / ผังการตัดสินใจ

### Question 1: What's your market view on this ticker?

| User says | Lean toward |
|-----------|-------------|
| "Strongly bullish, expect a big move soon" | **Long Call** |
| "Moderately bullish, OK to own at a discount" | **Cash-Secured Put** |
| "Neutral / sideways" | **Cash-Secured Put** or **Covered Call** (depending on shares owned) |
| "Bearish — expecting a drop" | **Long Put** |
| "Worried about a crash but want to hold" | **Long Put (Protective)** |
| "No strong view" | **No trade — stay flat** |

### Question 2: Do you own the underlying stock?

| Position | Implication |
|----------|-------------|
| Own 100+ shares | **Covered Call** is on the table; **Protective Put** is possible |
| Own <100 shares | Need to buy more or skip CC; CSP or directional plays still work |
| No shares | Long Call / Long Put / CSP are options |
| Short shares | Long Call as a hedge possible |

### Question 3: What's your time horizon?

| Horizon | Implication |
|---------|-------------|
| Days (event-driven) | Short-dated Long Call/Put with event setup |
| 2–8 weeks | The sweet spot for most strategies (30–45 DTE) |
| Months | LEAPS or longer-dated; or income strategies on rolling cycles |
| Years (passive) | Probably just own the stock; Wheel for ongoing income |

### Question 4: What's your primary goal?

| Goal | Best fit |
|------|----------|
| **Generate income** from cash or holdings | **CSP** (cash) or **CC** (shares) or **Wheel** (continuous) |
| **Leverage upside** with limited risk | **Long Call** |
| **Hedge downside** on a position | **Long Put (Protective)** |
| **Speculate on a fall** | **Long Put** |
| **Lock in profits** while keeping exposure | **Long Put (Profit Lock)** |
| **Acquire shares at a discount** | **CSP** at the price you want to pay |

### Question 5: Capital and risk tolerance?

| Situation | Filter |
|-----------|--------|
| <$5,000 capital | Limit to Long Call / Long Put (small contracts) or CSP on cheap stocks |
| Don't want to lose >1–2% per trade | Long Call / Long Put with strict position sizing |
| Can stomach assignment | CSP / Wheel are fine |
| Need predictable income | Wheel or CC, NOT directional bets |

### Question 6 (sanity check): Are you trading from FOMO?

If the user mentions:
- "Everyone's making money on this"
- "Don't want to miss this rally"
- "Just want to YOLO a small amount"

→ **Recommend stepping back.** Suggest paper-trading first or waiting for a clearer setup. Refuse to optimize a FOMO trade.

---

## Recommendation Matrix / ตารางสรุป

| Your view | Own shares? | Goal | → Strategy |
|-----------|------------|------|-----------|
| Bullish, big move | No | Leverage upside | **Long Call** |
| Bullish, gradual | No, OK to buy | Income + ownership | **Cash-Secured Put** |
| Neutral | No | Income | **Cash-Secured Put** |
| Neutral | Yes (100+) | Income | **Covered Call** |
| Bullish + Neutral mix | Cycling | Continuous income | **Wheel Strategy** |
| Bearish | No | Profit on fall | **Long Put** |
| Bullish long-term, scared short-term | Yes | Protect gains | **Protective Long Put** |
| No clear view | Any | Anything | **Don't trade — wait** |

---

## Output Format / รูปแบบการตอบ

After the Q&A, provide:

```
═══════════════════════════════════════
RECOMMENDED STRATEGY: [Strategy Name]
═══════════════════════════════════════

Why this fits:
- [Match between user view + position + goal]
- [Risk profile]
- [Capital efficiency]

Why NOT [next-best alternative]:
- [Specific reason this doesn't fit as well]

Next step:
- Use the `[skill-name]` skill to design the trade
- Or run `/[command]` directly

Risks to remember:
- [Top 2-3 risks specific to this strategy]
```

---

## Hand-off / ส่งต่อ

Once a strategy is selected, route to the right skill:

| Recommendation | Hand off to |
|---------------|-------------|
| Cash-Secured Put | `cash-secured-put` skill (`/csp`) |
| Covered Call | `covered-call` skill (`/cc`) |
| Long Call | `long-call` skill (`/long-call`) |
| Long Put | `long-put` skill (`/long-put`) |
| Wheel Strategy | `wheel-strategy` skill (`/wheel`) |
| Greeks deep dive | `risk-greeks-analyzer` skill |

---

## Special Cases / กรณีพิเศษ

### "I'm not sure, just give me your best guess"
Push back politely. Strategy selection is the most important decision in options. Without a clear view, the user shouldn't trade. Suggest:
- Paper-trade for a month
- Write down a thesis before opening a trade
- Start with the Wheel on a high-quality stock for educational consistency

### "Can I do multiple at once?"
Yes — common combinations:
- **CSP + Long Put hedge** = limited-loss CSP
- **Covered Call + Protective Put = Collar** (advanced)
- **Wheel on multiple uncorrelated tickers** = diversified income

But beginners should master ONE strategy at a time first.

### "What about advanced strategies like Iron Condor, Spreads, Straddles?"
Currently OUT OF SCOPE for this plugin. Start with the four basics + Wheel. Master those before moving to multi-leg strategies. Suggest the user learn elsewhere if they're ready for that.

---

## Reference

- `references/glossary.md`
- `references/greeks-cheatsheet.md`
- `references/wheel-playbook.md`
- `references/checklist-before-order.md`
