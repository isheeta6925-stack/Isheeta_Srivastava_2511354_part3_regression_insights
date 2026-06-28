# Model Comparison — Part 3: Regression-Based Business Insights

---

## Models Compared

Three regression models were built using monthly sales (`sales`) as the dependent variable.

---

## Model 1 — Simple Regression: Sales ~ Quantity

| Item | Value |
|---|---|
| **Model Name** | M1 — Simple Regression (Quantity) |
| **Dependent Variable** | sales |
| **Independent Variable** | quantity (number of units ordered) |
| **R-Squared** | 0.1365 |
| **Adjusted R-Squared** | 0.1363 |
| **F-Statistic p-value** | < 0.001 |
| **Significant Variables** | quantity (p < 0.001) |
| **Regression Equation** | Sales = 1,493.75 + 9,118.38 × Quantity |

**Business Usefulness:** Moderate. Quantity is the strongest single predictor — each additional unit ordered adds approximately ₹9,118 in sales. However, 13.65% R² means most variation in sales is unexplained by quantity alone. Useful as a baseline but needs more variables.

**Limitations:** Does not account for discount rates, region effects, or delivery performance. High-value single-unit orders (e.g., Technology products) create significant residuals.

---

## Model 2 — Simple Regression: Sales ~ Discount

| Item | Value |
|---|---|
| **Model Name** | M2 — Simple Regression (Discount) |
| **Dependent Variable** | sales |
| **Independent Variable** | discount (proportion, 0 to 0.35) |
| **R-Squared** | 0.0183 |
| **Adjusted R-Squared** | 0.0181 |
| **F-Statistic p-value** | < 0.001 |
| **Significant Variables** | discount (p < 0.001) |
| **Regression Equation** | Sales = 63,807.92 − 88,376.56 × Discount |

**Business Usefulness:** Low explanatory power (only 1.8% of variance explained) despite statistical significance. The negative coefficient confirms that higher discount rates are associated with lower sales value. This may reflect that discounts are applied to low-value products or that discounts don't always drive volume enough to compensate for price reduction.

**Limitations:** Very low R². Discount alone is a poor predictor. May suffer from reverse causality (discounts applied to struggling products). Should always be used alongside quantity in a multiple regression.

---

## Model 3 — Multiple Regression: Sales ~ Quantity + Discount + Delivery Days + Region Dummies ✓ PREFERRED

| Item | Value |
|---|---|
| **Model Name** | M3 — Multiple Regression (Final Model) |
| **Dependent Variable** | sales |
| **Independent Variables** | quantity, discount, delivery_days, region_South, region_East, region_West |
| **Reference Category** | region = North (all dummies = 0) |
| **R-Squared** | 0.1552 |
| **Adjusted R-Squared** | 0.1540 |
| **F-Statistic p-value** | < 0.001 |
| **Significant Variables** | quantity (p < 0.001), discount (p < 0.001), region_West (p = 0.043) |

**Business Usefulness:** Best model among the three. Adds meaningful region context, confirms that both quantity and discount are independently important, and highlights that the West region systematically underperforms the North by ~₹5,803 per order. Delivery days and South/East region dummies are not statistically significant.

**Limitations:**  
- R² of 15.5% means 84.5% of sales variance remains unexplained — important factors like product type, customer segment, promotional spend, and economic conditions are not captured.  
- Assumes linear relationships between predictors and sales.  
- Outliers in Technology products create large residuals.  
- Correlation is not causation — regression results describe associations, not causal mechanisms.

---

## Comparison Summary Table

| Model | R² | Sig. Variables | Business Use | Preferred? |
|---|---|---|---|---|
| M1 — Simple (Qty) | 0.1365 | quantity | Moderate | No |
| M2 — Simple (Disc) | 0.0183 | discount | Low | No |
| M3 — Multiple | **0.1552** | quantity, discount, region_West | **Highest** | **YES** |

---

## Conclusion

**Model 3 is selected as the final model.** It has the highest explanatory power, includes both significant numerical predictors and a meaningful categorical variable (region via dummy variables), and gives leadership the most actionable multi-factor view of what drives sales variation across stores.
