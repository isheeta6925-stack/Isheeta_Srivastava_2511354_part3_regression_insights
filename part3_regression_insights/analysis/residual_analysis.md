# Residual Analysis — Part 3: Regression-Based Business Insights

**Model Used:** M3 — Multiple Regression  
**Formula:** Sales = 16,472 + 9,072 × Quantity − 84,928 × Discount − 623 × Delivery_Days + 552 × Region_South + 2,106 × Region_East − 5,803 × Region_West

---

## How Residuals Were Calculated

**Residual = Actual Sales − Predicted Sales**

- Positive residual → Model under-predicted → Store performed **better** than expected
- Negative residual → Model over-predicted → Store performed **worse** than expected

---

## Top 5 Records with Largest POSITIVE Residuals (Model Under-Predicted)

| Order ID | Region | Category | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|---|---|---|---|---|---|
| DB-2025-501726 | South | Technology | 4,27,418.19 | 99,141.56 | +3,28,276.63 |
| DB-2024-503471 | East | Technology | 4,25,460.41 | 1,06,187.52 | +3,19,272.89 |
| DB-2025-502726 | South | Technology | 4,21,684.91 | 1,05,879.41 | +3,15,805.50 |
| DB-2025-500375 | North | Technology | 4,13,321.08 | 1,00,457.87 | +3,12,863.21 |
| DB-2024-503454 | West | Technology | 4,10,583.10 | 99,524.03 | +3,11,059.07 |

**Business Interpretation of Positive Residuals:**  
All five records are in the **Technology** category. These stores or orders generated far more revenue than the model predicted based on quantity, discount, and region alone. This suggests:

- High-value Technology products (Copiers, Accessories, Phones) create order-level sales spikes that cannot be explained by unit count alone — **product price** and **product mix** are major missing factors.
- These stores may have sold high-ASP (average selling price) products in premium configurations.
- The model is systematically **under-predicting** for Technology-heavy orders because it has no product category or unit price information.

---

## Top 5 Records with Largest NEGATIVE Residuals (Model Over-Predicted)

| Order ID | Region | Category | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|---|---|---|---|---|---|
| DB-2025-502540 | South | Office Supplies | 1,740.92 | 1,05,256.54 | −1,03,515.62 |
| DB-2025-500223 | South | Office Supplies | 1,627.44 | 1,04,633.67 | −1,03,006.23 |
| DB-2024-503966 | North | Office Supplies | 3,846.33 | 1,05,949.98 | −1,02,103.65 |
| DB-2024-502800 | North | Office Supplies | 1,463.81 | 1,03,458.50 | −1,01,994.69 |
| DB-2024-503755 | North | Office Supplies | 5,389.37 | 1,06,572.85 | −1,01,183.48 |

**Business Interpretation of Negative Residuals:**  
All five records are in the **Office Supplies** category with very low actual sales values. The model predicted ~₹1,04,000–₹1,06,000 because the quantity ordered was high (driving the prediction up), but actual revenue was only ₹1,500–₹5,400. This is because:

- Office Supplies products have **very low unit prices** — a large quantity order of pens, labels, or binders generates very low sales value.
- The model treats each unit sold equally (uniform +₹9,072 coefficient) but ignores that unit price varies drastically by product category.
- The model is systematically **over-predicting** for high-quantity, low-price Office Supplies orders.

---

## Under-Prediction and Over-Prediction Patterns

| Pattern | Affected Stores | Reason |
|---|---|---|
| **Under-prediction** | Technology category, all regions | High per-unit price; small quantities → huge sales |
| **Over-prediction** | Office Supplies category, North & South | Low per-unit price; large quantities → tiny sales |
| **Accurate predictions** | Mid-range Furniture & Technology items | These align with the model's average assumptions |

---

## Key Finding

The largest source of residual error is the **absence of product category and unit price** in the model. The model uses quantity as a proxy for sales volume, but a single Copier order can generate ₹3,00,000+ in sales while an order of 10 binders generates ₹2,000. Including `category` as a dummy variable or using `average unit price` as a predictor would substantially reduce residuals and improve R² beyond 15.5%.

**Recommendation:** Add product category dummies and/or average unit value to the model in future iterations to capture this price-quantity interaction effect.
