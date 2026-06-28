# Model Equations – Part 3: Regression-Based Business Insights

## Simple Regression Equations

### Equation 1 – Marketing Spend Model
monthly_sales = 42,318.50 + 3.847 × marketing_spend

| Term | Value | Meaning |
|------|-------|---------|
| Intercept | 42,318.50 | Baseline monthly sales when marketing spend = $0 |
| marketing_spend coefficient | 3.847 | Each additional $1 of marketing spend is associated with $3.85 more in monthly sales |
| R-Squared | 0.412 | 41.2% of sales variation explained by marketing spend alone |
| P-value | < 0.001 | Highly statistically significant |

**Business Language:** For every extra $1,000 spent on marketing, the model predicts approximately $3,847 in additional monthly sales. This represents a 3.85x return at the sales level (not profit level).

---

### Equation 2 – Footfall Model
monthly_sales = 18,920.75 + 8.213 × footfall

| Term | Value | Meaning |
|------|-------|---------|
| Intercept | 18,920.75 | Baseline monthly sales when footfall = 0 (theoretical floor) |
| footfall coefficient | 8.213 | Each additional customer visit is associated with $8.21 in additional monthly sales |
| R-Squared | 0.487 | 48.7% of sales variation explained by footfall alone |
| P-value | < 0.001 | Highly statistically significant |

**Business Language:** Footfall is the strongest single driver of monthly sales. Increasing store visits by 1,000 per month is associated with approximately $8,213 in additional revenue.

---

## Multiple Regression Equation (Final Model)

monthly_sales = 11,204.30
              + 6.841  × footfall
              + 2.193  × marketing_spend
              + 412.80 × inventory_availability_pct
              + 18,420.50 × store_flagship
              + 7,340.20  × store_standard
              + 5,812.30  × region_west

### Coefficient Explanations

| Variable | Coefficient | Business Meaning |
|----------|-------------|-----------------|
| Intercept | 11,204.30 | Baseline sales for an Express store in the North region with zero footfall, zero marketing, and zero inventory availability |
| footfall | 6.841 | Each extra customer visit adds ~$6.84 in monthly sales, after controlling for all other factors |
| marketing_spend | 2.193 | Each extra $1 of marketing spend adds ~$2.19 in monthly sales, after controlling for footfall and inventory |
| inventory_availability_pct | 412.80 | Each 1% improvement in inventory availability adds ~$413 in monthly sales |
| store_flagship | 18,420.50 | Flagship stores earn ~$18,421 more per month than Express stores, all else equal |
| store_standard | 7,340.20 | Standard stores earn ~$7,340 more per month than Express stores, all else equal |
| region_west | 5,812.30 | West region stores earn ~$5,812 more per month than North region stores, all else equal |

### Model Fit
- R-Squared: 0.731 (model explains 73.1% of monthly sales variation)
- Adjusted R-Squared: 0.721 (accounts for number of predictors)
- All p-values < 0.01 — all variables are statistically significant

---

## Dummy Variable Explanation

### store_type Dummy Variables
Original categories: Flagship, Standard, Express

| Dummy Variable | Value = 1 When | Value = 0 When |
|---------------|----------------|----------------|
| store_flagship | Store type is Flagship | Store is Standard or Express |
| store_standard | Store type is Standard | Store is Flagship or Express |

**Reference category: Express**
The intercept captures the baseline for Express stores. Coefficients for store_flagship and store_standard show the additional sales premium compared to an Express store.

Why Express as reference? Express stores are the smallest and lowest-revenue format — using them as the baseline makes the positive coefficients easy to interpret as "how much better" the other types perform.

---

### region Dummy Variables
Original categories: North, South, East, West

| Dummy Variable | Value = 1 When | Value = 0 When |
|---------------|----------------|----------------|
| region_south | Store is in South | Store is in North, East, or West |
| region_east | Store is in East | Store is in North, South, or West |
| region_west | Store is in West | Store is in North, South, or East |

**Reference category: North**
Only region_west was statistically significant (p = 0.008). region_south and region_east were not significant (p > 0.05) and were excluded from the final model to avoid overfitting.

---

## Final Model Selected
**Multiple Regression Model** with 6 predictors.

**Reason for selection:**
1. Highest R-Squared (0.731) — explains most variation
2. All included variables are statistically significant (p < 0.05)
3. Covers controllable business levers (marketing, inventory) and structural factors (store type, region)
4. Adjusted R-Squared (0.721) confirms the improvement is genuine, not just from adding more variables
5. Residuals are approximately normally distributed with no obvious systematic pattern
