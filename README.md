# E-commerce Customer Behavior Analysis

## Business Question
What drives customer spending in an online clothing store, and where can the business increase revenue: subscriptions, discounts, or specific customer groups?

## Dataset
- Source: [Customer Shopping Trends Dataset (Kaggle)](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset), version with 37 missing review ratings added for cleaning practice
- 3,900 purchases, 18 columns: age, gender, item, category, purchase amount (USD), season, review rating, subscription status, shipping type, discount applied, previous purchases, payment method, purchase frequency

## Tools
Python (Pandas) · SQL (MySQL) · Tableau

## Process
1. **Cleaning (Pandas):** filled 37 missing review ratings with the category-wise median, converted column names to snake_case, dropped `promo_code_used` because it duplicated `discount_applied`
2. **Feature engineering:** created `age_group` (4 quartile-based groups) and `purchase_frequency_days` (converted text like "Weekly" into numbers)
3. **Analysis (SQL):** 10 business queries covering revenue by gender, subscriber vs non-subscriber spend, discount dependency by product, customer segmentation (New / Returning / Loyal), top products per category, and revenue by age group. Uses CTEs, subqueries and window functions (`ROW_NUMBER`)
4. **Dashboard (Tableau):** interactive dashboard with filters for category, gender, subscription and shipping type

## Key Findings
1. **Subscriptions don't raise spending.** Subscribers and non-subscribers spend about the same per order (~$60), so ~73% of revenue comes from non-subscribers simply because there are more of them (2,847 vs 1,053).
2. **Some products depend heavily on discounts.** Hats, Sneakers and Coats are sold with a discount in about 50% of purchases, compared with ~43% across all products.
3. **Clothing is the core category.** It accounts for 1,737 of 3,900 purchases (~45%), more than any other category.
4. **Revenue is spread evenly across age groups.** Each of the 4 age groups contributes between 24% and 27% of revenue, so no single age group drives the business.

## Dashboard
![Dashboard](dashboard/dashboard_full.jpg)

## Recommendations
- Redesign the subscription around spending (e.g. tiered rewards above a purchase amount), since it currently doesn't change how much customers spend.
- Test reducing discounts on Hats, Sneakers and Coats to check whether demand holds at full price and recover margin.
