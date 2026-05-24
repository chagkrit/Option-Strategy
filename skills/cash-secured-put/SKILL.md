---
name: cash-secured-put
description: Use this skill when the user wants to sell a Cash-Secured Put (CSP / Sell Put) on a US stock to collect premium and potentially acquire shares at a discount. Triggers include "sell put", "ขาย put", "cash secured put", "CSP", "เก็บ premium จากการขาย put", "อยากซื้อหุ้นถูกลง", "ได้พรีเมียมจาก put", "wheel step 1", or whenever a user mentions selling a put on a specific ticker. NOT for buying puts (use long-put) or for covered calls on stocks already owned (use covered-call).
---

# Cash-Secured Put (CSP)

## What this skill does / สกิลนี้ทำอะไร

**EN:** Walk the user through a disciplined Cash-Secured Put workflow: confirm intent → pick maturity → pick strike → read Greeks → run pre-order checklist → plan for all 4 post-trade scenarios.

**TH:** พาผู้ใช้ทำ Cash-Secured Put อย่างมีวินัย ตั้งแต่ยืนยันเจตนา → เลือก Maturity → เลือก Strike → ดู Greeks → เช็กลิสต์ก่อนกดคำสั่ง → วางแผนรับมือทั้ง 4 สถานการณ์หลังเปิด Position

---

## When to use this skill / ใช้เมื่อไหร่

Activate when the user says any of:

- "ขาย Put บน [ticker]"
- "Sell Put [ticker]"
- "อยากเก็บ Premium จาก [ticker]"
- "Cash Secured Put on [ticker]"
- "อยากซื้อ [ticker] ราคาถูกลง"
- "/csp [ticker]"
- "Wheel Strategy เริ่มจากตรงไหน"

Do NOT activate for:

- Buying puts → use `long-put`
- Selling calls on shares already owned → use `covered-call`
- The full wheel loop → use `wheel-strategy`

---

## Core Mindset (NON-NEGOTIABLE) / หลักคิดที่ห้ามข้าม

Before any CSP analysis, Claude MUST verify the user understands:

1. **CSP = ภาระที่จะต้องซื้อหุ้น 100 หุ้นที่ราคา Strike ถ้าถูก Assign**
   CSP is the obligation to buy 100 shares at the strike price if assigned.

2. **อย่าขาย Put บนหุ้นที่ไม่อยากได้** — Never sell a Put on a stock you don't actually want to own.
   The premium is your reward for taking on this obligation; if the stock crashes, you still must buy.

3. **ต้องมีเงินสดเต็มจำนวน Strike × 100** — You must have full cash collateral = Strike × 100 reserved as buying power.
   No exceptions. "Cash-Secured" means cash-secured.

4. **ก่อนกด ต้องตอบได้ว่า "ถ้าถูก Assign วันนี้ เรายังโอเคไหม"**
   Before pressing sell, you MUST answer: "If I get assigned today, am I still okay?"

If user wavers on any of these → STOP. Educate first, then ask if they want to proceed.

---

## Workflow / ขั้นตอนการทำงาน

### Step 1: Verify Intent / ยืนยันเจตนา

Ask the user:

> **EN:** Do you genuinely want to own this stock at the strike price, OR are you primarily trying to collect premium and hope the put expires worthless?
>
> **TH:** คุณอยากได้หุ้นตัวนี้จริงๆ ที่ราคา Strike ใช่ไหม หรือแค่อยากเก็บ Premium แล้วหวังให้ Put หมดอายุไปเฉยๆ

Branch based on answer:
- **Ownership-focused** → recommend Strike closer to spot (higher Delta, higher Premium, higher assignment probability — that's OK)
- **Income-focused** → recommend Strike further OTM (Delta ~0.10–0.20, lower assignment risk, lower premium)
- **"Both" / unclear** → default to income-focused but flag the risk

### Step 2: Pick Maturity (DTE) / เลือกระยะเวลา

**Recommendation: 30–45 DTE (Days to Expiration)**

Why 30–45 DTE:
- Theta acceleration kicks in (good for sellers)
- Enough time for the stock to move without being too long
- Premium is still meaningful, not just pennies
- Liquidity is usually good

If user wants <14 DTE:
- ⚠️ Warn: Gamma risk is high; small moves cause big P&L swings
- Only appropriate for users with strong directional view + tight stop discipline

If user wants >60 DTE:
- ⚠️ Warn: Capital is locked for a long time; opportunity cost
- Vega risk is higher; IV expansion can hurt before Theta saves you

### Step 3: Pick Strike Price / เลือก Strike

Pull up the option chain mentally and consider:

| Filter | Income-focused | Ownership-focused |
|--------|---------------|-------------------|
| Delta | -0.10 to -0.20 | -0.30 to -0.45 |
| ITM% | 10–25% | 30–45% |
| Distance from spot | 7–15% below | 2–7% below |
| Strike type | Deep OTM | Near OTM / ATM |

**Real example (from source guide — RKLB):**
- Spot: $60.93
- $45 Put: Premium $0.89, Delta -0.12, ITM% 18.6% → income-focused, very safe
- $50 Put: Premium $2.18, Delta -0.20, ITM% 29.0% → balanced
- $55+ Put: Premium $3.60+, Delta -0.30+, ITM% 45%+ → ownership-focused

### Step 4: Read the Greeks / ดู Greeks

Always check all four:

- **Delta** — assignment probability proxy. -0.20 ≈ 20% chance of being assigned.
- **Theta** — time decay per day. Theta = -0.07 means option loses $7/day per contract.
- **IV (Implied Volatility)** — high IV = fatter premium BUT also wider expected swing. IV > 100% = high-risk stock.
- **ITM%** — exchange's estimated probability of finishing ITM (assignment). Lower = safer but smaller premium.

### Step 5: Pre-Order Checklist / เช็กลิสต์ก่อนกดขาย

Force the user to answer ALL five out loud:

1. ✅ อยากได้หุ้นตัวนี้จริงไหม? — Do you actually want to own this stock?
2. ✅ ถ้าถูก Assign ที่ Strike นี้ ยังโอเคไหม? — If assigned at this strike, are you still okay?
3. ✅ มีเงินสดพอครบ 100 หุ้นจริงไหม? — Do you have full cash collateral for 100 shares?
4. ✅ ธุรกิจแข็งแรงพอถือยาวได้ไหม? — Is the business strong enough to hold long-term?
5. ✅ Premium ที่ได้คุ้มกับความเสี่ยงและระยะเวลาที่ล็อกเงินไหม? — Is the premium worth the risk and capital lockup?

If ANY answer is "no" or "not sure" → DO NOT recommend the trade. Suggest paper-trading first or picking a different ticker.

### Step 6: Order Details / รายละเอียดคำสั่ง

Confirm the user knows:
- 1 contract = 100 shares (always, for US equity options)
- Buying power required = Strike × 100 (e.g., $50 strike × 100 = $5,000 reserved)
- Action: **Sell to Open** (NOT Buy to Open — that's a long put)
- Order type: Limit at or slightly above Bid (don't sell at Bid blindly if spread is wide)
- Time in force: Day order is fine; GTC if user wants to wait for fill

### Step 7: Plan All 4 Post-Trade Scenarios / วางแผนล่วงหน้า 4 สถานการณ์

Walk through what happens in each:

**Scenario 1: Stock stays above Strike until expiry ✅ BEST CASE**
- Keep full premium
- Cash collateral unlocked
- Can sell another Put next cycle

**Scenario 2: Stock dips toward Strike but doesn't break**
- P&L goes red (mark-to-market) but unrealized
- Let theta work — usually let it ride to expiry if thesis intact
- Don't panic-close at a small loss; that destroys the income strategy

**Scenario 3: Stock breaks below Strike — ASSIGNED**
- You buy 100 shares at Strike (cost basis = Strike − Premium)
- Example: Sold $50 Put for $2.18 → assigned → cost basis = $47.82/share
- Now you own the stock — proceed to Covered Call (Wheel Strategy)

**Scenario 4: Stock crashes hard ⚠️ WORST CASE**
- You still get assigned at Strike
- Premium only offsets a small portion of the loss
- This is why stock selection matters MORE than option mechanics

---

## What NOT to do / สิ่งที่ห้ามทำ

- ❌ Sell Puts on meme stocks just for fat premium
- ❌ Sell Puts on stocks with weak fundamentals
- ❌ Sell Puts during earnings week unless you specifically want the IV-crushed premium (advanced)
- ❌ Sell Puts without full cash collateral (that's a naked put — much higher risk, requires margin approval)
- ❌ Close at a small loss in panic — let Theta work unless thesis is broken
- ❌ Sell Puts on >5 names simultaneously — concentration risk in a market drawdown

---

## Reference / อ่านเพิ่ม

- `references/glossary.md` — Thai-English option terms
- `references/greeks-cheatsheet.md` — Greeks deep dive
- `references/checklist-before-order.md` — All pre-trade checklists
- `references/wheel-playbook.md` — How CSP feeds into the Wheel Strategy
