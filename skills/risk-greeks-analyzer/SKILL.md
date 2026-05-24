---
name: risk-greeks-analyzer
description: Use this skill when the user wants to analyze the Greeks (Delta, Gamma, Theta, Vega), Implied Volatility, ITM%, assignment risk, or any risk-related metric of a specific option contract or chain. Triggers include "analyze greeks", "ดู greeks", "อ่าน option chain", "Delta of X", "Theta decay", "IV crush risk", "assignment probability", "what's the risk on this trade", "ความเสี่ยงของ contract นี้", or any deep dive on quantitative option risk before pulling the trigger.
---

# Risk & Greeks Analyzer

## What this skill does / สกิลนี้ทำอะไร

**EN:** Deep-dive analysis of a specific option contract's risk profile — Greeks decomposition, assignment probability, IV crush exposure, Theta burn rate, max loss, and how each factor affects P&L under different scenarios.

**TH:** วิเคราะห์ความเสี่ยงของ Option contract เฉพาะตัวอย่างละเอียด — แยกแยะ Greeks, โอกาสถูก Assign, ความเสี่ยง IV crush, อัตราการสูญเสียจาก Theta, Max Loss และผลกระทบของแต่ละปัจจัยใน scenario ต่างๆ

---

## When to use / ใช้เมื่อไหร่

Trigger on:
- "Analyze the Greeks for [ticker] [strike] [expiry]"
- "ดู Greeks ของ [ticker]"
- "อ่าน Option Chain"
- "What's my assignment risk on this CSP?"
- "How fast will Theta eat this?"
- "IV crush risk before earnings"
- "Max loss / Max gain analysis"

Do NOT use for:
- Picking a strategy → use `strategy-selector`
- Designing a full trade → use the specific strategy skill (CSP, CC, etc.)

---

## The 4 Critical Greeks for Retail / Greeks 4 ตัวที่สำคัญ

### 1. Delta (Δ)

**What it is:** How much the option price moves per $1 move in the underlying stock.

**Range:**
- Calls: 0 to +1
- Puts: -1 to 0

**Use as assignment probability proxy:**
- Short Put with Delta -0.20 ≈ 20% chance of being assigned
- Short Call with Delta +0.30 ≈ 30% chance of being called away

**Decision rules:**
- For income-focused short options: target |Delta| 0.10–0.25
- For ownership-focused short Puts: target |Delta| 0.30–0.45
- For Long Calls/Puts: prefer Delta 0.50+ (ITM/ATM) for beginners

### 2. Gamma (Γ)

**What it is:** How much Delta changes per $1 move in the underlying.

**Behavior:**
- Highest near ATM and near expiry
- Cuts both ways — amplifies gains AND losses

**Use:**
- Avoid high-Gamma short positions near expiry (P&L gets volatile fast)
- For Long buyers, high Gamma = explosive payoff potential but tough to manage

### 3. Theta (Θ) — The Seller's Friend

**What it is:** Daily $ decay of the option's value as time passes.

**Example:** Theta = -0.07 means the option loses $7/day per contract (since 1 contract = 100 shares).

**Behavior:**
- Accelerates in the final 30 days
- Brutal in the last week
- Long buyers HATE Theta; Short sellers LOVE Theta

**Use:**
- Short positions: target 30–45 DTE to capture peak Theta acceleration
- Long positions: avoid <14 DTE unless you have a precise catalyst

### 4. Vega (V)

**What it is:** Option price change per 1% change in Implied Volatility.

**Example:** Vega = 0.08, IV drops 5 points → option loses $0.08 × 5 = $0.40 per contract from Vega alone.

**Behavior:**
- Highest in long-dated and ATM options
- IV typically PUMPS before earnings/catalysts and CRUSHES after

**Use:**
- Don't BUY long-dated options at IV peaks (Vega punishment when IV normalizes)
- DO short options at high IV (collect richer premium, benefit from IV crush)

---

## Implied Volatility (IV) — The Hidden Driver / ตัวขับเคลื่อนที่ซ่อนอยู่

**What it is:** Market's forecast of future volatility, baked into option prices.

**Read it as:**
- High IV (>50% for large caps, >80% for growth stocks) = expensive options, market expects big moves
- Low IV (<25%) = cheap options, market is complacent

**Critical concepts:**

| Concept | What it means |
|---------|---------------|
| **IV Rank (IVR)** | Current IV vs its 52-week range. IVR 80 = near top of recent range |
| **IV Percentile** | % of days IV has been BELOW current level |
| **IV Crush** | Sharp drop in IV right after a known event (earnings) |
| **Implied Move** | Expected stock move price-in by options ≈ (ATM Call + ATM Put) / Stock Price |

**Rules of thumb:**
- IV > 100% on a stock usually signals it's risky / event-driven
- IV Rank > 50 = consider SELLING premium
- IV Rank < 20 = consider BUYING premium (if you have a directional view)
- Always check IV before earnings — buying calls at peak IV is a classic beginner mistake

---

## ITM% / Probability ITM / โอกาสจบในเงิน

**What it is:** Exchange's estimated probability the option finishes In-The-Money at expiry.

For short Puts/Calls, this is approximately your **assignment probability**.

**Decision rules:**
- ITM% < 25% → relatively safe short option
- ITM% 25–40% → balanced risk/reward
- ITM% > 40% → high assignment likelihood

**Caveat:** It's a model estimate, not a guarantee. Don't bet the farm on a 15% ITM% being "safe."

---

## Sample Greeks Read (from source guide — RKLB $50 Put, 33 DTE)

```
Strike: $50 Put
DTE: 33
Premium: $2.18 (Bid)
─────────────────────────────────
Delta:  -0.2003   → ~20% chance of assignment
Theta:  -0.0713   → loses $7.13/day per contract
IV:     93.80%    → very high — Premium is rich but stock is volatile
ITM%:   29.04%    → 29% chance of finishing ITM
─────────────────────────────────
Read: This is a balanced setup for someone who would be OK
owning RKLB at $50 (effective cost $47.82 after Premium).
The high IV (93.80%) means premium is generous, BUT also means
the stock can swing hard — review your tolerance for big swings.
```

---

## Risk Decomposition Workflow / ขั้นตอนวิเคราะห์ความเสี่ยง

When the user asks "analyze this option," walk through:

### Step 1: Identify Position Type
- Long Call / Long Put / Short Call / Short Put?
- Naked or covered/secured?

### Step 2: Compute Max Loss / Max Gain
- **Long Call:** Max loss = Premium paid. Max gain = unlimited (theoretical)
- **Long Put:** Max loss = Premium paid. Max gain = Strike × 100 − Premium
- **Short Put (CSP):** Max loss = (Strike − 0) × 100 − Premium received. Max gain = Premium
- **Short Call (CC):** Max loss = (∞ − Strike) × 100 − Premium (capped by stock at 0 on naked, but CC has shares)
- **Short Call NAKED:** Max loss = unlimited. DO NOT recommend.

### Step 3: Theta Burn Rate
- Daily decay = Theta × 100
- 7-day projected decay = Theta × 100 × 7 (approximation; accelerates over time)
- "If stock stays flat for a week, you lose ≈ $X from Theta alone"

### Step 4: IV Sensitivity
- Vega × 100 × ΔIV = $ impact per 1 IV point move
- Frame: "If IV drops 5 points, this position loses ≈ $X from Vega"

### Step 5: Scenario Analysis
Build 3 scenarios:
- Stock unchanged, 1 week elapsed
- Stock moves +5%, 1 week elapsed
- Stock moves -5%, 1 week elapsed

For each, estimate P&L using Delta + Theta (rough, not exact).

### Step 6: Output Risk Summary

```
═══════════════════════════════════════
RISK SUMMARY: [Ticker] [Strike] [Type] [Expiry]
═══════════════════════════════════════

Position direction: [Bullish / Bearish / Neutral seller]
Max Loss: $X
Max Gain: $X
Theta Burn (7 days flat): $X
Vega Risk (5 pt IV drop): $X
Assignment Probability: X% (from Delta/ITM%)

KEY RISKS:
1. [Top risk specific to this position]
2. [Second risk]
3. [Third risk]

WATCH FOR:
- [Specific event/level/date]
- [IV behavior trigger]

EXIT SUGGESTIONS:
- Take profit at: [level / %]
- Cut losses at: [level / %]
- Reassess at: [DTE threshold]
```

---

## Common Greek Misreadings / การอ่าน Greeks ผิดที่พบบ่อย

1. ❌ "Delta 0.20 = I'll make 20% if I'm right" — NO. Delta = sensitivity per $1 move
2. ❌ "Theta will always cost me" — Theta is your FRIEND when SHORT
3. ❌ "Low IV = bad" — Low IV = cheap to BUY options
4. ❌ "High Premium = good trade" — High Premium usually = high risk
5. ❌ "ITM% 15% means it's safe" — Black swans happen; don't oversize

---

## Reference

- `references/glossary.md` — All option terms
- `references/greeks-cheatsheet.md` — Quick reference card
