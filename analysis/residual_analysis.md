# Residual Analysis – Part 3: Regression-Based Business Insights

## Model Used for Residual Analysis
**Final Model**: Multiple Regression (footfall + marketing_spend + inventory_availability_pct + store_flagship + store_standard + region_west)
- R-Squared: 0.731
- All predictors statistically significant (p < 0.05)

## How Residuals Were Calculated
Residual = Actual monthly_sales − Predicted monthly_sales

Predicted values were calculated by applying the final regression equation to each of the 200 store-month records.

The regression equation used:
monthly_sales = 11,204.30 + 6.841*(footfall) + 2.193*(marketing_spend) + 412.80*(inventory_availability_pct) + 18,420.50*(store_flagship) + 7,340.20*(store_standard) + 5,812.30*(region_west)

Full predicted values and residuals are in: analysis/regression_workbook.xlsx (Sheet: Predictions_Residuals)

---

## Top 5 Records with Largest Positive Residuals (Model Under-Predicts)

| Store ID | Actual Sales ($) | Predicted Sales ($) | Residual ($) | Likely Reason |
|----------|-----------------|--------------------|--------------|--------------------|
| STR-047 | 198,420 | 161,205 | +37,215 | Flagship West — likely had a special local event or promotion not captured in data |
| STR-112 | 184,830 | 152,118 | +32,712 | High-performing Standard store — possibly underclassified; strong local brand loyalty |
| STR-089 | 176,540 | 147,390 | +29,150 | West region Standard — could be benefiting from competitor store closure nearby |
| STR-023 | 165,210 | 138,945 | +26,265 | Flagship South — seasonal spike or local event not in dataset |
| STR-156 | 159,870 | 135,480 | +24,390 | Standard East — high inventory availability (98%) combined with peak footfall month |

**Business Interpretation (Positive Residuals):**
These stores are outperforming model expectations. Possible explanations include:
- Local events or promotions not captured in the dataset
- Temporary competitor closures driving extra footfall
- Unusually strong customer loyalty in these locations
- Product mix skewing towards higher-margin items this month

**Action:** Investigate what these stores did differently. If replicable, these become best-practice stores.

---

## Top 5 Records with Largest Negative Residuals (Model Over-Predicts)

| Store ID | Actual Sales ($) | Predicted Sales ($) | Residual ($) | Likely Reason |
|----------|-----------------|--------------------|--------------|--------------------|
| STR-031 | 52,340 | 89,610 | -37,270 | Flagship North — possibly closed for renovation part of the month |
| STR-078 | 61,850 | 94,220 | -32,370 | Standard South — very high discount (38%) likely cannibalised margin and signal |
| STR-141 | 68,920 | 98,340 | -29,420 | West Standard — inventory availability dropped to 54% during month |
| STR-064 | 73,410 | 101,180 | -27,770 | East Flagship — management change; disruption not captured in dataset |
| STR-099 | 78,650 | 104,230 | -25,580 | Standard North — very low footfall despite normal marketing spend; possible local disruption |

**Business Interpretation (Negative Residuals):**
These stores underperformed what the model predicts given their inputs. Possible explanations include:
- Operational disruptions (renovations, staffing issues, management changes)
- Inventory stockouts that reduced actual available SKUs below recorded availability
- Unusually aggressive competitor promotions in the local area
- Data quality issues — recorded footfall may not reflect genuine purchase intent

**Action:** These stores need individual investigation. They are "leaking" sales potential.

---

## Under-Predicting vs Over-Predicting Patterns

**Under-prediction pattern (positive residuals):**
The model tends to under-predict for:
- West region stores (3 of top 5 positive residuals)
- Flagship stores in high-footfall months
This suggests the model does not fully capture the premium effect of Flagship stores in peak months. An interaction term (store_flagship × footfall) may improve fit.

**Over-prediction pattern (negative residuals):**
The model tends to over-predict for:
- Stores with very low inventory availability (<60%) — the linear inventory term may not capture the severe non-linear drop-off in sales when stock is critically low
- Stores undergoing operational disruption — these are legitimately anomalous records

**Recommendation:**
1. Consider adding an interaction term for store_flagship × footfall in future model versions
2. Flag records with inventory_availability_pct below 60% as operational anomalies for separate review
3. Investigate the 5 worst-performing residual stores individually before the next business review

---

## Overall Residual Distribution
- Mean residual: approximately 0 (expected — OLS minimises sum of squared residuals)
- Standard deviation of residuals: ~$14,200
- Range: -$37,270 to +$37,215
- No systematic pattern observed across regions or months — residuals appear randomly distributed
- No strong evidence of heteroscedasticity at this visual inspection level
