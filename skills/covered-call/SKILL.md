---
name: covered-call
description: Use this skill when the user wants to sell a Covered Call (CC / Sell Call) against shares they already own (must hold 100+ shares per contract) to generate income. Triggers include "covered call", "sell call against my shares", "ขาย covered call", "เก็บ premium จากหุ้นที่ถือ", "อยากเอาหุ้นที่มีอยู่มาขาย call", "income จากหุ้นที่ถือ", "wheel step 2", or selling a call on a ticker the user owns. NOT for naked calls (not supported here — very risky) and NOT for buying calls (use long-call).
---

# Covered Call (CC)

## What this skill does / สกิลนี้ทำอะไร

**EN:** Help the user sell a Covered Call against shares they already own. Walk through portfolio verification → strike selection (above cost basis) → maturity → Greeks → checklist → all 4 post-trade scenarios.

**TH:** ช่วยผู้ใช้ขาย Covered Call บนหุ้นที่ถืออยู่แล้ว ตั้งแต่ตรวจสอบ Portfolio → เลือก Strike (สูงกว่าต้นทุน) → เลือก Maturity → ดู Greeks → เช็กลิสต์ → วางแผนรับมือ 4 สถานการณ์

---

## When to use / ใช้เมื่อไหร่

Trigger when user says:
- "ขาย Covered Call บน [ticker]"
- "Sell Call against my [ticker]"
- "เก็บ Premium จากหุ้น [ticker] ที่ถืออยู่"
- "/cc [ticker]"
- "Wheel step 2 — ฉันถูก Assign หุ้นมาแล้ว"

Do NOT use for:
- Selling calls without owning shares → that's a naked call, NOT supported
- Buying calls → use `long-call`
- Selling Puts → use `cash-secured-put`

---

## Hard Prerequisite / เงื่อนไขแข็ง

**MUST hold ≥ 100 shares of the underlying for every 1 contract sold.**

Before any further analysis, verify:
- How many shares does the user hold?
- What's their average cost basis?
- What's the current market price?

If shares < 100 → explain why and STOP. Suggest:
- Buy more to reach 100 shares
- Or use a different strategy (e.g., short put cash-secured)

---

## Core Mindset / หลักคิด

1. **Covered = หุ้นรองรับแล้ว** — "Covered" means you already own the shares to deliver.
2. **ยอมขายที่ราคา Strike ถ้าหุ้นพุ่งถึงจุดนั้น** — You're agreeing to sell at the Strike if called away. Pick a Strike you'd genuinely sell at.
3. **อย่าขาย Call ต่ำกว่าต้นทุน** — Never sell a Call below your cost basis (you'd lock in a loss if assigned).
4. **Premium คือรายได้เสริม ไม่ใช่เป้าหมายหลัก** — Premium is supplementary income, not the main goal. Don't optimize for max premium at the cost of losing a great stock too cheaply.
5. **ระวังก่อน Earnings** — Be careful before earnings; a strong beat can cause a fast gap-up past Strike and force you to give up huge upside.

---

## Workflow / ขั้นตอนการทำงาน

### Step 1: Portfolio Verification / ตรวจสอบ Portfolio

Ask:
- "How many shares of [ticker] do you hold?"
- "What's your average cost basis?"
- "What's the current price?"

Compute: shares ÷ 100 = max contracts you can sell

**Example (from source — AMZN):**
- Holdings: 102 shares
- Avg cost: $205.38
- Current: $198.42 (slightly underwater)
- → Can sell 1 contract

### Step 2: Strike Selection / เลือก Strike

Key question shifts from CSP: not "do I want to own?" but **"at what price would I be HAPPY to sell?"**

Filters:

| Goal | Strike Selection |
|------|------------------|
| Keep the shares long-term, just earn premium | Strike far OTM (Delta 0.10–0.20) |
| Open to selling at a profit if hit | Strike at your target price |
| Maximize premium income | Strike near ATM (but accept higher call-away probability) |

**Critical rule: Strike ≥ Cost Basis**

If current price is BELOW your cost basis, you can still sell CC — just pick a Strike above your cost basis so if assigned you'd still profit.

**Real example (from source — AMZN):**
- Current: $199.34, Cost basis: $205
- $220 Call: Premium $3.65 → if assigned, profit = ($220−$205) + $3.65 = $18.65/share
- $225 Call: Premium $2.61 → lower assignment prob, higher profit if hit = $22.61/share
- Choice depends on user's view: bullish near-term → pick $225; expecting flat → pick $220

### Step 3: Maturity / เลือก Maturity

**Default recommendation: 30–45 DTE**, same logic as CSP — Theta acceleration is your friend.

Special considerations for CC:
- ⚠️ Avoid expiries that span earnings or major events — risk of unwanted call-away on a gap-up
- For weekly trading, 7–14 DTE works but requires active management
- Long-dated (>60 DTE) ties up your shares longer — only worth it for premium-heavy setups

### Step 4: Greeks Check / ดู Greeks

Same panel as CSP but for Call side:

- **Delta (positive for calls)** — assignment / call-away probability
- **Theta** — time decay (helps you as seller)
- **IV** — higher IV = better premium, but also bigger expected swings
- **ITM%** — probability the call finishes in the money (you get called away)

### Step 5: Pre-Order Checklist / เช็กลิสต์ก่อนกด

5 questions the user MUST answer:

1. ✅ เรามีหุ้นครบ 100 หุ้นไหม? — Do we have at least 100 shares?
2. ✅ ถ้าหุ้นถูกขายที่ Strike นี้ เราโอเคจริงไหม? — If shares are called away at this strike, are we genuinely okay?
3. ✅ Premium ที่ได้คุ้มกับ Upside ที่เรายอมสละไหม? — Is the premium worth the upside we're giving up?
4. ✅ มี Event ใหญ่ใกล้ๆ ไหม (Earnings, FDA, Fed, etc.)? — Any major events coming up?
5. ✅ ถ้าหุ้นพุ่งแรง เราจะไม่หัวร้อนเพราะเราตั้งใจขายอยู่แล้วใช่ไหม? — If stock rips, we won't be upset because we already committed to sell, right?

### Step 6: Order Details

- Action: **Sell to Open**
- 1 contract = 100 shares (shares are the collateral, no additional cash needed)
- Limit price near Bid+0.01 to Mid (avoid selling at Bid blindly)
- Day order or GTC

### Step 7: Plan All 4 Post-Trade Scenarios

**Scenario 1: Stock stays flat or rises modestly — stays below Strike ✅ BEST CASE**
- Keep full premium
- Still own all 100 shares
- Can sell another Covered Call next cycle (this is the income machine)

**Scenario 2: Stock rises to or past Strike — CALLED AWAY**
- Shares sold at Strike
- Total profit = (Strike − Cost Basis) × 100 + Premium received
- Cash freed up — can start over with a Cash-Secured Put (Wheel)

**Scenario 3: Stock rips FAR past Strike ⚠️ OPPORTUNITY COST**
- You still get the Strike price, not the runup
- Example: Strike $220, stock goes to $250 → you miss $30/share
- This is the cost of selling Covered Calls — accept it before you sell

**Scenario 4: Stock crashes**
- Premium partially cushions the loss (slightly reduces effective cost basis)
- You still hold the shares
- CC is NOT portfolio insurance — premium only softens the blow

---

## Pros & Cons / ข้อดี-ข้อเสีย

| ✅ ข้อดี | ⚠️ ข้อควรระวัง |
|---------|----------------|
| Generate income from stocks you already hold | Capped upside if stock rips past Strike |
| Slightly reduce effective cost basis | Still exposed to full downside |
| Forces disciplined sell-target setting | Picking wrong Strike = regret on both sides |
| Compounds with the Wheel Strategy | Bad on weak-fundamental stocks |

---

## What NOT to do / สิ่งที่ห้ามทำ

- ❌ Sell CC below your cost basis (locks in a loss if assigned)
- ❌ Sell CC over earnings unless you specifically want the IV pump
- ❌ Sell CC on a stock you really don't want to lose long-term at any reasonable price
- ❌ Try to roll forever to avoid assignment — sometimes accepting call-away is the right move

---

## Reference

- `references/glossary.md`
- `references/greeks-cheatsheet.md`
- `references/checklist-before-order.md`
- `references/wheel-playbook.md` — How CC fits into the Wheel
