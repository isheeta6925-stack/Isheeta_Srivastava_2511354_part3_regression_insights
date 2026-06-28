# Final Business Recommendation — Part 3: Regression-Based Business Insights

**Prepared for:** Leadership Team — Retail Chain Analytics  
**Analyst Role:** Business Analyst  
**Analysis Method:** OLS Regression (Simple & Multiple), N = 4,200 orders

---

## 1. Which Factors Appear Most Strongly Associated with Monthly Sales?

Based on the multiple regression model (M3), two variables are most strongly and statistically significantly associated with monthly sales:

| Factor | Direction | Statistical Strength | Practical Impact |
|---|---|---|---|
| **Order Quantity** | Positive (+) | Highly significant (p < 0.001) | +₹9,072 per additional unit |
| **Discount Rate** | Negative (−) | Highly significant (p < 0.001) | −₹8,493 per 10% discount increase |
| **Region: West** | Negative (−) | Significant (p = 0.043) | −₹5,803 vs North region |

**Delivery days, South region, and East region** showed no statistically significant association with sales in the multiple regression model.

---

## 2. Which Variables Should Leadership Focus On?

**Priority 1 — Quantity (Order Volume):**  
Quantity is the single strongest driver of sales in this dataset. Strategies that increase units per order — upselling, bundling, minimum order incentives, volume pricing tiers — are likely to have the highest measurable impact on sales performance.

**Priority 2 — Discount Management:**  
High discounts are associated with significantly lower sales values. While discounts may drive footfall or customer acquisition, the data suggests they reduce per-order revenue substantially. Leadership should evaluate whether discount-driven volume truly compensates for the revenue compression, and whether targeted discounts (on high-margin products only) can preserve revenue while maintaining customer appeal.

**Priority 3 — West Region Performance:**  
The West region has statistically significantly lower sales than the North region (−₹5,803 per order, p = 0.043), even after controlling for quantity, discounts, and delivery days. This deserves investigation — is it a product mix issue, a pricing issue, a store format issue, or a market maturity issue?

---

## 3. Which Variables Should NOT Be Over-Interpreted?

| Variable | Finding | Caution |
|---|---|---|
| **Delivery Days** | Coefficient = −₹623, p = 0.251 | Not statistically significant — do not draw conclusions about delivery speed from this model alone |
| **South Region** | Coefficient = +₹552, p = 0.841 | Not significantly different from North — avoid making region-specific policies based on this finding |
| **East Region** | Coefficient = +₹2,106, p = 0.485 | Not statistically significant — the difference could be due to random variation |
| **Customer Rating** | Correlation with sales ≈ 0.0 | Explored but found to have essentially zero linear relationship with sales in this dataset |

---

## 4. What Business Actions Would You Recommend?

Based on the regression evidence, here are three targeted recommendations:

### Action 1: Drive Volume Through Structured Upselling
Since each unit increase in quantity adds ~₹9,072 in sales (highly significant), invest in upselling and cross-selling programs at checkout or during customer interactions. Implement bundle offers (e.g., "Buy 5, get 1 free") to increase average basket size, particularly for Technology and Furniture categories where unit prices are higher.

### Action 2: Audit and Restructure Discounting Strategy
A 10% discount is associated with ~₹8,493 lower order value. The current blanket discounting approach may be eroding revenue without proportional volume benefit. Recommendation:
- Limit high discounts (>20%) to inventory clearance scenarios only.
- Use loyalty-based discounts rather than broad promotional discounts.
- Test targeted discounts on low-margin, high-volume products while protecting margin on Technology.

### Action 3: Investigate and Support the West Region
The West region shows significantly lower sales per order than North (−₹5,803, p = 0.043). Conduct a qualitative audit of:
- Store formats and product availability in West (Rajasthan, Madhya Pradesh, Goa, Maharashtra, Gujarat)
- Whether West stores are over-relying on discounts
- Whether West stores stock fewer Technology products (which are high-value)
- Whether regional demand patterns differ materially from North

---

## 5. What Risks and Limitations Should Leadership Keep in Mind?

| Risk / Limitation | Details |
|---|---|
| **Low overall R² (15.5%)** | The model explains only 15.5% of sales variance. The majority of what drives sales is not captured in this dataset or model — real decisions should integrate additional data. |
| **Missing key predictors** | Product category (Furniture vs Technology vs Office Supplies), store size, foot traffic, inventory availability, and competitor promotions are not in this model but likely matter significantly. |
| **Outlier sensitivity** | A handful of very large Technology orders (₹3–4 lakhs) have disproportionate influence on the model. The model was estimated on all 4,200 records including these outliers. |
| **Linearity assumption** | OLS regression assumes a linear relationship between each predictor and sales. In reality, the relationship between discount and sales may be non-linear (e.g., very high discounts could drive volume spikes). |
| **No time dimension** | This analysis treats all orders as equally comparable regardless of when they occurred. Seasonal and trend effects are not accounted for. |

---

## 6. Why Regression Shows Association, Not Causation

Regression analysis identifies **statistical association** — it shows that when X changes, Y tends to change in a predictable direction. However, it does not prove that X *causes* Y to change. In this analysis:

- **Quantity → Sales:** It is highly plausible that ordering more units causes higher sales. This association is likely partly causal. However, the direction may also partly run the other way — larger retailers (who generate higher sales naturally) may simply place larger orders.

- **Discount → Lower Sales:** This association could reflect reverse causality — discounts may be applied *because* products are selling poorly (to stimulate demand), meaning it's low sales that leads to discounts, not discounts that lead to low sales.

- **West Region → Lower Sales:** The region dummy captures many unmeasured differences between regions — demographics, economic conditions, store mix, product availability. The coefficient for West does not mean that "being West causes lower sales" — it means West stores, for reasons our model cannot fully explain, generate lower per-order revenue on average.

**The right framing for leadership:** Use regression findings as *directional signals* that warrant further investigation and controlled testing — not as definitive proof of cause and effect. For causal claims, A/B testing or natural experiments are needed.

---

## Summary

| Insight | Evidence | Recommended Action |
|---|---|---|
| Quantity is the top sales driver | p < 0.001, +₹9,072/unit | Focus on upselling and bundle strategies |
| Discount erodes per-order revenue | p < 0.001, −₹8,493 per 10% disc | Restructure discount policy to be targeted |
| West region underperforms North | p = 0.043, −₹5,803/order | Investigate store mix and product availability |
| Delivery days & most regions — not significant | p > 0.05 | Do not prioritise these in immediate actions |
