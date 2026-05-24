# Greeks Cheatsheet / สรุป Greeks แบบใช้งานได้จริง

## The 4 Greeks that actually matter for retail / 4 ตัวที่ต้องรู้

### Delta (Δ) — Sensitivity to stock price
| Range | Calls | Puts |
|-------|-------|------|
| Possible values | 0 to +1 | -1 to 0 |
| ATM | ~0.50 | ~-0.50 |
| Deep ITM | 0.90+ | -0.90+ |
| Deep OTM | <0.10 | >-0.10 |

**Practical uses:**
- |Delta| ≈ probability of finishing ITM (assignment proxy for short options)
- Delta tells you the "share equivalent" of an option position
- 1 Delta-50 Call ≈ 50 shares of exposure

### Theta (Θ) — Time decay
- Always negative for long positions, positive for short
- Expressed as $/day per contract
- Accelerates in the final 30 days
- Brutal in the final week

**Rules:**
- Short positions: target 30–45 DTE for peak Theta capture
- Long positions: avoid <14 DTE unless precise catalyst
- Calculate: 7-day expected decay = Theta × 100 × 7 (approximate, accelerating)

### Vega (V) — IV sensitivity
- Positive for both long Calls and long Puts (Vega gain when IV rises)
- Negative for short positions
- $ impact per 1 IV point move = Vega × 100

**Critical use case — Earnings:**
- Pre-earnings: IV pumps → long options expensive
- Post-earnings: IV crushes → long options can LOSE despite correct direction
- This is the #1 way beginners lose on Long Call/Put earnings plays

### Gamma (Γ) — Delta's rate of change
- Highest near ATM and near expiry
- Cuts both ways — explosive payoff potential, but also fast losses
- High-Gamma short positions near expiry = risky (small moves swing P&L fast)

---

## Implied Volatility (IV)

| IV Level | Interpretation |
|----------|---------------|
| <25% | Low — options cheap, market complacent |
| 25–50% | Normal for stable large-caps |
| 50–80% | Elevated — earnings approaching, growth stock, or market stress |
| 80–100% | High — significant uncertainty |
| >100% | Very high — usually high-risk / event-driven stock |

**IV Rank (IVR):**
- IVR > 50 → consider SELLING premium (rich vol)
- IVR < 20 → consider BUYING premium (cheap vol, if you have a thesis)

---

## ITM% (Probability ITM)

Approximate assignment probability for short options:

| ITM% | Risk Level |
|------|-----------|
| <15% | Very safe, but low premium |
| 15–25% | Conservative income |
| 25–40% | Balanced |
| 40–55% | Aggressive — high premium, real assignment chance |
| >55% | Likely to be assigned |

---

## Quick Greek Reads on Common Setups

### Income-focused CSP (Sell Put)
- Target Delta: -0.10 to -0.20
- Target ITM%: 15–25%
- Target DTE: 30–45
- IV: prefer IVR > 30 for richer premium

### Ownership-focused CSP
- Target Delta: -0.30 to -0.45
- Target ITM%: 30–45%
- Strike near where you'd want to buy

### Conservative Covered Call
- Target Delta: 0.15–0.25
- Strike well above cost basis
- DTE: 30–45

### Aggressive Covered Call (sell-target hit)
- Target Delta: 0.30–0.45
- Strike at your target sell price

### Long Call (beginner)
- Lean ITM or ATM (Delta 0.50+)
- DTE ≥ thesis horizon × 2
- AVOID buying at IV peaks

### Long Put (Speculation)
- ATM or slightly OTM
- DTE ≥ thesis horizon × 2

### Long Put (Insurance)
- 5–15% OTM
- DTE = duration of danger window
- Annual hedging cost ≤ 2–4% of position value

---

## Quick warnings / คำเตือนสำคัญ

- ❌ **IV crush** before earnings can wipe out a +5% stock move on a Long Call
- ❌ **Theta** can kill a Long Option in 3–5 flat days, especially <14 DTE
- ❌ **High Gamma + short** = wild P&L swings near expiry
- ❌ **Wide bid-ask spread** = you start the trade already at a loss
- ❌ **Low Volume / Open Interest** = bad fills, slippage
