# online-retail-customer-retention
Cohort retention analysis of online retailer transactions using SQL and Python

Tools used: Python (pandas, matplotlib), SQL (DuckDB), Jupyter Notebook

Full analysis: Analysis_customer_retention.ipynb

Data sources: https://archive.ics.uci.edu/dataset/502/online+retail+ii


# Questions: 

How well does the retailer keep its customers? 
Are sales driven by new customers or returning ones?


# Key findings

- Seasonal sales: Increase in total revenues and number of active customers from September to November in both years (See charts 1_rev_active_customers.png and 1_rev_active_customers_year_comp.png).

- Revenue increase is driven by en increase in customers not an increase in spending.
The average revenue per active customers is about £670 on average with a median of £662. The revenue per customer ranged from £548 to £774 across months. Over the same period the number of active customers ranges from 720 in the quietest month to 1,664 in the busiest (about 2.3x), so seasonal revenue is driven mainly by customer volume (see chart 2_rev_per_customer.png)

- Returning customers were driving the business: In 2011, returning customers made up about 80-90% of active customers in a given month. New customers were around 100-200 per month (See charts 3_retention.png" and 3_pct_returning.png).

- Returning customers were also driving the seasonal sales: Active customers rise from September to November in both years, and most of that rise is returning buyers (See chart 3_retention.png").

- About 1 in 5 new customers is active in each of their first three months. Averaged across monthly cohorts, 20.8% are active in month 1, 21.7% in month 2 and 20.9% in month 3 (See chart 4_cohort_heatmap.png)

- Retention decreased gradually to about 13-14% by months 8-11.

- There is a possible annual rebound. Holding the set of cohorts constant between January and November 2010, retention increased from 13.6% in month 11 to 17.9% in month 12. A rise at the month 12 mark could just be seasonality or the holiday rush.
In the January-June 2010 cohorts (six cohorts), which reached month 12 in January-June 2011 (before the autumn peak), five of the six cohorts rose between months 11 and 12, by an average of 2.8 percentage points (only the April cohort stayed flat). This suggests some customers buy on an annual cycle, but with only six cohorts it is suggestive, not conclusive.


# Charts

## Monthly total revenue and active customers

- 1_rev_active_customers.png: monthly revenue and active customers December 2009 - December 2011
- 1_rev_active_customers_year_comp.png: monthly comparison of monthly revenue and active customers 2010 vs. 2011
Both charts show that revenue and customer counts move together, so revenue swings are tied largely to how many customers buy. Also, the pattern is the same for 2010 and 2011 with September, October, and November being the months with the highest revenue and number of active customers.

- 2_rev_per_customer.png: average revenue per active customer. On average, active customers bring in £670 in revenue with a minimum of  £548 and a maximum of £774.

## Monthly customer retention rate
- 3_retention.png: new vs. returning customers by month. 
- 3_pct_returning.png: percentage of returning customers by month.
Both charts show that returning customers make up the majority of sales.

## Monthly cohort
- 4_cohort_heatmap.png: Cohort retention heatmap. Each row is a cohort of customers grouped by first-purchase month. Each cell shows the percentage of that cohort that made a purchase exactly that many months after their first purchase month (the x-axis).


# Data

Online Retail II, from the UCI Machine Learning Repository. It contains transactions from a UK-based online retailer from December 2009 to December 2011. Please see the dataset page for its license and citation terms.

The data file is not included in this repo. To run the notebook, download the dataset, unzip it and place online_retail_II.xlsx in the same folder as the notebook.


# Data preparation

- Overlapping sheets. The workbook's two sheets both include December 1-9, 2010. I checked that the 22,523 rows in that period were identical across the sheets, then kept one copy.
- Rows used for customer and revenue figures. I excluded rows with no customer ID, returns or cancellations (quantity of zero or below) and rows with a price of zero or below. Revenue is therefore gross sales from identified customers, before returns.
- Partial months. December 2011 contains only data through December 9, so it is excluded from charts and cohorts. The year-over-year comparison covers January-November.
- First month. December 2009 is excluded from the new vs. returning chart and the cohort analysis, because the data starts there and we can't tell new customers from existing ones.


# Notes

- "New" and "returning" mean a customer's first purchase month in this dataset vs. any later month. A returning customer bought in an earlier month, not necessarily the previous one.
- Retention in a given month means the customer made a purchase in that month. A customer who skips a month and comes back counts as active only in the months they bought.
- Averages across cohorts give each monthly cohort equal weight, regardless of its size.


# Limitations
- The data starts in December 2009, so customers in early 2010 cohorts may have bought before that. These cohorts may look more loyal than truly new customers would.
- Later months have few cohorts behind them (month 22 rests on a single cohort), so I report retention only through month 12.
- Seasonality is mixed into the cohort view. Some darker cells reflect busy calendar months, not cohort quality.
- Revenue figures exclude returns and transactions with no customer ID, so they understate total sales.
- Revenue per customer is a monthly average, so a few large wholesale buyers could pull it up. I did not check the median spend of individual customers.
- This is a descriptive analysis. It identifies patterns but doesn't establish what causes them.


# How to run
/* bash
pip install -r requirements.txt
jupyter notebook Analysis_customer_retention.ipynb */ 
