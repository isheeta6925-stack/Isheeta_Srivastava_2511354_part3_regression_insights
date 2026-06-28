# Final Business Recommendation – Part 3: Regression Insights

## Which Factors Are Most Strongly Associated with Monthly Sales?

Based on the multiple regression model (R² = 0.731), the following factors show the strongest statistically significant association with monthly sales, ranked by impact:

| Rank | Factor | Impact | P-value |
|------|--------|--------|---------|
| 1 | Store type – Flagship | +$18,421/month vs Express | < 0.001 |
| 2 | Footfall (customer visits) | +$6.84 per visit | < 0.001 |
| 3 | Store type – Standard | +$7,340/month vs Express | 0.001 |
| 4 | Region – West | +$5,812/month vs North | 0.008 |
| 5 | Inventory availability | +$413 per 1% improvement | 0.003 |
| 6 | Marketing spend | +$2.19 per $1 spent | < 0.001 |

---

## Which Variables Should Leadership Focus On?

### 1. Footfall — Top Priority
Footfall is the single most powerful continuous driver. For every 1,000 additional visitors per month, the model predicts ~$6,841 more in sales.

**Recommended actions:**
- Invest in local visibility (signage, local digital advertising, events)
- Partner with nearby businesses to drive traffic
- Analyse which stores have declining footfall and address root causes immediately

### 2. Marketing Spend — High Priority
Marketing spend shows a clear and significant positive relationship. Every $1,000 increase in monthly marketing spend is associated with approximately $2,193 in additional sales.

**Recommended actions:**
- Increase marketing budgets for high-footfall-potential stores
- Redirect marketing spend from low-return channels to footfall-driving tactics
- Test spend increases in West region stores first, where baseline performance is already higher

### 3. Inventory Availability — Medium-High Priority
Each 1% improvement in inventory availability is associated with $413 more in monthly sales. A store moving from 75% to 90% availability would be expected to gain approximately $6,195/month.

**Recommended actions:**
- Set a minimum inventory availability threshold of 85% for all stores
- Prioritise restocking in high-footfall, high-conversion stores
- Investigate stores consistently below 80% availability for supply chain issues

### 4. Store Type Upgrade — Strategic Priority
Flagship stores significantly outperform Express stores (+$18,421/month). Standard stores also outperform Express (+$7,340/month).

**Recommended actions:**
- Identify high-footfall Express stores that are candidates for upgrading to Standard format
- Evaluate ROI of format upgrades based on the coefficient values
- Do not upgrade stores in low-footfall locations — store type premium requires a customer base to activate

### 5. West Region — Investigate and Replicate
West region stores generate ~$5,812 more per month than North region stores, after controlling for all other factors.

**Recommended actions:**
- Audit what West region stores do differently (store operations, local partnerships, staff training)
- Run a structured knowledge-transfer programme from West to other regions

---

## Which Variables Should Not Be Over-Interpreted?

### avg_discount_pct
Discount percentage was tested and showed a near-zero or weakly negative coefficient. This is an important finding: blanket discounting does not appear to drive incremental sales volume at the aggregate level.

**Caution:** Do not interpret this as "discounts have no effect ever." Discounts may drive volume but at the cost of margin. The regression is on sales revenue, not units sold. Deep discounting can increase units while reducing total sales value — consistent with a near-zero coefficient.

**Action:** Reduce blanket promotional discounting. Focus discounts on specific high-value conversion moments rather than store-wide events.

### customer_rating
Customer rating was not statistically significant in the multiple regression model (p > 0.05 after controlling for other variables). This does not mean satisfaction is unimportant — it likely means rating improvements take time to translate into sales, or that the effect is captured through footfall (satisfied customers return more often).

**Caution:** Do not deprioritise customer experience based on this result. Track it as a lagging indicator of future footfall.

### num_staff
Number of staff was tested but showed high collinearity with store_type. In the presence of the store_type dummies, its independent contribution was not significant. Staff levels appear to be a consequence of store type rather than an independent sales driver.

---

## What Business Action Would You Recommend?

**Immediate (0–30 days):**
1. Require all stores to maintain minimum 85% inventory availability — this is a quick win with a clear financial impact (~$413/month per 1% improvement)
2. Audit the top 10 worst residual stores (model significantly over-predicts their sales) — these are stores leaving money on the table due to operational issues

**Short-term (1–3 months):**
3. Increase marketing spend by 15–20% for stores in the West region and for Flagship stores — these show the highest baseline performance
4. Launch a footfall improvement programme for stores in the bottom quartile of footfall — partner with local community organisations, increase signage, run footfall-driving local events

**Strategic (3–12 months):**
5. Evaluate 5–10 high-potential Express stores for format upgrade to Standard — use the regression coefficient ($7,340/month premium) to calculate payback period
6. Replicate West region success factors across South and East regions through structured knowledge transfer

---

## Why Regression Shows Association, Not Causation

This is a critical limitation leadership must understand before acting:

1. **Confounding variables exist.** A store with high footfall may also have better management, a better location, and a larger customer catchment area. We cannot isolate which factor is truly "causing" higher sales from observational data alone.

2. **Reverse causality is possible.** Higher sales may allow stores to afford more marketing spend — meaning the direction of effect could run both ways.

3. **The model is correlational.** If leadership increases marketing spend in a low-footfall location with poor inventory, the model's predicted lift may not materialise because the other conditions are not met.

4. **To establish causation, experiment.** Before committing large budgets based on regression findings, run a controlled test: increase marketing spend in a randomly selected subset of comparable stores and measure the actual sales difference. This is the only way to confirm the causal relationship.

**Bottom line:** Use regression to identify where to focus, but validate high-stakes decisions with real-world experiments before scaling investment.

---

## Risks and Limitations Leadership Should Keep in Mind

1. R² = 0.731 — approximately 27% of sales variation is still unexplained. Unknown factors are at work.
2. The dataset covers one year. Seasonal patterns may be partially confounded with regional or store-type effects.
3. Interaction effects (e.g., does marketing spend work better in Flagship stores?) were not tested — future analysis should explore this.
4. Outlier stores (very high positive or negative residuals) indicate that some stores operate under fundamentally different conditions than the model captures.
5. The model should be retrained annually as market conditions evolve.
