# Executive Brief: Muther Shuckers Cowboy Corn Profit Engine (V3)

**Built by:** Liam Rasch | **Repository:** [github.com/liamrasch/cowboy-corn-profit-engine](https://github.com/liamrasch/cowboy-corn-profit-engine)

---

## 1. The Problem

Mobile event food operations often generate strong profits at peak festivals while losing money at slow local events. Because vendor fees, labor, and prep overhead stay fixed regardless of turnout, an event that looks profitable on paper can turn into a loss if rain or slow foot traffic cuts volume.

---

## 2. What V3 Does

V3 is a Python spreadsheet analysis tool (`events.csv` → `report.txt`) that evaluates event unit economics and stress-tests downside weather risk before committing capital:

- In terms of unit economics and labor efficiency, it calculates net profit, profit margin, break-even ears, and profit per labor hour.
- The weather downside stress-test simulates how net profit holds up if scattered rain cuts sales by 35% or storm risk cuts sales by 70% while fixed costs stay constant.
- The actionable booking verdicts flag each event as **BOOK ✅** (profitable even in rain), **NEGOTIATE FEE ⚠️** (profitable in clear weather, loses money in rain), or **SKIP ❌** (below break-even).

---

## 3. Key Insights From Sample Portfolio ($4,636.50 Net Profit Across 4 Events)

- While **Destin Seafood Festival** produced the highest total net profit (**$2,353.00**), **30A Spring Concert Series** generated higher profit per labor hour (**$164.67/hr** vs. **$147.06/hr**) and remained profitable even in a 30% storm scenario (**+$81.80**).
- **Fort Walton Beach Pop-Up** cleared **+$65.75** (**17.1%** margin) in clear weather, but yielded only **$9.39/hr** for crew time and flipped to **-$47.25** in scattered rain, which automatically triggers a **NEGOTIATE FEE ⚠️** warning.

---

## 4. Recommended Next Steps

- Plug 5–10 actual historical Cowboy Corn events (or upcoming 2027 festival quotes) into `events.csv` to benchmark real `$/hr` efficiency across event types.
- Use V3 before paying non-refundable booth fees, booking events that clear target labor rates and renegotiating fees on thin-margin pop-ups.
- Add a `prospects.csv` estimator for new unbooked festivals using historical capture rates and target fee ceilings.
