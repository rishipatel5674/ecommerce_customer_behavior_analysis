# ecommerce_customer_behavior_analysis

End-to-end data analysis of 17,049 online orders from 5,000 customers using Python, SQL (MySQL) and Power BI. The project answers 26 business questions about sales, products, cities, customers, devices, delivery and satisfaction, and ends with 6 recommendations for the business.

Dashboard - Sales Overview

Business problem

An online store wants to understand where its revenue comes from, who its best customers are, and whether delivery speed and discounts affect customer satisfaction. As the data analyst, I cleaned the data, analysed it with SQL and Python, built a 3-page Power BI dashboard, and wrote recommendations.

Dataset
Item	Detail
File	ecommerce_customer_behavior_dataset_v2.csv
Rows	17,049 orders (one row = one order)
Customers	5,000
Period	1 Jan 2023 to 25 Mar 2024
Columns	18 (order, customer, product, price, discount, payment, device, session, delivery, rating)
Cities	10 Turkish cities
Categories	8
Currency	Not stated in the data. Assumed to be Turkish Lira (TRY).

Source: add your link here (Kaggle or the place you downloaded it from).

Tools used
Python: Pandas, NumPy, Matplotlib, Seaborn (cleaning, EDA, RFM, cohort retention)
SQL: MySQL 8 (15 business queries with CTEs and window functions)
Power BI Desktop: data model, 14 DAX measures, 3-page dashboard
Git / GitHub: version control and project documentation
Project structure
ecommerce-customer-analysis/
├── data/                 raw CSV (or Kaggle link)
├── notebooks/
│   └── analysis.ipynb    cleaning, EDA, RFM, cohort analysis
├── sql/
│   └── queries.sql       15 business queries
├── dashboard/
│   ├── ecommerce_dashboard.pbix
│   └── screenshots (page 1, 2, 3)
├── outputs/
│   └── rfm_segments.csv
└── README.md
Data cleaning and quality checks
No missing values and no duplicate rows.
Total_Amount = Unit_Price x Quantity - Discount_Amount matched on all rows, so the money columns are consistent.
Order_ID is unique, so each row is treated as one order.
High Unit_Price values (up to 7,900 in Electronics) are real high-value products, so they were kept. I used the median along with the mean to avoid misleading averages.
Data quality issue found: the Is_Returning_Customer flag is inconsistent. About 33% of customers have both True and False across their orders. I did not use it. Repeat customers were calculated from order history instead.
March 2024 is a partial month (data ends 25 March), so it is marked on the dashboard.
New columns created: order_month, weekday, gross_amount, discount_pct, has_discount, is_late (delivery over 10 days), delivery_bucket, age_group.
Business questions answered
Sales: total revenue, orders, AOV, monthly growth, running total, best and worst month, discount share
Products: revenue and share by category, orders vs revenue, discount and rating by category
Geography: revenue by city, top category per city, delivery time and rating by city
Customers: repeat rate, top customers, RFM segments, cohort retention, spend by age and gender
Behavior: device and payment method mix, session length and pages viewed vs spending, discounted vs full-price orders
Delivery and satisfaction: average delivery time, late delivery share, delivery vs rating, rating distribution
Key metrics
Metric	Value
Total revenue	about 21.78 million
Total orders	17,049
Customers	5,000
Average order value	about 1,277
Average rating	3.90 out of 5
Average delivery time	6.5 days
Orders delivered in more than 10 days	13.2%
Repeat customer rate	82.2%
Key findings and recommendations
Electronics drives almost half of revenue. Evidence: 48% of revenue from about 12% of orders. Electronics, Home & Garden and Sports together make about 81%. Recommendation: protect Electronics stock and delivery quality, and cross-sell Home & Garden and Sports.
Books and Food have many orders but very low revenue. Evidence: about 2,100 to 2,200 orders each, but only about 2% and 1.7% of revenue. Recommendation: bundle them with high-value items to increase basket value.
Istanbul is the largest market. Evidence: about 26% of revenue, ahead of Ankara and Izmir. Recommendation: focus marketing and warehouse capacity in Istanbul first.
Customers are loyal and a small group creates a big share of revenue. Evidence: 82% of customers bought more than once. About 1,200 "Champions" generate about 42% of revenue. Recommendation: start a loyalty program for Champions and win-back offers for At Risk customers.
Mobile is the main channel, but desktop has the higher order value. Evidence: Mobile gives about 55% of revenue. AOV is about 1,311 on Desktop vs about 1,260 on Mobile. Recommendation: keep mobile checkout fast and show higher-priced items to desktop users.
Slow delivery has only a small effect on rating, and discounts do not raise satisfaction. Evidence: orders over 10 days average a 3.86 rating vs about 3.90 to 3.91 for faster ones. Discounted orders have a lower AOV (about 1,178 vs 1,338) but the same rating (3.90). Recommendation: keep reducing late deliveries, but do not rely on discounts to improve satisfaction.

Other facts: December 2023 was the best month (about 1.59 million). About 71% of orders were rated 4 or 5 stars. Discounts were about 5% of gross sales on 38% of orders.

Dashboard

Page 1: Sales Overview. KPI cards, monthly revenue trend, revenue by category, city and device, slicers for year, city, category and gender.

Page 2: Customer Analysis. Repeat rate, RFM segments, age and gender spending, payment methods, category by device matrix.

Page 3: Delivery and Satisfaction. Average delivery days, late delivery %, rating distribution, rating by delivery time, delivery time by city.

Customer Analysis Delivery and Satisfaction

SQL highlights

Skills shown in sql/queries.sql:

CTEs, LAG() for month-over-month growth, running totals with SUM() OVER
RANK() and DENSE_RANK() with PARTITION BY
NTILE() for RFM scoring
CASE WHEN for delivery buckets and age groups
Date functions in MySQL: DATE_FORMAT, DATEDIFF, DAYNAME

Example, monthly revenue with growth:

sql
WITH m AS (
    SELECT DATE_FORMAT(order_date, '%Y-%m-01') AS month, SUM(total_amount) AS revenue
    FROM orders GROUP BY 1
)
SELECT month,
       ROUND(revenue, 0) AS revenue,
       ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0
             / LAG(revenue) OVER (ORDER BY month), 2) AS mom_growth_pct
FROM m ORDER BY month;
How to run this project
Clone the repository:
git clone https://github.com/YOUR-USERNAME/ecommerce-customer-analysis.git
Install the Python libraries:
pip install pandas numpy matplotlib seaborn jupyter
Open notebooks/analysis.ipynb and run all cells. It creates clean_orders.csv and outputs/rfm_segments.csv.
Create the MySQL database ecommerce_db, create the orders table, import the CSV, then run sql/queries.sql.
Open dashboard/ecommerce_dashboard.pbix in Power BI Desktop (Windows). If the data source path is wrong, use Transform data > Data source settings to point it to your local CSV files.
Limitations
Currency is not provided and is assumed to be TRY.
The dataset has no product cost, returns or marketing spend, so profit and ROI cannot be calculated.
The relationships between rating, delivery time and discount are weak in this data, so conclusions about them are cautious.
March 2024 is a partial month.
What I learned

Cleaning and validating data before analysis, finding and handling an unreliable column, writing MySQL window-function queries, building RFM and cohort analysis in Python, designing DAX measures and a multi-page Power BI dashboard, and turning numbers into business recommendations.

Contact

NAME:Rishi Patel 
LinkedIn:www.linkedin.com/in/patel-rishi-2504r
Email: Rishipatel5674@gmail.com
 
