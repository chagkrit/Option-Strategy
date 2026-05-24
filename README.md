# Option Strategy Plugin

> Bilingual Thai-English Claude Code plugin for retail option trading on US equities.
> Built from Earth Evans field guides on Cash-Secured Put, Covered Call, Long Call, and Long Put.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Language: Thai+English](https://img.shields.io/badge/Lang-Thai%2BEnglish-orange.svg)](#)
[![Platform: Dime!/Webull TH](https://img.shields.io/badge/Platform-Dime!%20%2F%20Webull-blue.svg)](#)

---

## What this plugin does / พลั๊กอินนี้ทำอะไร

**EN:** A disciplined assistant for four core option strategies — Cash-Secured Put (CSP), Covered Call (CC), Long Call, Long Put — plus the Wheel Strategy that combines CSP and CC. Helps Thai retail investors trading US options through Dime!/Webull Thailand pick the right strategy, choose strike + maturity, evaluate Greeks, size positions, and plan exits.

**TH:** ผู้ช่วยที่มีวินัยสำหรับกลยุทธ์ Option หลัก 4 แบบ — Cash-Secured Put, Covered Call, Long Call, Long Put — รวมถึง Wheel Strategy ที่รวม CSP กับ CC เข้าด้วยกัน ช่วยนักลงทุนไทยที่เทรด US Option ผ่าน Dime!/Webull Thailand เลือกกลยุทธ์ให้เหมาะกับมุมมอง เลือก Strike + Maturity ดู Greeks กำหนดขนาด Position และวางแผน Exit

---

## What's inside / มีอะไรในนี้บ้าง

### Skills (7)

| Skill | Purpose |
|-------|---------|
| `cash-secured-put` | Sell Put with cash collateral — collect premium, plan for assignment |
| `covered-call` | Sell Call against 100+ shares — generate income on existing holdings |
| `long-call` | Buy Call for directional upside with capped risk |
| `long-put` | Buy Put for downside protection or bearish directional bet |
| `wheel-strategy` | Continuous loop of CSP → assignment → Covered Call → called away → repeat |
| `strategy-selector` | Decision tree — pick the right strategy from your market view + position state |
| `risk-greeks-analyzer` | Read Delta / Theta / Vega / IV / ITM% before pulling the trigger |

### Slash commands (6)

| Command | Triggers skill |
|---------|---------------|
| `/csp` | cash-secured-put |
| `/cc` | covered-call |
| `/long-call` | long-call |
| `/long-put` | long-put |
| `/wheel` | wheel-strategy |
| `/strategy-select` | strategy-selector |

### Agents (2)

- **`risk-analyzer`** — Deep dive on Greeks, assignment probability, IV crush risk, max loss
- **`strategy-selector`** — Socratic dialogue to match thesis → strategy → strike → maturity

### Reference docs

- `references/glossary.md` — Thai-English option terminology
- `references/greeks-cheatsheet.md` — Delta/Gamma/Theta/Vega/IV quick reference
- `references/wheel-playbook.md` — Full Wheel cycle with scenarios
- `references/checklist-before-order.md` — Pre-trade checklists for each strategy

---

## Installation / การติดตั้ง

### As a Claude Code plugin

```bash
# Clone the repo
git clone git@github.com:chagkrit/Option-Strategy.git

# Add to Claude Code as a local plugin
claude code plugin add ./Option-Strategy
```

Or install directly from GitHub:

```bash
claude code plugin install git@github.com:chagkrit/Option-Strategy.git
```

---

## Quick start / เริ่มต้นใช้งาน

### Example 1: Sell a Cash-Secured Put on RKLB

```
/csp RKLB
```

Claude will walk you through:
1. Confirm thesis — do you actually want to own RKLB at the strike price?
2. Pick Maturity (recommend 30–45 DTE)
3. Pick Strike (Delta 0.10–0.20 for income-focused; closer for ownership-focused)
4. Read the Greeks panel (Delta, Theta, IV, ITM%)
5. Run the 5-question checklist before pulling the trigger

### Example 2: Choose a strategy when you don't know which one fits

```
/strategy-select
```

Claude will ask Socratic questions:
- What's your market view? (Bullish / Bearish / Neutral / Hedging)
- Do you already own the stock? (yes 100+ shares / yes <100 / no)
- What's your cash position?
- What's your time horizon?

Then recommend the best fit (CSP, CC, Long Call, Long Put, Wheel, or "stay flat").

### Example 3: Analyze the Greeks for a chain you're looking at

```
/csp AMZN strike=220 dte=33
```

Claude will tell you:
- Probability of assignment (from Delta)
- Time decay per day (from Theta)
- IV richness vs historical
- ITM% confirmation
- Whether this is "income setup" vs "ownership setup"

---

## Core principles (Mindset) / หลักคิด

This plugin enforces five non-negotiable principles drawn from the source guides:

1. **อย่าขาย Put ถ้ายังไม่อยากได้หุ้น** — Never sell a Put unless you'd genuinely accept assignment at the strike
2. **Option = เครื่องมือจัดการ Position ไม่ใช่ตั๋วลัดรวยเร็ว** — Options are position-management tools, not lottery tickets
3. **ก่อนกดทุกครั้ง ต้องตอบได้ว่า "ถ้าถูก Assign วันนี้ เรายังโอเคไหม"** — Before every order, you must answer: "If I get assigned today, am I still okay?"
4. **Long Option ต้องถูก 3 เรื่องพร้อมกัน: ทิศ + ขนาด + เวลา** — Long options must be right on direction + magnitude + timing simultaneously
5. **Premium ที่ถูกมาก มักไม่ได้ถูกจริง** — Cheap premium is rarely actually cheap

---

## Source materials / ที่มาของเนื้อหา

- **Cash Secured Put & Covered Call** — คู่มือเริ่มต้นสำหรับมือใหม่ by Earth Evans
- **Long Call & Long Put** — คู่มือฉบับขยายพิเศษ สำหรับมือใหม่ 101 by Earth Evans

Both guides focus on Thai retail investors using Dime!/Webull Thailand to trade US-listed options.

---

## Disclaimer / คำเตือน

**EN:** This plugin is for educational purposes only. It is NOT financial advice. Options trading involves substantial risk of loss. You can lose 100% of premium paid (long options) or be assigned shares at strikes far above market (short options). Always consult a licensed financial advisor and understand your broker's margin/risk policies before trading.

**TH:** พลั๊กอินนี้มีไว้เพื่อการศึกษาเท่านั้น ไม่ใช่คำแนะนำทางการเงิน การเทรด Option มีความเสี่ยงสูงที่จะขาดทุน คุณอาจขาดทุน 100% ของ Premium ที่จ่าย (Long Option) หรือถูก Assign หุ้นที่ราคา Strike สูงกว่าราคาตลาดมาก (Short Option) ควรปรึกษาที่ปรึกษาทางการเงินที่มีใบอนุญาต และทำความเข้าใจกฎ Margin/Risk ของโบรกเกอร์ก่อนเทรด

---

## License

MIT © 2026 Chagkrit
