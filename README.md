# Olist Delivery Analysis

**Question:** Why are customers unhappy, and is late delivery the reason?

**Answer in short:** Late delivery is strongly linked to bad reviews, but it is only part of the story. About two thirds of unhappy reviews come from orders that arrived on time.

![Dashboard](dashboard/dashboard.png)

## Data
- Olist Brazilian E-Commerce Public Dataset, from Kaggle (https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- About 100,000 orders from 2016 to 2018. Used tables: orders, customers, order items and reviews.
- The raw CSV files are not in this repository. Download them from Kaggle and put them in the `data` folder.

## Tools
PostgreSQL (cleaning and analysis), Python with pandas, matplotlib and scipy (charts and a significance test), Power BI (dashboard).

## How I cleaned the data
Full details are in `notes/cleaning_log.md`.
- Loaded the raw CSVs as text, then converted dates and numbers into proper types.
- No duplicate orders were found.
- Kept only delivered orders (96,478). Removed 8 delivered orders that had no delivery date, leaving 96,470.
- 547 orders had more than one review, so I kept only the latest review per order.
- The estimated delivery date has no time, so an order is late if the delivery date is after the estimated date.
- 646 delivered orders have no review. They are left out of review averages.

## Findings
1. **6.77% of delivered orders were late** (6,534 of 96,470).
2. **Late orders get much lower reviews.** On-time orders average 4.29 stars and late orders average 2.27.
3. **62.4% of late orders got a 1 or 2 star review, against 9.3% of on-time orders.**
4. **The longer the delay, the worse the review.** Unhappy reviews: 9.3% on time, 32.1% for 1-3 days late, 67.6% for 4-7 days late and 79.3% for 8+ days late.
5. **Late delivery differs a lot by state** (states with 500+ orders). Maranhão (MA) is worst at 17.4% late, and Paraná (PR) is best at 4.0%. Rio de Janeiro (RJ) has a 12.1% late rate and 1,495 late orders, about 23% of all late orders.
6. **Late delivery is not the main reason for unhappy reviews.** Late orders are about 7% of reviewed orders but about 32% of unhappy reviews (3,982 of 12,268). The other two thirds (8,286) come from on-time orders.
7. **Why on-time customers are unhappy.** I read a random sample of 30 one-star comments from on-time orders. Almost none complained about speed. The reasons were wrong or not-as-described items (7), incomplete orders (7), orders marked delivered but never received (6), poor quality or broken items (6) and ignored cancellation or return requests (3).
8. **The review gap is real.** A Mann-Whitney test gives p < 0.001 for on-time vs late reviews. The gap is about 2 stars.

## Recommendation
- **Fix delivery first where it hurts most:** the states with the highest late rates (MA, CE, BA) and Rio de Janeiro, which has the most late orders.
- **Check order accuracy at the seller level.** Wrong and missing items drive most of the unhappiness among on-time orders. Look at which sellers have the most complaints.
- **Investigate orders marked delivered but never received.** They may point to lost parcels or wrong delivery status.

## Limits
- The data shows a link between late delivery and bad reviews. It does not prove that lateness alone causes them.
- The comment check uses a small sample of 30, so treat it as a rough guide.
- The data covers 2016 to 2018 only, and customers who did not leave a review are not counted.
- State results include only states with 500 or more delivered orders.

## Repository contents
- `sql/`: all SQL queries, numbered in the order I ran them
- `notebooks/`: the Python analysis
- `dashboard/`: the Power BI file and a picture of the dashboard
- `notes/`: cleaning log, findings and charts

Author: Bhabani Shankar Biswal
