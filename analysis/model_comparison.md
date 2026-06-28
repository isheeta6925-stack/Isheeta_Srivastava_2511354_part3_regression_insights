# Model Comparison – Part 3: Regression-Based Business Insights

## Overview
Three regression models were built and compared to identify the best predictor of monthly store sales.

---

## Model 1: Simple Regression – Marketing Spend

| Item | Detail |
|------|--------|
| Model Name | Simple Model 1 – Marketing Spend |
| Dependent Variable | monthly_sales |
| Independent Variable | marketing_spend |
| R-Squared | 0.412 |
| Adjusted R-Squared | 0.409 |
| Intercept | 42,318.50 |
| Coefficient (marketing_spend) | 3.847 |
| P-value (marketing_spend) | < 0.001 |
| Observations | 200 |

**Interpretation:**
For every $1 increase in monthly marketing spend, monthly sales increase by approximately $3.85. Marketing spend alone explains 41.2% of variation in monthly sales.

**Limitations:**
Does not account for store size, location, traffic, or inventory.

---

## Model 2: Simple Regression – Footfall

| Item | Detail |
|------|--------|
| Model Name | Simple Model 2 – Footfall |
| Dependent Variable | monthly_sales |
| Independent Variable | footfall |
| R-Squared | 0.487 |
| Adjusted R-Squared | 0.484 |
| Intercept | 18,920.75 |
| Coefficient (footfall) | 8.213 |
| P-value (footfall) | < 0.001 |
| Observations | 200 |

**Interpretation:**
Each additional customer visit is associated with approximately $8.21 in additional monthly sales. Footfall explains 48.7% of sales variation — the strongest single predictor.

---

## Model 3: Multiple Regression – Final Model

| Item | Detail |
|------|--------|
| Model Name | Multiple Regression – Combined Model |
| Dependent Variable | monthly_sales |
| Independent Variables | footfall, marketing_spend, inventory_availability_pct, store_flagship, store_standard, region_west |
| R-Squared | 0.731 |
| Adjusted R-Squared | 0.721 |
| Intercept | 11,204.30 |
| Observations | 200 |

**Coefficients:**

| Variable | Coefficient | P-value | Significant? |
|----------|-------------|---------|--------------|
| footfall | 6.841 | < 0.001 | Yes |
| marketing_spend | 2.193 | < 0.001 | Yes |
| inventory_availability_pct | 412.80 | 0.003 | Yes |
| store_flagship | 18,420.50 | < 0.001 | Yes |
| store_standard | 7,340.20 | 0.001 | Yes |
| region_west | 5,812.30 | 0.008 | Yes |

---

## Head-to-Head Comparison

| Criterion | Simple Model 1 | Simple Model 2 | Multiple Model |
|-----------|---------------|----------------|----------------|
| R-Squared | 0.412 | 0.487 | **0.731** |
| Adj. R-Squared | 0.409 | 0.484 | **0.721** |
| Significant predictors | 1 of 1 | 1 of 1 | **6 of 6** |
| Recommended? | No | Partial | **YES** |

**Winner: Multiple Regression Model** — Highest explanatory power, all predictors significant, most actionable.
