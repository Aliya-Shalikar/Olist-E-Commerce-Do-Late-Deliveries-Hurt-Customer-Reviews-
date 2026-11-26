Olist E-Commerce: Do Late Deliveries Hurt Customer Reviews?

Tools: MySQL · Python (pandas, matplotlib, SQLAlchemy) · Power BI

Business question
Do late deliveries lower customer review scores, and which states, sellers and product categories are behind the problem?

Dataset
Brazilian E-Commerce Public Dataset by Olist on Kaggle: about 100,000 orders from 2016 to 2018 across several linked tables (orders, items, payments, reviews, customers, sellers, products and a category translation table). The geolocation table was not used. Please see the Kaggle page for the dataset license; the raw files are not included in this repository.

Key findings
Late orders score about 2 points lower. Orders that arrived late averaged a review score of 2.27, against 4.29 for orders that arrived on time or early. 6.8% of delivered orders arrived after the estimated date.
The score falls sharply once an order is late. Average score by arrival: 10+ days early 4.32, 1-9 days early 4.23, on the estimated day 4.04, 1-7 days late 2.72, 8+ days late 1.70.
Orders that never reached the customer score about as low as the worst late orders. Reviews of orders that were canceled, unavailable or stuck before delivery (about 2.9% of all reviews) averaged roughly 1.75.
Delays vary a lot by state. Among states with at least 200 orders, the late rate runs from 4.0% (PR) to 21.4% (AL). Orders shipped to a different state than the seller's were late 8.0% of the time against 4.5% for same-state orders, and took 15.0 days against 7.9.
Late orders come mostly from big sellers. The top 100 sellers by number of late orders (3.4% of sellers) caused 50.5% of late orders, but they also handle 42.0% of all orders, so this is mostly a question of size.
Low-scoring categories are mostly not about lateness. Office furniture has the lowest score (3.64) with a late rate close to average. Among its 1-2 star comments, mentions of defective or broken items are about twice as common as in all categories (9.4% against 4.7%, based on 224 comments).
What unhappy customers write about. Using keyword matching on about 41,000 Portuguese review comments, 21.5% of 1-2 star comments say the order did not arrive, against 0.3% of 5 star comments.
Bigger orders score lower. Average score is 4.21 for one-item orders, 3.69 for two items and 3.46 for three or more.
Estimated delivery dates are padded. About 64% of reviewed orders arrived 10 or more days before the estimate, so a "late" order here is very slow compared with most orders.

What I did
Loaded the data into MySQL. The Import Wizard was too slow for files with around 100,000 rows, so I used LOAD DATA LOCAL INFILE from the command line. I loaded every file into raw text tables first and checked all the row counts.
Cleaned the data into separate clean tables, keeping the raw tables untouched: dates converted from text to DATETIME, blanks turned into NULL, prices converted to DECIMAL, text trimmed, state codes standardised, products linked to English category names, and primary keys added. I then checked that no table had rows pointing to missing records.
Analysed in SQL. I built a one-row-per-order table (aggregating items and reviews first, so joins do not multiply rows) and answered the business question in seven steps using joins, CTEs, window functions, CASE and aggregation.
Checked and extended the findings in Python. Reproduced the SQL results in pandas, split orders into arrival bands, and analysed the review comments by topic.
Built a two-page Power BI dashboard. Page 1 covers delivery and review scores (KPIs, slicers, score by arrival band, late rate by state and by month). Page 2 covers why customers are unhappy (order status, lowest-scoring categories, comment topics, caveats).
Data issues and how I handled them
A review comment containing a line break merged two records into one broken row. I excluded that row (about 0.001% of reviews) and documented it.
The reviews file and the category translation file had a hidden carriage return at the end of some columns, which I removed before converting values.
8 delivered orders had no delivery date, so they are left out of the delivery analysis.
9 payments have a value of 0 (6 vouchers, 3 with no payment type). I kept them, because zeros do not change any total.
610 products have no category, so I labelled them "unknown".
Two categories had no English translation. I wrote English names for them myself, so these are not part of the original dataset.

Limitations
The data shows that late orders and low scores go together. It does not prove that lateness alone causes low scores.
"Late" means after the estimated delivery date, not slow in absolute terms.
The comment topics come from keyword matching, so they are estimates and miss some comments.
Some groups are small (for example the 224 unhappy office furniture comments, and sellers with 50 to 400 orders), so differences there are only suggestive.
The data covers 2016 to 2018 only.

Repository structure
olist-late-delivery-analysis/
├── README.md
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_load_data.sql
│   ├── 03_clean_data.sql
│   └── 04_analysis.sql
├── python/
│   └── olist_analysis.ipynb
└── powerbi/
    ├── olist_dashboard.pbix
    └── screenshots/
        ├── page1_delivery_and_reviews.png
        └── page2_why_customers_are_unhappy.png
Dashboard

Page 1: Delivery and reviews

Page 2: Why customers are unhappy

How to reproduce
Download the dataset from Kaggle and unzip it.
Run sql/01_create_tables.sql, then sql/02_load_data.sql (change the file paths to your own folder).
Run sql/03_clean_data.sql, then sql/04_analysis.sql.
Open python/olist_analysis.ipynb. It asks for your MySQL password when it connects, so no password is stored in the notebook.
Open powerbi/olist_dashboard.pbix in Power BI Desktop (it reads the CSV files exported by the notebook).
