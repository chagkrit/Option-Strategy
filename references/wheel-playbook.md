# The Wheel Playbook / คู่มือ Wheel Strategy ฉบับใช้งาน

Full Wheel cycle with worked numerical examples, decision points, and pitfalls.

---

## The Wheel in One Picture

```
          ┌─────────────────────────────────────────────┐
          │                                             │
          │     1. SELL CASH-SECURED PUT                │
          │     • Premium collected ✓                   │
          │                                             │
          └──────┬─────────────────┬────────────────────┘
                 │                 │
        Not assigned         Assigned (100 shares)
                 │                 │
                 ↓                 ↓
        ┌──────────────┐  ┌──────────────────────┐
        │ Keep premium │  │ Now own 100 shares   │
        │ Sell next CSP│  │ Cost basis =         │
        │ (loop here)  │  │ Strike − all Premium │
        └──────────────┘  └─────────┬────────────┘
                                    │
                                    ↓
                  ┌────────────────────────────────────┐
                  │     2. SELL COVERED CALL           │
                  │     • Premium collected ✓          │
                  │     • Strike ≥ cost basis          │
                  └──────┬──────────────┬──────────────┘
                         │              │
                Not called away   Called away
                         │              │
                         ↓              ↓
                ┌──────────────┐  ┌──────────────────────┐
                │ Keep premium │  │ Shares sold at Strike│
                │ Sell next CC │  │ Cash freed up        │
                │ (loop here)  │  │ Restart wheel →      │
                └──────────────┘  └──────────────────────┘
```

---

## Worked Example: RKLB Wheel

Starting capital allocation: $10,000 for this Wheel
Stock: RKLB at $60.93 (March 11, 2026)

### Cycle 1 — Leg 1: CSP

**March 11**
- Sold 1 × $50 Put, 33 DTE (April 18 expiry)
- Premium collected: **$218** (Bid $2.18)
- Capital reserved: $5,000 (Strike × 100)
- Effective yield if expires OTM: $218 / $5,000 = 4.36% in 33 days

**Decision points during the trade:**
- Stock at $58 mid-cycle (above strike): Let theta work
- Stock at $52 (close to strike): Still let it ride — thesis intact
- Stock at $48 (below strike): Acknowledge probable assignment; don't panic close

**April 18 (Expiry)**
- Scenario A: Stock at $55 → expired OTM → keep full $218, sell new CSP
- Scenario B: Stock at $48 → ASSIGNED → buy 100 shares at $50
  - Effective cost basis: $50 − $2.18 = **$47.82/share**
  - Total cost: $5,000 − $218 = $4,782

### Cycle 1 — Leg 2: Covered Call (assuming assigned)

**April 21**
- Own 100 shares @ $47.82 cost basis
- Stock now at $52
- Sold 1 × $55 Call, 30 DTE (May 21 expiry)
- Premium collected: **$140**

**Strike selection logic:**
- ≥ cost basis ($47.82): ✓ $55 strike easily clears
- Profit if called away: ($55 − $47.82) × 100 + $140 = $718 + $140 = **$858**
- Or stay below strike → keep premium + keep shares

**May 21 (Expiry)**
- Scenario A: Stock at $53 → expired OTM → keep $140, sell new CC
- Scenario B: Stock at $58 → CALLED AWAY at $55 → $858 cycle profit, restart Wheel

### Cycle 1 — Total P&L (Scenario B-B path)

```
Leg 1 Premium:     $218
Leg 2 Premium:     $140
Capital gain:      ($55 − $50) × 100 = $500
─────────────────────────────────────────
Total Cycle P&L:   $858 in ~70 days
Return on $5,000:  17.2% (~90% annualized)
```

### Cycle 2 — Restart

With $5,500 freed up (original $5K + $500 capital gain) plus Premiums kept, start a new Wheel:
- Same ticker if thesis intact, or rotate to another candidate
- May size up to 2 contracts if capital allows

---

## Wheel Variations / รูปแบบ Wheel

### Aggressive Wheel
- Higher Delta CSPs (0.30–0.40) → more assignments, faster compound
- Suitable for stocks you truly want to own
- Higher capital efficiency, but more shares accumulated

### Conservative Wheel
- Lower Delta CSPs (0.10–0.20) → fewer assignments
- Mostly premium collection
- Lower yield per cycle but smoother

### Diversified Wheel
- 4–6 wheels across uncorrelated sectors simultaneously
- Reduces single-name risk
- Requires more capital and tracking

---

## Tracking Sheet / ตารางติดตาม

```
Wheel Ledger — [Ticker] — Started [Date]
══════════════════════════════════════════════════════
Date       Action            Premium    Notes
──────────────────────────────────────────────────────
2026-03-11 Sold $50 CSP      +$218      33 DTE
2026-04-18 ASSIGNED          —          Cost basis: $47.82
2026-04-21 Sold $55 CC       +$140      30 DTE
2026-05-21 EXPIRED OTM       —          Kept shares
2026-05-22 Sold $55 CC       +$155      30 DTE
2026-06-20 CALLED AWAY @$55  —          Cycle complete
──────────────────────────────────────────────────────
TOTAL PREMIUMS:  $513
CAPITAL GAIN:    $500  ($55 − $50) × 100
CYCLE P&L:       $1,013
DAYS:            101
ROI on $5K:      20.3%  (~73% annualized)
══════════════════════════════════════════════════════
```

---

## 4 Scenarios for Each Leg

### CSP Leg Scenarios

| # | Scenario | Outcome | Action |
|---|----------|---------|--------|
| 1 | Stock stays above Strike | ✅ Best | Keep premium, restart CSP |
| 2 | Stock dips near Strike | Watch | Let theta work; don't panic close |
| 3 | Stock breaks Strike | Assigned | Accept shares, go to CC leg |
| 4 | Stock crashes hard | ⚠️ Worst | Still assigned; premium softens partial loss only |

### CC Leg Scenarios

| # | Scenario | Outcome | Action |
|---|----------|---------|--------|
| 1 | Stock stays flat or slight rise | ✅ Best | Keep premium, sell new CC |
| 2 | Stock rises to Strike | Called away | Take profit, restart Wheel |
| 3 | Stock rips past Strike | ⚠️ Opportunity cost | Capped at Strike; accept it |
| 4 | Stock crashes | Hold | Premium softens but you keep losing shares |

---

## When the Wheel Goes Wrong

### Failure mode 1: Wheeling weak stocks
- Premium doesn't compensate for structural decline
- Cost basis drifts down with each CSP but stock keeps falling
- **Fix:** Stock quality > strategy mechanics. Pick businesses you'd own straight-up.

### Failure mode 2: Selling CC below cost basis
- Locks in a loss if assigned
- **Fix:** Be patient. Wait for stock to recover above cost basis before selling CC.
- Or sell CC very far OTM (Delta 0.10) to collect SOME premium without locking loss.

### Failure mode 3: Rolling forever to avoid assignment
- Each roll has costs and stretches risk
- Eventually you'll be wrong and lose more
- **Fix:** Accept assignment when probability is high — that's how the Wheel works.

### Failure mode 4: Over-allocation
- One Wheel = 50% of options capital
- Market shock → blowup
- **Fix:** ≤25% per Wheel, 3–6 Wheels diversified

### Failure mode 5: No earnings awareness
- CC sold over earnings → strong beat → unwanted call-away at Strike below explosive runup
- **Fix:** Check earnings calendar before each leg. Adjust DTE to avoid spans over events when possible.

---

## When to Step OFF the Wheel

- Stock fundamentals deteriorated (new competitor, accounting issue, etc.)
- Stock far above your last CC strike — you'd rather hold long-term
- Need capital elsewhere (taxes, life, better opportunity)
- Market regime shift (you'd rather hold cash / hedge with Puts)

---

## Key Numbers to Memorize

- **Min capital per Wheel:** Strike × 100 (no exceptions, cash-secured)
- **Suggested DTE:** 30–45 for both CSP and CC
- **Target Delta:**
  - Income CSP: 0.10–0.20
  - Ownership CSP: 0.30–0.40
  - Conservative CC: 0.15–0.25
  - Aggressive CC: 0.30–0.40
- **Max concentration per Wheel:** 20–25% of options capital
- **Cash buffer:** 20–30% of total
- **Annual return target (realistic):** 15–30% (NOT 100%+)
