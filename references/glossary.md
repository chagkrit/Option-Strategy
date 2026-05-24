# Glossary / อภิธานศัพท์ Option

Thai-English option terminology used throughout this plugin.

| Term | Thai | Plain meaning |
|------|------|---------------|
| Option | ออปชัน | Contract giving the right to buy/sell a stock at a set price by a set date |
| Call Option | คอลออปชัน | Right to BUY shares at Strike |
| Put Option | พุทออปชัน | Right to SELL shares at Strike |
| Strike Price | ราคาใช้สิทธิ์ | The price specified in the contract |
| Expiration / Maturity | วันหมดอายุ | The date the option contract expires |
| DTE | Days To Expiration | Days remaining until expiration |
| Premium | พรีเมียม | Money paid by buyer / received by seller when contract opens |
| Contract | สัญญา | For US equity options: 1 contract = 100 shares (always) |
| Assign / Assignment | โดนใช้สิทธิ์ | Seller is forced to buy or deliver shares per contract terms |
| OTM (Out of the Money) | นอกเงิน | Contract has no intrinsic value yet |
| ATM (At the Money) | ที่เงิน | Strike ≈ current price |
| ITM (In the Money) | ในเงิน | Contract has intrinsic value |
| Buy to Open | ซื้อเพื่อเปิดสถานะ | Open a Long position |
| Sell to Open | ขายเพื่อเปิดสถานะ | Open a Short position |
| Buy to Close | ซื้อกลับเพื่อปิดสถานะ | Close a Short position by buying back |
| Sell to Close | ขายกลับเพื่อปิดสถานะ | Close a Long position by selling out |
| Long Call | ลองคอล / ซื้อคอล | BUY a Call (bullish, capped loss = premium) |
| Long Put | ลองพุท / ซื้อพุท | BUY a Put (bearish or insurance) |
| Short Call | ขายคอล | SELL a Call (income, but high risk if naked) |
| Short Put | ขายพุท | SELL a Put (income + assignment obligation) |
| CSP | Cash-Secured Put | Sell Put backed by full cash for 100 shares |
| CC | Covered Call | Sell Call backed by 100+ owned shares |
| Wheel Strategy | วงจร Wheel | Continuous loop: CSP → assigned → CC → called away → repeat |
| Delta (Δ) | เดลตา | Price change of option per $1 stock move; assignment-prob proxy |
| Gamma (Γ) | แกมมา | Rate of change of Delta |
| Theta (Θ) | ธีตา | Daily time decay (sellers' friend, buyers' enemy) |
| Vega (V) | เวกา | Sensitivity to IV change |
| IV (Implied Volatility) | ความผันผวนคาดการณ์ | Market's expected volatility, baked into option price |
| IV Crush | IV ยุบ | Sharp drop in IV after a known event (earnings) |
| IV Rank / IV Percentile | IVR / IV% | Current IV vs 52-week range |
| ITM% / Probability ITM | โอกาสจบในเงิน | Estimated probability option finishes in-the-money (≈ assignment prob) |
| Implied Move | การเคลื่อนไหวคาดการณ์ | Expected stock move price-in by options ≈ (ATM Call + ATM Put) / Price |
| Break-even | จุดคุ้มทุน | Price where option P&L = 0 at expiry |
| Intrinsic Value | มูลค่าภายใน | (Stock − Strike) for ITM Call; (Strike − Stock) for ITM Put; else 0 |
| Time Value | มูลค่าเวลา | Premium − Intrinsic Value |
| Bid / Ask | ราคารับซื้อ / ราคาขาย | Best buy / best sell prices in the market |
| Spread | ส่วนต่างราคา | Ask − Bid; wider spread = worse fill |
| Open Interest (OI) | สถานะเปิด | Total outstanding contracts for that strike/expiry |
| Volume | ปริมาณซื้อขาย | Contracts traded today |
| Roll / Rolling | โรล / หมุน contract | Close existing + open new at different strike/expiry |
| Protective Put | พุทปกป้อง | Long Put bought to hedge owned shares |
| Married Put | พุทคู่ | Buy stock + Put on same day |
| Naked Call | คอลเปลือย | Short Call without owning shares — unlimited risk. NOT SUPPORTED in this plugin. |
| Collar | คอลลาร์ | Covered Call + Protective Put on same position (advanced) |
