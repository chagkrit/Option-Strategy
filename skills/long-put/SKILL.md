---
name: long-put
description: Use this skill when the user wants to BUY a Put option — either for bearish directional bets without shorting stock, OR for portfolio insurance / downside hedging (Protective Put, Married Put, Tactical Event Hedge, Profit Lock, Disaster Hedge). Triggers include "buy put", "long put", "ซื้อ put", "hedge", "protective put", "ป้องกัน downside", "insurance สำหรับหุ้นที่ถือ", "เล่นฝั่งลง", "ล็อกกำไรด้วย put", or "อยากกัน downside แต่ไม่ขายหุ้น". NOT for selling puts (use cash-secured-put) and NOT for buying calls (use long-call).
---

# Long Put (Buy to Open Put)

## What this skill does / สกิลนี้ทำอะไร

**EN:** Help the user buy a Put — either for bearish directional speculation or portfolio insurance. Distinguish between the 5 use cases, size correctly, and plan exits.

**TH:** ช่วยผู้ใช้ซื้อ Long Put ไม่ว่าจะเก็งกำไรฝั่งลง หรือทำประกันให้พอร์ต แยกแยะ 5 รูปแบบการใช้งาน เลือกขนาดให้เหมาะสม และวางแผน Exit

---

## When to use / ใช้เมื่อไหร่

Trigger on:
- "ซื้อ Put [ticker]"
- "Buy Put [ticker]"
- "อยาก hedge พอร์ต"
- "อยากกัน downside ของ [ticker]"
- "ล็อกกำไรด้วย Put"
- "/long-put [ticker]"
- "Protective Put / Married Put / Tactical Hedge"

Do NOT use for:
- Selling Puts (income) → use `cash-secured-put`
- Buying Calls → use `long-call`

---

## Two Mental Models / สองโหมดความคิด

Long Put has **two completely different use cases**. Always clarify which one the user means before recommending anything.

### Mode A: Bearish Speculation / เก็งกำไรฝั่งลง
"I think this stock is going DOWN and I want to profit from that without shorting shares."

- Same disciplines as Long Call but inverted
- Must be right on direction + magnitude + timing
- Max loss = premium paid

### Mode B: Insurance / ทำประกัน
"I OWN this stock (or a portfolio) and I want to protect against downside without selling."

- Like buying homeowners insurance
- Cost of premium = the insurance bill
- Reduces max-pain on a crash, but eats some upside if nothing happens

---

## The 5 Insurance Variants / ประกัน 5 แบบ

### 1. Protective Put
Own shares + Buy Put below current price.
- Use when: You're holding gains and worried about a pullback
- Cost: Premium = your insurance bill
- Benefit: Sets a hard floor on losses below the strike

### 2. Married Put
Buy stock + Buy Put on the SAME day.
- Use when: Entering a new position with predefined max loss
- Like: "I want this upside but cap my downside to exactly this much"

### 3. Tactical Event Hedge
Buy short-dated Put before earnings / FDA / Fed / catalyst.
- Use when: Don't want to sell core position, but afraid of gap-down on the event
- Tip: Sell the Put right after the event — IV will crush, but the position survived

### 4. Profit Lock (House Money)
Trim some gains, use proceeds to buy a Put on the remaining position.
- Example from source: Bought NVDA at $100, now $200 → trim 20%, use $5–10/share of gains to buy a 2–4 month Put below current price
- "I want to keep upside but lock in some gains structurally"

### 5. Disaster Hedge
Buy deep OTM Puts (tail risk).
- Use when: Want protection ONLY against severe crashes, not normal pullbacks
- Cheap premium, only pays off in extreme moves
- Don't expect it to help on a -8% move; designed for -20%+ events

---

## Workflow / ขั้นตอน

### Step 1: Identify Mode / ระบุโหมด

Ask: "Are you trying to make money on a fall (speculation), or are you trying to protect existing holdings (insurance)?"

This determines everything downstream.

### Step 2A — Speculation Mode

Apply the same rigor as Long Call (direction + magnitude + timing):
- What's the bear thesis? (Earnings miss? Macro? Technical breakdown?)
- When do you expect the drop?
- How big a drop?
- Implied move check before earnings: are you betting on more than the market's price-in?

Maturity:
- 1–3 day thesis → 7–14 DTE
- 1–2 week thesis → 3–6 weeks DTE
- 1–2 month thesis → 2–4 months DTE

Strike selection:
- ATM Put — best for short, strong moves
- OTM Put — cheaper, needs larger move
- ITM Put — more expensive, behaves more like a short stock position

### Step 2B — Insurance Mode

The questions are different:
- What's the worst case you're trying to avoid?
- How much are you willing to pay in premium?
- How long is the danger window?

Strike selection for insurance:

| Strike | Cost | When it helps |
|--------|------|---------------|
| ATM Put | Highest | Helps on any drop — close to a true floor |
| 5–10% OTM | Moderate | Cushions meaningful drops (-10% to -20%) |
| 15–25% OTM | Low | Disaster hedge only — pays on tail events |

**Tip:** Most retail "insurance" buyers should look at 5–15% OTM Puts at 2–4 months DTE. ATM is often too expensive to maintain.

### Step 3: Position Sizing / ขนาด

**Speculation:**
- Same as Long Call: ≤1–2% of portfolio per trade

**Insurance:**
- Hedge ratio: full hedge (1 contract per 100 shares) vs partial (fewer contracts than full coverage)
- Partial hedging is often the sweet spot: covers a meaningful chunk of pain without making insurance unaffordable
- Annual hedging cost should typically be ≤2–4% of position value; more than that and you're insurance-poor

### Step 4: Read Greeks

For Puts:
- **Delta is NEGATIVE** (-0.40 means Put gains $0.40 for every $1 stock DROPS)
- Theta still works against you (decay)
- Vega: Puts often have positive Vega — high IV = expensive Put. Crashes spike IV (good for held Puts), normalization crushes IV.

### Step 5: Pre-Order Checklist

For Speculation Mode:
1. ✅ Bear thesis is specific (catalyst + magnitude + time)
2. ✅ Maturity ≥ thesis horizon + buffer
3. ✅ Can afford to lose 100% of premium
4. ✅ Have exit plan for both profit and stop
5. ✅ Implied move is reasonable vs your expectation

For Insurance Mode:
1. ✅ Identified the specific worst-case I'm avoiding
2. ✅ Premium cost is within my "insurance budget"
3. ✅ Maturity covers the danger window
4. ✅ I'm OK paying this premium even if nothing happens
5. ✅ Hedge ratio matches my comfort level

### Step 6: Exit Plan

**Speculation:**
- Take profits at 50–100% gain on short-dated, or scale out
- Cut at thesis-broken
- Don't let it expire — exit before final week if not deep ITM

**Insurance:**
- If event passes uneventfully → Put will decay; sell remaining time value
- If crash happens → Put rips, you choose: close for cash (lock the hedge profit) or hold to expiry (full protection)
- Don't hold OTM Puts to expiry hoping for a crash — sell before Theta vaporizes them

---

## Cost of Insurance / ต้นทุนของการทำประกัน

Insurance is NOT free. Annualized cost of a continuous 5% OTM Put hedge on liquid US equities is roughly 3–6% per year. Over a decade, that drag is significant.

**The honest framing for the user:**
"You're paying X% of your position per year to sleep better at night. If the market goes up flat for 3 years, you'll be down ~3X% from the hedge. Is that trade worth it? For some people, yes. For others, no. Be honest with yourself."

---

## What NOT to do / สิ่งที่ห้ามทำ

- ❌ Buy Puts during a crash already in progress (IV is sky-high — you're paying premium peak)
- ❌ Hold OTM Puts to expiry "in case"
- ❌ Hedge with non-correlated tickers (SPY Put on a small-cap holding doesn't protect well)
- ❌ Forget that insurance also has time decay
- ❌ Buy Puts as "directional" without clear bear thesis

---

## Reference

- `references/glossary.md`
- `references/greeks-cheatsheet.md`
- `references/checklist-before-order.md`
