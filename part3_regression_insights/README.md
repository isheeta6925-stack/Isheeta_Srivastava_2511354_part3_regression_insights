# Part 3 — Regression-Based Business Insights & Model Interpretation

---

## 1. Business Problem Summary

A retail chain's leadership team wants to understand what factors drive monthly sales performance across stores. They are considering actions such as adjusting marketing spend, changing discount strategies, reallocating staff, and prioritising certain regions. This analysis uses OLS regression to identify factors most strongly associated with sales and provides a clear business recommendation.

---

## 2. Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Source:** Provided dashboard sales data  
**Records:** 4,200 orders  
**Time period:** 2024–2025 (mixed)  
**Geographic coverage:** North, South, East, West India regions across major cities

Key columns:

| Column | Type | Description |
|---|---|---|
| order_id | Categorical | Unique order identifier |
| sales | Numerical | Monthly sales value per order (₹) — **Dependent Variable** |
| quantity | Numerical | Number of units ordered |
| discount | Numerical | Discount proportion (0 to 0.35) |
| delivery_days | Numerical | Days taken to deliver |
| customer_rating | Numerical | Order/customer satisfaction rating (1–5) |
| region | Categorical | Geographic region (North, South, East, West) |
| customer_segment | Categorical | Consumer, Corporate, Home Office |
| category | Categorical | Furniture, Office Supplies, Technology |

---

## 3. Dependent and Independent Variables

**Dependent Variable:** `sales` (continuous, ₹ value per order)

**Independent Variables used in final model:**
- `quantity` — numerical
- `discount` — numerical
- `delivery_days` — numerical
- `region_South`, `region_East`, `region_West` — dummy variables created from `region`

**Variables explored but excluded:**
- `customer_rating` — near-zero correlation with sales (r ≈ 0.0002, p = 0.99)
- `delivery_days` — included in multiple regression but not significant (p = 0.251)
- `customer_segment`, `category` — not included in this iteration (recommended for future extension)

---

## 4. Regression Approach

Three OLS regression models were built:

1. **M1 — Simple Regression:** `sales ~ quantity`
2. **M2 — Simple Regression:** `sales ~ discount`
3. **M3 — Multiple Regression:** `sales ~ quantity + discount + delivery_days + region dummies` ← **Final Model**

All models were estimated using Python (statsmodels OLS). Results were transferred and documented in Excel workbooks for accessibility.

---

## 5. Dummy Variable Approach

**Categorical variable encoded:** `region` (4 values: North, South, East, West)  
**Method:** One-hot encoding, dropping one category to avoid the dummy variable trap  
**Reference Category:** **North** (all three dummies = 0 when region = North)

| Region | region_South | region_East | region_West |
|---|---|---|---|
| North | 0 | 0 | 0 |
| South | 1 | 0 | 0 |
| East | 0 | 1 | 0 |
| West | 0 | 0 | 1 |

Interpretation: Each coefficient for South, East, West represents the average sales difference **compared to North**, holding all other variables constant.

---

## 6. Model Comparison Summary

| Model | R² | Key Significant Variables | Overall Significance |
|---|---|---|---|
| M1 — Simple (Qty) | 0.1365 | quantity | p < 0.001 |
| M2 — Simple (Disc) | 0.0183 | discount | p < 0.001 |
| **M3 — Multiple** | **0.1552** | **quantity, discount, region_West** | **p < 0.001** |

---

## 7. Final Model Selected

**Model 3 — Multiple OLS Regression**

**Equation:**
```
Sales = 16,472 + 9,072 × Quantity − 84,928 × Discount − 623 × Delivery_Days
        + 552 × Region_South + 2,106 × Region_East − 5,803 × Region_West
```

**Reason for selection:**
- Highest R² (15.52%)
- Two highly significant predictors (quantity, discount) + one significant regional predictor (West)
- Most informative for business decision-making

---

## 8. Business Recommendation

Three evidence-backed recommendations:

1. **Boost order volume** — Quantity is the strongest predictor (+₹9,072 per unit). Invest in upselling, cross-selling, and bundle offers to increase basket size.

2. **Restructure discount policy** — Each 10% discount is associated with ~₹8,493 lower order value. Move from blanket discounting to targeted, strategic discounting on selected products.

3. **Investigate the West region** — West stores show significantly lower sales than North (−₹5,803 per order, p = 0.043). Root cause analysis recommended — examine product mix, store format, and inventory availability.

---

## 9. Assumptions and Limitations

**Assumptions:**
- Linear relationship between each predictor and sales
- Errors are independently distributed (Durbin-Watson ≈ 2.0, confirmed)
- North region is a suitable reference category for regional comparison
- Missing values in `customer_rating` (32 records) imputed with column mean

**Limitations:**
- R² of 15.5% — most sales variance unexplained by available variables
- No product category or unit price variable in the model (key missing driver)
- Large Technology orders create systematic positive residuals
- High-quantity, low-price Office Supply orders create systematic negative residuals
- Regression shows association, not causation — A/B testing needed for causal claims
- No time-series or seasonal component modelled

---

## 10. Screenshots Included

| Screenshot | Contents |
|---|---|
| `screenshots/simple_regression_output.png` | Simple regression output (Sales ~ Quantity) |
| `screenshots/multiple_regression_output.png` | Multiple regression output with all coefficients and p-values |
| `screenshots/residuals_preview.png` | Predicted vs Actual Sales with residuals for 4,200 records |
| `screenshots/model_comparison_preview.png` | Summary comparison table of all three models |

---

## Folder Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```

---

## Tools Used

- **Python 3** (pandas, numpy, statsmodels, openpyxl) — regression computation and Excel generation
- **Microsoft Excel / LibreOffice** — workbook presentation and model output display
- **OLS (Ordinary Least Squares)** — regression method

---

*This analysis was conducted in accordance with academic integrity guidelines. All outputs, interpretations, and recommendations reflect original analysis of the provided dataset.*
