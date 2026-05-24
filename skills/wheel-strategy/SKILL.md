---
name: wheel-strategy
description: Use this skill when the user wants to execute The Wheel Strategy — a continuous income cycle of Cash-Secured Put → (if assigned) Covered Call → (if called away) back to CSP. Triggers include "wheel strategy", "the wheel", "วงจร wheel", "วงจร CSP กับ Covered Call", "income strategy แบบหมุน", "เก็บ premium รายเดือน", or coordinating CSP and CC for the same ticker over multiple cycles. NOT for one-off CSP or CC trades (use those skills directly).
---

# The Wheel Strategy

## What this skill does / สกิลนี้ทำอะไร

**EN:** Orchestrate the full Wheel Strategy loop — disciplined CSP → assignment → Covered Call → call-away → repeat. Track cost basis, premium income, and decision points at each leg.

**TH:** จัดการ Wheel Strategy แบบเต็มวงจร — CSP → ถูก Assign → Covered Call → ถูก Call Away → กลับไป CSP — พร้อมติดตามต้นทุน รายได้จาก Premium และจุดตัดสินใจในแต่ละขั้น

---

## When to use / ใช้เมื่อไหร่

Trigger on:
- "Wheel strategy"
- "The Wheel"
- "วงจร CSP + CC"
- "/wheel [ticker]"
- "อยากเก็บ Premium รายเดือนจากหุ้น [X] แบบหมุนวงจร"
- "Long-term income system"

Do NOT use for:
- One-off CSP → use `cash-secured-put`
- One-off CC → use `covered-call`
- Directional bets → use `long-call` / `long-put`

---

## Mental Model / โมเดลความคิด

The Wheel is **NOT a magical income machine**. It's a disciplined framework that:
1. Forces you to only sell Puts on stocks you'd happily own
2. Converts time into income (Premium)
3. Auto-handles the "what if I get assigned?" anxiety because assignment is a planned step
4. Compounds because Premium reduces your effective cost basis on every cycle

**It will lose money if:**
- You wheel weak-fundamental stocks (Premium can't offset structural decline)
- You panic and break the cycle mid-loop (closing early at a loss)
- You over-allocate (too much capital on one wheel = blowup risk)

---

## The Cycle / วงจร

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   ┌──────────────────┐                                      │
│   │  Sell Cash       │  Premium collected ✓                 │
│   │  Secured Put     │                                      │
│   └────────┬─────────┘                                      │
│            │                                                │
│            ├── Not assigned → Premium kept, sell next CSP   │
│            │                                                │
│            └── Assigned ↓                                   │
│                                                             │
│   ┌──────────────────┐                                      │
│   │  Now own 100     │                                      │
│   │  shares          │                                      │
│   └────────┬─────────┘                                      │
│            ↓                                                │
│   ┌──────────────────┐                                      │
│   │  Sell Covered    │  Premium collected ✓                 │
│   │  Call            │                                      │
│   └────────┬─────────┘                                      │
│            │                                                │
│            ├── Not called away → Premium kept, sell next CC │
│            │                                                │
│            └── Called away → Cash freed up → restart wheel  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Pre-Wheel Stock Screening / คัดหุ้นก่อนเข้าวงจร

Before starting a Wheel on any ticker, the stock MUST pass ALL these filters:

### Must-haves ✅

1. **Business you understand and would hold long-term** — Not "I heard this is hot"
2. **Strong financials** — Healthy revenue, manageable debt, can survive a bear market
3. **Sufficient option liquidity** — Tight bid-ask, decent Open Interest (>500 typical), Volume (>100 daily)
4. **Reasonable IV** — Not so low premiums aren't worth it, not so high it signals existential risk
5. **You'd be OK owning 100 shares at current strike-relevant prices**

### Disqualifiers ⛔

- ❌ Meme stocks (driven by sentiment, not fundamentals)
- ❌ Unprofitable companies with no clear path to profit
- ❌ Tickers with bid-ask spreads >5–10% of mid
- ❌ Stocks in active downtrend with no support level you trust
- ❌ Stocks where Premium >5% per cycle (often a trap — high IV = high risk)

---

## Capital Allocation / การจัดสรรทุน

**Rules of thumb for a Wheel portfolio:**

- Never put >20–25% of total options capital into a single Wheel
- Aim to run 3–6 Wheels concurrently on uncorrelated names
- Always keep 20–30% in cash as buffer (for adding to assigned positions or new opportunities)
- Track effective cost basis after each Premium — that's your real entry price

---

## Workflow / ขั้นตอน

### Step 1: Pick the Stock / เลือกหุ้น

Apply the screening filters above. The user should be able to answer YES to:
- "Would I buy 100 shares of this at market right now if I had the cash?"
- "Could I hold this for 2+ years if assigned and market dropped?"

If either is "no" → wrong ticker for Wheel.

### Step 2: Leg 1 — Cash-Secured Put / ขาย CSP

Defer to the `cash-secured-put` skill for full mechanics. Wheel-specific notes:

- **Strike selection:** Lean income-focused early (Delta 0.15–0.25) if you don't urgently want shares
- **Maturity:** 30–45 DTE is the sweet spot for Wheel
- **Track:** Premium received, Strike, expiry, target effective cost basis if assigned

### Step 3: Manage the CSP / จัดการ CSP ระหว่างทาง

- If unassigned at expiry → keep premium, sell another CSP next cycle
- If stock drifts toward strike → DON'T panic close. Let theta work unless thesis fundamentally broken
- If you can roll (close + reopen at lower strike + later expiry) for net credit → consider rolling
- Rolling DOWN and OUT for credit is a key Wheel skill

### Step 4: Assignment Event / ถูก Assign

When assigned:
1. You now own 100 shares at the strike price
2. **Real cost basis = Strike − Total Premium received from CSPs on this name**
3. Don't sell the shares in panic
4. Proceed immediately to Leg 2

Example (from source):
- Sold $50 Put on RKLB for $2.18 Premium
- Assigned at $50
- Real cost basis = $50 − $2.18 = **$47.82**

### Step 5: Leg 2 — Covered Call / ขาย CC

Defer to `covered-call` skill. Wheel-specific notes:

- **Strike selection:** Must be ≥ your REAL cost basis (not just market price)
- If stock is below your cost basis, pick a Strike where you'd be happy to sell — be patient
- **Don't sell CC at a Strike that would lock in a loss** — be patient or accept current price first

### Step 6: Manage the CC / จัดการ CC ระหว่างทาง

- If stock stays below strike → keep premium, sell another CC next cycle (compound income)
- If stock approaches strike → consider rolling UP and OUT for net credit
- If called away → cycle complete, restart wheel

### Step 7: Called Away — Cycle Reset / ปิดวงจรหนึ่งรอบ

When called away:
1. Calculate total P&L for the full cycle: Strike − Original CSP basis + ALL premiums collected
2. Cash freed up
3. Restart at Step 1 — pick the same ticker or a new one based on current conditions

---

## Tracking the Wheel / การติดตามผล

Keep a simple ledger per ticker:

```
RKLB Wheel — Started Mar 11, 2026
─────────────────────────────────────────────────
Mar 11   SOLD $50 Put, +$218 Premium
Apr 18   EXPIRED ITM, ASSIGNED 100 shares
         Real cost basis: $47.82
Apr 21   SOLD $52 Call, +$140 Premium
May 16   EXPIRED OTM, kept shares
May 19   SOLD $53 Call, +$155 Premium
Jun 20   ASSIGNED, sold 100 shares at $53
         
Cycle P&L: ($53 - $47.82) × 100 + $140 + $155 = $518 + $295 = $813
Total Premium: $218 + $140 + $155 = $513
Capital gain on shares: $518 ($5.18 × 100)
─────────────────────────────────────────────────
```

---

## Common Wheel Pitfalls / กับดักของ Wheel

1. ❌ **Wheeling weak stocks for premium** — Premium can't save you from a structural decline. Stock selection > strategy.
2. ❌ **Selling Calls below cost basis** when stock is underwater — locks in losses
3. ❌ **Rolling forever to avoid assignment** — sometimes accepting the assignment is correct
4. ❌ **Concentration** — too much capital on one Wheel; market shocks can wipe it out
5. ❌ **Ignoring earnings/event risk** — adjust DTE to avoid major events when possible
6. ❌ **Closing CSP early at a loss without thesis change** — destroys the income math
7. ❌ **Not tracking real cost basis** — leads to wrong CC strike selection

---

## When to Step OFF the Wheel / เมื่อไหร่ควรหยุดวงจร

- Stock fundamentals have changed (new competitor, accounting issue, leadership change)
- Stock has run far above your CC strikes and you'd rather hold long-term
- Market regime has shifted (use other strategies for protection)
- You need the capital elsewhere

---

## Reference

- `references/wheel-playbook.md` — Full Wheel scenarios with numbers
- `references/glossary.md`
- `references/greeks-cheatsheet.md`
- `references/checklist-before-order.md`
