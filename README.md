# Toy Store E-Commerce Database — Landing Page A/B Test

## Project Overview

This project analyzes a landing page A/B test for an online toy store. It compares the original landing page (`/home`) with a new one (`/lander-1`) using **bounce rate**, the share of sessions that view only one page.

**Tools:** SQL Server, Python (Pandas, Matplotlib), Power BI

## Business Question

Does the new landing page `/lander-1` reduce bounce rate compared with the original `/home` page, and should the store adopt it?

## Result in One Line

On like-for-like traffic, `/lander-1` reduced bounce rate from **58.63% to 53.00%** (a drop of 5.63 percentage points, about 9.6% lower), and the difference is statistically significant. **Recommendation: adopt `/lander-1`.**

## Analysis Process

```text
Raw CSV data
     |
     v
SQL Server: identify each session's landing page
     |
     v
SQL Server: calculate bounce rate (like-for-like traffic and period)
     |
     v
Python: two-proportion z-test
     |
     v
Power BI dashboard and business recommendation
```

## A/B Test Setup

| Group | Landing page |
|---|---|
| Control | `/home` |
| Test | `/lander-1` |

**Comparison scope:** Google non-brand paid search traffic (`utm_source = gsearch`, `utm_campaign = nonbrand`), from **June 19, 2012 to July 29, 2012**, the period when both pages were receiving this traffic. Sessions are de-duplicated before joining.

## Key Results

| Metric | `/home` (control) | `/lander-1` (test) |
|---|---:|---:|
| Sessions | 2,328 | 2,381 |
| Bounced sessions | 1,365 | 1,262 |
| Bounce rate | 58.63% | 53.00% |

- **Difference:** `/lander-1` has a bounce rate **5.63 percentage points lower** (about 9.6% lower in relative terms).
- **95% confidence interval for the difference:** about 2.8 to 8.5 percentage points.

## Statistical Significance

A two-proportion z-test was used.

- **Null hypothesis:** the bounce rates are equal.
- **Alternative hypothesis:** the bounce rates differ.
- **Z-score:** about 3.89
- **P-value:** about 0.0001
- **Significance level (α):** 0.05

Since the p-value is below 0.05, the lower bounce rate of `/lander-1` is statistically significant.

## Methodology Note: Comparing Like With Like

A first pass compared every session from June 19, 2012 to March 10, 2013. It showed `/home` with a lower bounce rate (42.66%) than `/lander-1` (53.24%). That comparison was misleading for two reasons:

1. **Different visitors.** Over that whole window, only about 17% of `/home` sessions were Google non-brand search (2,328 of about 13,700). The rest were direct visits (7,618, about 56%) and brand-search visits (about 3,770, about 27%). `/lander-1` received only non-brand paid search. Direct and brand visitors already know the store and bounce less (the non-Google-non-brand `/home` sessions bounced at about 39%, against 58.6% for Google non-brand).
2. **Different time periods.** After the test ended in late July 2012, `/lander-1` kept receiving traffic for months while `/home` received almost none of this traffic.

The final analysis therefore compares only Google non-brand traffic during the period when both pages were live. The two groups are also similar in size (2,328 and 2,381 sessions, a split of about 49% and 51%) and in device mix (about 76% desktop and 24% mobile in each group), which supports the comparison.

## Business Recommendation

Adopt `/lander-1` as the main landing page for paid non-brand search traffic. It reduced the bounce rate by about 5.6 percentage points, and the result is statistically significant.

## Limitations

- Bounce rate is only one metric. This analysis doesn't test whether `/lander-1` also improves orders or revenue, which should be checked before a full rollout.
- Traffic was assigned by the store's own split, and the data doesn't show how randomization was done.
- The result applies to Google non-brand paid search traffic, not to direct or brand traffic.

## Dashboard

The Power BI dashboard summarizes bounce rates for both pages, the difference, statistical significance and the recommendation.

![Landing Page A/B Test Dashboard](images/dashboard.png)

## Project Structure

```text
Toy Store E-Commerce Database/
|
|-- data/
|   |-- website_sessions.csv
|   |-- website_pageviews.csv
|   |-- orders.csv
|   |-- order_items.csv
|   |-- order_item_refunds.csv
|   `-- products.csv
|
|-- sql/
|   `-- 01_Landing_Page_AB_Test.sql
|
|-- notebooks/
|   `-- 01_Landing_Page_AB_Test.ipynb
|
|-- dashboard/
|   `-- Landing_Page_AB_Test.pbix
|
|-- images/
|   `-- dashboard.png
|
|-- README.md
|-- requirements.txt
`-- .gitignore
```

## How to Run

1. Load the CSV files into SQL Server as tables named website_sessions and website_pageviews (one table per CSV, imported once), then run sql/01_Landing_Page_AB_Test.sql.
2. Open `notebooks/01_Landing_Page_AB_Test.ipynb`. The session and bounce counts from SQL are entered in the third code cell.
3. Open `dashboard/Landing_Page_AB_Test.pbix` in Power BI Desktop.
