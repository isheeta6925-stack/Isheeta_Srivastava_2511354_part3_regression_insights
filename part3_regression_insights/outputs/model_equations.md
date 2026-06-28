# Model Equations — Part 3: Regression-Based Business Insights

---

## Simple Regression Equations

### Model 1 — Sales ~ Quantity

**Equation:**
```
Sales = 1,493.75 + 9,118.38 × Quantity
```

**Coefficient Explanation:**

| Term | Value | Meaning |
|---|---|---|
| Intercept | ₹1,493.75 | Estimated base sales when zero units are ordered (theoretical; rarely occurs) |
| Quantity | ₹9,118.38 | Each additional unit ordered is associated with ₹9,118 more in monthly sales |

**Business language:** "On average, every extra unit a customer orders brings in approximately ₹9,118 in sales revenue."

---

### Model 2 — Sales ~ Discount

**Equation:**
```
Sales = 63,807.92 − 88,376.56 × Discount
```

**Coefficient Explanation:**

| Term | Value | Meaning |
|---|---|---|
| Intercept | ₹63,807.92 | Estimated sales when no discount is applied (0%) |
| Discount | −₹88,376.56 | For every 1-unit increase in discount (i.e., 100% discount), sales drop by ₹88,377 |
| Practical interpretation | −₹8,837.66 per 10% discount | A 10% discount (0.10 change) is associated with ₹8,838 lower order value |

**Business language:** "Applying higher discounts is associated with lower sales values per order. Each 10% increase in discount is linked to roughly ₹8,838 less revenue per transaction."

---

## Multiple Regression Equation

### Model 3 — Final Selected Model

**Equation:**
```
Sales = 16,472 + 9,072 × Quantity − 84,928 × Discount − 623 × Delivery_Days 
        + 552 × Region_South + 2,106 × Region_East − 5,803 × Region_West
```

**Coefficient Explanation:**

| Variable | Coefficient | P-Value | Significance | Business Meaning |
|---|---|---|---|---|
| **Intercept** | ₹16,472 | < 0.001 | ✓ Significant | Baseline sales for a North region order with 0 discount, 0 quantity, 0 delivery days |
| **Quantity** | +₹9,072 | < 0.001 | ✓ Highly Significant | Each unit added increases expected sales by ~₹9,072, holding all else equal |
| **Discount** | −₹84,928 | < 0.001 | ✓ Highly Significant | A 10% discount is associated with ~₹8,493 lower sales per order |
| **Delivery Days** | −₹623 | 0.251 | ✗ Not Significant | Each extra delivery day is linked to ~₹623 lower sales, but this is statistically weak (p=0.251) |
| **Region: South** | +₹552 | 0.841 | ✗ Not Significant | South region orders earn ~₹552 more than North — not meaningful |
| **Region: East** | +₹2,106 | 0.485 | ✗ Not Significant | East region earns ~₹2,106 more than North — not statistically significant |
| **Region: West** | −₹5,803 | 0.043 | ✓ Significant | West region orders earn ~₹5,803 **less** than North, even after controlling for other factors |

---

## Dummy Variable Explanation

**Categorical variable encoded:** `region` (4 categories: North, South, East, West)

**Method used:** One-hot encoding with **North as the reference category.**

| Region | region_South | region_East | region_West |
|---|---|---|---|
| North (reference) | 0 | 0 | 0 |
| South | 1 | 0 | 0 |
| East | 0 | 1 | 0 |
| West | 0 | 0 | 1 |

**Why North is the reference category:**  
North is chosen as the baseline because it is the region with the largest number of key cities (Delhi, Noida, Gurugram, Jaipur, Ludhiana) in the dataset, making it a natural and interpretable anchor. All coefficients for South, East, and West represent the **difference in expected sales compared to North**, holding all other variables constant.

**Dummy variable trap avoidance:**  
Only 3 dummies are created for 4 categories. If all 4 were included, perfect multicollinearity would occur (the 4th is always predictable from the other 3). Dropping North as the 4th category avoids this trap.

---

## Final Model Selected

**Selected Model: M3 — Multiple Regression**

**Reasons for selection:**
1. **Highest R² (0.1552)** — Explains 15.5% of sales variance vs 13.65% (M1) and 1.83% (M2)
2. **Combines the best of M1 and M2** — Both quantity and discount remain significant in the combined model
3. **Adds regional insight** — Region_West is statistically significant, providing actionable geographic intelligence
4. **More realistic** — Real-world sales are influenced by multiple factors simultaneously; a multivariate model better reflects this complexity
5. **Overall model significance** — F-statistic p-value < 0.001 confirms the model is jointly significant

**Limitations of the final model:**  
- R² of 15.5% means 84.5% of variance is still unexplained  
- Missing variables: product category, unit price, store size, foot traffic, competitor activity  
- Assumes linearity between predictors and sales  
- Not suitable for forecasting individual store sales with precision; best used for identifying directional drivers at a portfolio level
