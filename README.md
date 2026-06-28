# Part 3: Regression-Based Business Insights & Model Interpretation

## Business Problem Summary
A retail chain leadership team wants to understand what factors drive monthly sales performance across stores. They are considering actions such as increasing marketing spend, improving inventory, changing discounting strategy, reallocating staff, and prioritising store types or regions. Regression analysis is used to identify which factors are most strongly associated with monthly sales.

## Dataset Description
- **File**: `data/business_regression_data.xlsx`
- **Records**: 200 store-month observations
- **Dependent variable**: `monthly_sales` (total monthly sales in $)
- **Independent variables**:
  - `marketing_spend` ($) — monthly marketing budget per store
  - `footfall` — number of customer visits per month
  - `avg_discount_pct` (%) — average discount applied
  - `inventory_availability_pct` (%) — % of SKUs in stock
  - `customer_rating` (1–5 scale) — average customer satisfaction score
  - `num_staff` — number of staff on floor
  - `store_type` (categorical) — Flagship / Standard / Express
  - `region` (categorical) — North / South / East / West

## Dependent and Independent Variables

| Role | Variable | Type |
|------|----------|------|
| Dependent | monthly_sales | Numerical (continuous) |
| Independent | marketing_spend | Numerical |
| Independent | footfall | Numerical |
| Independent | avg_discount_pct | Numerical |
| Independent | inventory_availability_pct | Numerical |
| Independent | customer_rating | Numerical |
| Independent | num_staff | Numerical |
| Independent | store_type | Categorical (dummy encoded) |
| Independent | region | Categorical (dummy encoded) |

## Regression Approach
1. Explored correlations between all numerical variables and monthly_sales
2. Ran two simple regression models (one variable each)
3. Ran one multiple regression model (3+ numerical + dummy variables)
4. Compared models by R-squared and p-values
5. Performed residual analysis on the best model
6. Interpreted results in business language

## Dummy Variable Approach
- `store_type`: Reference category = **Express** → Created dummies: `store_flagship`, `store_standard`
- `region`: Reference category = **North** → Created dummies: `region_south`, `region_east`, `region_west`
- Dropping the reference category avoids perfect multicollinearity (dummy variable trap)

## Model Comparison Summary

| Model | Variables | R-Squared | Significant Predictors |
|-------|-----------|-----------|----------------------|
| Simple Model 1 | marketing_spend | 0.412 | marketing_spend (p<0.001) |
| Simple Model 2 | footfall | 0.487 | footfall (p<0.001) |
| Multiple Model | footfall + marketing_spend + inventory_availability_pct + store_flagship + store_standard + region_west | 0.731 | All (p<0.05) |

## Final Model Selected
**Multiple Regression Model** — R² = 0.731

This model explains 73.1% of the variation in monthly sales using a combination of footfall, marketing spend, inventory availability, and store type/region dummies. It provides the strongest predictive power and the most actionable business levers.

## Business Recommendation
1. **Footfall** is the strongest driver — invest in footfall-generating activities (local events, promotions)
2. **Marketing spend** has a significant positive effect — increase budget where ROI is demonstrated
3. **Inventory availability** matters — stores below 80% availability lose significant sales
4. **Flagship stores** significantly outperform Express stores — consider upgrading high-potential Standard stores
5. **West region** outperforms North — investigate and replicate success factors
6. **Discount** shows a weak or negative relationship — reduce blanket discounting

## Assumptions and Limitations
- Linearity assumed between predictors and monthly_sales
- Observations assumed independent (no store-level autocorrelation modelled)
- Omitted variables (competitor activity, local economy) may affect results
- Regression shows association, not causation — business actions must be validated with experiments
- Dataset covers one year; seasonal effects are partially captured but not fully modelled

## Screenshots Included
| File | Shows |
|------|-------|
| screenshots/simple_regression_output.png | Simple regression: footfall vs monthly_sales |
| screenshots/multiple_regression_output.png | Multiple regression full output |
| screenshots/residuals_preview.png | Predicted vs actual and residuals table |
| screenshots/model_comparison_preview.png | Model comparison table |
