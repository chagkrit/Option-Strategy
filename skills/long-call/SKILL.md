---
name: long-call
description: Use this skill when the user wants to BUY a Call option for directional bullish exposure with limited risk (max loss = premium paid). Triggers include "buy call", "long call", "ซื้อ call", "เล่นฝั่งขึ้น", "bullish on [ticker] but limited capital", "ซื้อสิทธิ์ลุ้นหุ้นขึ้น", "เล่น leverage แบบจำกัดความเสี่ยง", or buying calls before catalysts/earnings. NOT for selling calls (use covered-call) and NOT for buying puts (use long-put).
---

# Long Call (Buy to Open Call)

## What this skill does / สกิลนี้ทำอะไร

**EN:** Guide the user through buying a Call option — clarify thesis, warn about the THREE things that must be right (direction + magnitude + timing), pick Strike/Maturity, read Greeks, set exit plan.

**TH:** พาผู้ใช้ซื้อ Long Call อย่างมีวินัย ตั้งแต่ชี้แจง Thesis เตือนว่า Long Call "ต้องถูก 3 เรื่องพร้อมกัน" คือทิศ + ขนาด + เวลา เลือก Strike/Maturity ดู Greeks และวางแผน Exit

---

## When to use / ใช้เมื่อไหร่

Trigger on:
- "Buy Call [ticker]"
- "ซื้อ Call บน [ticker]"
- "เล่นฝั่งขึ้นด้วย Option"
- "/long-call [ticker]"
- "Bullish on [X] before earnings"
- "อยาก leverage ฝั่งขึ้น"

Do NOT use for:
- Selling calls → use `covered-call`
- Buying puts → use `long-put`
- Cash-Secured Puts → use `cash-secured-put`

---

## The Core Truth That Trips Up Beginners / ความจริงที่มือใหม่มักเข้าใจผิด

> **Long Call ต้องถูก 3 เรื่องพร้อมกัน: ทิศ + ขนาด + เวลา**
> Long Call must be right on direction + magnitude + timing — simultaneously.

You can be right about direction and STILL LOSE MONEY if:
- The stock didn't move enough (magnitude)
- It moved too slowly (timing — Theta ate the premium)
- IV crushed after a catalyst (Vega punishment)
- The strike was too far OTM (Delta too low)

This is the #1 confusion for beginners. Educate FIRST before optimizing.

---

## When Long Call is the right tool / เมื่อไหร่ Long Call เหมาะ

Long Call is good for:
- ✅ Limited capital, want bullish exposure with capped loss
- ✅ Clear catalyst with date (earnings, FDA, product launch) AND you can size the expected move
- ✅ Don't want full downside risk of owning shares
- ✅ Hedging a short position

Long Call is NOT good for:
- ❌ Vague "I think it'll go up someday" (no time horizon)
- ❌ Buying cheap OTM lottery tickets without size/time analysis
- ❌ Buying right before earnings on hyped names (IV crush risk)
- ❌ Replacing actual stock ownership long-term (Theta bleeds you)

---

## Workflow / ขั้นตอน

### Step 1: Pin down the Thesis / กำหนด Thesis ให้ชัด

Ask the user 3 questions:

1. **What's the catalyst?** Earnings? Breakout? Macro? Sympathy move?
2. **When do you expect the move?** 1 week? 1 month? 3 months?
3. **How big a move do you expect?** +5%? +10%? +25%?

Without specific answers, refuse to recommend strikes. "It'll go up" is not a thesis.

### Step 2: Choose Maturity / เลือก Maturity

**Hard rule: Expiry must be LONGER than your thesis time horizon — with buffer.**

| Thesis horizon | Recommended DTE |
|---------------|-----------------|
| Event in 1–3 days | 7–14 DTE (and have an exit plan ready) |
| 1–2 weeks | 3–6 weeks |
| 1–2 months | 2–4 months |
| 3+ months | 4–6+ months or LEAPS |

**Why:** Theta accelerates inside the last 30 days. If your thesis hasn't played out and you're inside 7 DTE, you're paying for time you don't have.

⚠️ **0–7 DTE Calls** are appropriate ONLY for users who:
- Know exactly why they need a short-dated trade
- Have a tight exit plan
- Accept that they're trading volatility, not direction

### Step 3: Choose Strike / เลือก Strike

| Strike Type | Delta | When to use |
|------------|-------|-------------|
| Deep ITM | 0.70–0.90 | Want option to behave like stock; less Theta bleed; higher capital |
| ATM | ~0.50 | Balanced leverage and sensitivity; high Gamma |
| Slightly OTM | 0.30–0.45 | Moderate leverage, lower cost |
| Far OTM | 0.10–0.20 | Lottery ticket — only with strong catalyst + sized expected move |

**Rule of thumb:** If you're a beginner, lean toward ITM/ATM. Far OTM is where most beginners lose money.

### Step 4: Read the Greeks / ดู Greeks

- **Delta** — your "share equivalent." Delta 0.60 = option moves $0.60 for every $1 stock move
- **Gamma** — Delta's rate of change. High near ATM and near expiry. Cuts both ways.
- **Theta** — daily decay. -0.15 = lose $15/day per contract.
- **Vega** — IV sensitivity. Buying near IV peak (e.g., before earnings) means you'll lose Vega when IV crushes.
- **IV** — high IV = expensive premium. Check IV Rank/Percentile if available. Don't buy at IV peaks unless you have a specific reason.

### Step 5: Calculate Break-Even and P&L Scenarios / คำนวณ Break-even

**Break-even at expiry = Strike + Premium paid**

Example: Stock $100, buy $105 Call for $3 → Break-even = $108

But this is only at EXPIRY. Mid-trade, the option can be:
- Profitable below $108 if there's still time + IV support
- Unprofitable above $108 in the final days due to Theta + IV crush

### Step 6: Implied Move for Earnings Plays / คำนวณ Implied Move

Before earnings:

```
Implied Move ≈ (ATM Call premium + ATM Put premium) / Stock Price
```

Example: Stock $100, ATM Call $4, ATM Put $4 → Implied move ≈ 8% (range $92–$108)

**Critical: If you're betting on a +10% move but implied is 8%, the market is already pricing in less than you expect. Possible edge. But if the realized move is +5%, IV will crush and you'll lose despite being directionally right.**

### Step 7: Pre-Order Checklist / เช็กลิสต์ก่อนซื้อ

5 questions:

1. ✅ ฉันกำลังเล่นทิศทาง, เล่น event, หรือซื้อประกัน? — Directional, event, or hedging?
2. ✅ ถ้าฉันมองถูก แต่ช้ากว่าที่คิด สัญญานี้ยังรอดไหม? — If I'm right but slower than expected, does this contract survive?
3. ✅ ถ้าหุ้นไม่ไปไหน 3–5 วัน ฉันจะเสียจาก Theta เท่าไร? — How much do I lose to Theta in 3–5 flat days?
4. ✅ ฉันยอมเสีย premium ทั้งก้อนได้จริงไหม? — Can I genuinely afford to lose 100% of the premium?
5. ✅ ถ้ากำไรเร็ว หรือ thesis ไม่มา ฉันจะออกตรงไหน? — Where do I exit if I profit fast OR if the thesis fails?

### Step 8: Position Sizing / ขนาด Position

- **Per-trade risk:** typically ≤1–2% of total portfolio on a single Long Call
- **Never YOLO** a Long Call to 10%+ of portfolio on a single name unless you're prepared to lose it all
- Number of contracts = (Risk budget) / (Premium × 100)

Example: $20,000 portfolio, 2% risk = $400 budget → at $4 premium can buy 1 contract ($400 risk)

### Step 9: Exit Plan / แผน Exit

Decide BEFORE you enter:

| Trigger | Action |
|---------|--------|
| Gain 30–50% on a short-dated trade | Take partial profit |
| Gain 100%+ | Strongly consider closing or trailing stop |
| Thesis broken (catalyst passed without move) | Close at market |
| <7 DTE remaining and thesis untriggered | Close — don't let Theta finish you |
| Stock hit your target | Close — take the win |

**Long options don't need to be held to expiry. Exiting early often beats riding Theta into the final days.**

---

## Common Beginner Mistakes / ความผิดพลาดของมือใหม่

1. ❌ Buying Calls because "premium ดูถูก" — cheap = far OTM = low probability
2. ❌ Using short-dated contracts for multi-week theses
3. ❌ Only looking at stock price, ignoring IV and Theta
4. ❌ Assuming "stock up = Call up" — not always (see The Core Truth above)
5. ❌ No exit plan before entering
6. ❌ Ignoring bid-ask spread (wide spread eats your edge)
7. ❌ Oversizing a single trade

---

## Reference

- `references/glossary.md`
- `references/greeks-cheatsheet.md`
- `references/checklist-before-order.md`
