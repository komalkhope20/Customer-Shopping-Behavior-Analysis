# Customer Shopping Behavior Analysis

End-to-end data analysis of 3,900 retail customers using **Python, MySQL and Power BI**: data cleaning, SQL analysis of ten business questions, and a one-page interactive dashboard with recommendations.

![Customer Shopping Behavior Dashboard](Dashboard.jpg)

## Project overview

The project answers questions about revenue, spend, discounts, subscriptions and customer loyalty:

- Which categories, genders and age groups generate the most revenue?
- Do men and women spend differently per customer?
- Which products are discounted most often?
- Are repeat buyers more likely to subscribe?
- How are customers split by number of previous purchases?

## Dataset

- File: `customer_shopping_behavior.csv`
- Size: 3,900 rows, 18 columns, one row per customer
- Columns: Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Size, Color, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, Frequency of Purchases
- Source: **[add the dataset source and whether it is real or synthetic]**

## Tools

| Tool | Use |
|---|---|
| Python (pandas, SQLAlchemy, PyMySQL) | Cleaning, feature creation, loading into MySQL |
| MySQL | Database `project1`, table `customer_shop_beh`, ten analysis queries |
| Power BI | One-page dashboard with KPIs, charts, slicers and recommendations |

## Workflow

```
customer_shopping_behavior.csv
        |  Python (pandas): clean + feature engineering
        v
MySQL (project1.customer_shop_beh)  -->  SQL analysis (10 queries)
        |
        v
Power BI dashboard + recommendations
```

## Data cleaning (Python)

Notebook: `csb.ipynb`

- Inspected the data with `head`, `info` and `describe`.
- Found 37 missing `Review Rating` values (of 3,900) and filled them with the **median rating of each category**.
- Renamed columns to snake_case; `Purchase Amount (USD)` became `purchase_amount`.
- Created `age_group` with `pd.qcut` (4 quartile groups: Young Adult, Adult, Middle-aged, Senior; boundaries at ages 31, 44 and 57).
- Dropped `promo_code_used` because it was identical to `discount_applied` on every row.
- Created a numeric day-interval column from `frequency_of_purchases` (not used in the SQL queries or dashboard).
- Loaded the result into MySQL with SQLAlchemy and PyMySQL.

## SQL analysis

File: `customer_shoppind_behaviour_queries.sql`

| # | Question | Techniques |
|---|---|---|
| Q1 | Revenue by gender | SUM, GROUP BY |
| Q2 | Discounted purchases above the average purchase amount | Subquery |
| Q3 | Top 5 products by average rating | AVG, LIMIT |
| Q4 | Average purchase: Standard vs Express shipping | AVG |
| Q5 | Do subscribers spend more? | AVG, SUM, COUNT |
| Q6 | Top 5 products by discount rate | CASE |
| Q7 | New / Returning / Loyal segments | CTE, CASE |
| Q8 | Top 3 products per category | CTE, DENSE_RANK |
| Q9 | Are repeat buyers more likely to subscribe? | CASE, conditional rate |
| Q10 | Revenue by age group | SUM, GROUP BY |

**Definitions used**

- Segments (Q7), based on previous purchases (range 1 to 50): New 1 to 16, Returning 17 to 33, Loyal 34 to 50. These are equal-width bands chosen for this project.
- Repeat buyer (Q9): more than 5 previous purchases.

## Dashboard

File: `project1.pbix` (PDF export: `dashboard.pdf`)

One page with:

- Slicers: Category, Payment method
- KPI cards: Total customers **3,900**, Average purchase amount **$59.76**, Average review rating **3.75**
- Charts: category revenue, subscription rate (repeat vs other buyers), customer segments, revenue and average spend by gender, top 5 most discounted products, revenue by age group
- A recommendations box

## Key findings

All numbers are from the dashboard.

- **Revenue:** about $233K in total; Clothing is largest ($104K), then Accessories ($74K), Footwear ($36K) and Outerwear ($19K).
- **Gender:** men account for $158K and women for $75K because 68% of customers are men. Average spend is almost equal: $59.54 (men) vs $60.25 (women).
- **Age:** revenue is fairly even across age groups, from $55,763 (Senior) to $62,143 (Young Adult).
- **Discounts:** 43% of customers received a discount. Hat (50.00%), Sneakers (49.66%) and Coat (49.07%) are discounted most often.
- **Subscriptions:** repeat buyers subscribe at 27.56% vs 22.41% for other buyers.
- **Segments:** Returning 1,362, Loyal 1,289, New 1,249.

## Recommendations

1. Offer a membership to repeat buyers (for example after the 5th purchase) and test the effect.
2. Women's average spend matches men's but they are 32% of customers, so acquiring more female customers could add revenue. Acquisition cost is not in the data.
3. Test bundles or smaller discounts on Hat, Sneakers and Coat instead of blanket markdowns.

## Limitations

- Single flat table: no joins, no dates, so no time trends.
- No significance tests were run. With about 156 customers per product on average, the gaps in discount rates may partly be chance. The "other buyers" group in the subscription comparison is small (roughly 11% of customers).
- Segment and repeat-buyer thresholds are chosen cut-offs, not industry standards.
- Several numeric columns (Previous Purchases 1 to 50, Purchase Amount 20 to 100, Age 18 to 70) have evenly spread quartiles, which is common in synthetic data. Check the dataset source before drawing real-world conclusions.

## How to run

1. Install: `pip install pandas sqlalchemy pymysql jupyter`
2. Put `customer_shopping_behavior.csv` next to the notebook.
3. Create the database (`create database project1;`) and set your own MySQL credentials in the connection cell of `csb.ipynb`. Do not commit passwords.
4. Run the notebook from top to bottom to create the table `customer_shop_beh`.
5. Run `customer_shoppind_behaviour_queries.sql` in MySQL.
6. Open `project1.pbix` in Power BI Desktop and point it to your MySQL table if prompted.

## Repository structure

```
.
├── csb.ipynb
├── customer_shopping_behaviour_queries.sql
├── customer_shopping_behaviour.csv
├── project1.pbix
├── images/
│  └── Dashboard.png
└── README.md
├── Customer_Shopping_Behavior_Project_Report.pdf
```

## Author

**[Komal Khope]** | [https://www.linkedin.com/in/komal-khope-96749b316/] | [https://github.com/komalkhope20]
