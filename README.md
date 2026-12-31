# Licious Fresh Meat Delivery Slot and Quality Analysis

## Overview

This is a learning portfolio project by Arijit Majumder, MBA Data Analytics graduate and fresher Data Analyst.
Industry: Food and fresh grocery. Primary tool: Advanced Excel. Dashboard font: Bookman style warm serif.

Business question: Which product groups and delivery slots protect quality ratings on fresh orders?

## Data honesty note

The dataset is clearly labelled realistic synthetic data generated for learning.
It is not internal company data and it does not claim any real company performance.
Every insight below was computed from the included cleaned CSV with 2,580 records.

## Dashboard

![Dashboard](dashboard.png)

The dashboard uses a company inspired colour theme, KPI cards, a category bar chart,
a monthly trend, an outcome rate chart and a scatter view. It is not a plain white template.

## Key insights

| Metric | Value | Business meaning |
|---|---|---|
| Records analysed | 2,580 | Enough rows to compare categories and months with stable averages |
| Total order value inr | 61.31 lakh INR | Overall scale of the analysed activity |
| Average order value inr | 2,376 INR | Typical value before skew is considered |
| Median order value inr | 2,268 INR | Midpoint record, useful beside the mean |
| Average delivery delay minutes | 44.8 | Operating level of the secondary driver |
| Quality Rating Good rate | 75.1% | Share of records reaching the tracked outcome |
| Top category | Ready to Cook | Largest contributor at 19.6% of total value |
| Top segment | Evening | Largest segment at 25.3% of total value |
| Peak month | December 2025 | Highest monthly total at 5.86 lakh INR |
| Correlation, value with secondary metric | 0.38 | Direction and strength of association, not causation |
| Average rating | 4.06 out of 5 | Experience quality signal in the synthetic records |

## Category summary

| Product Group | Records | Total value | Outcome rate |
|---|---|---|---|
| Ready to Cook | 411 | 12.04 lakh INR | 74.9% |
| Cold Cuts | 364 | 11.93 lakh INR | 81.6% |
| Eggs | 387 | 10.40 lakh INR | 73.9% |
| Seafood | 427 | 9.64 lakh INR | 72.4% |
| Chicken | 586 | 9.42 lakh INR | 75.3% |
| Mutton | 405 | 7.89 lakh INR | 73.3% |

## Segment summary

| Delivery Slot | Records | Total value | Outcome rate |
|---|---|---|---|
| Evening | 650 | 15.51 lakh INR | 75.4% |
| Weekend Morning | 658 | 15.49 lakh INR | 74.9% |
| Midday | 638 | 15.38 lakh INR | 74.0% |
| Morning 7 to 10 | 634 | 14.93 lakh INR | 76.2% |

## Process, step by step

1. Framed the business question before touching the data, so every chart answers a decision.
2. Generated clearly labelled synthetic records with a fixed random seed for reproducibility.
3. Checked missing values, duplicates, date range and numeric ranges after generation.
4. Standardised category and segment labels so grouping does not split the same label twice.
5. Created the cleaned CSV with one row per record and typed columns for order_value_inr, delivery_delay_minutes and quality_rating_good.
6. Aggregated by product_group to compare volume, total value, average value and outcome rate together.
7. Aggregated by delivery_slot to see whether segment mix explains category differences.
8. Built a monthly trend to separate steady movement from one month spikes.
9. Compared mean with median to spot skew from large records.
10. Measured correlation between order_value_inr and delivery_delay_minutes and treated it as association, not proof of cause.
11. Ranked categories and segments so recommendations start where impact is largest.
12. Designed the dashboard with KPI cards first, then category, trend, outcome and scatter views.
13. Used Bookman style warm serif on the dashboard so this project has its own visual identity.
14. Wrote findings only from numbers computed in the included data file.
15. Added limitations and a short interview explanation so the work can be defended honestly.

## Findings and recommendations

### Finding 1: Ready to Cook leads on total value

It contributes 12.04 lakh INR, which is 19.6% of the total across 2,580 records.

Recommendation: Protect the drivers behind this category first, because small percentage gains here move the overall number most.

### Finding 2: Cold Cuts has the strongest outcome rate

Its quality rating good rate is 81.6%, against 72.4% for Seafood.

Recommendation: Study what differs in process, mix and timing before copying the playbook to weaker categories.

### Finding 3: Evening is the largest segment

It accounts for 25.3% of total value.

Recommendation: Segment level targets should reflect this weight instead of treating every segment as equal.

### Finding 4: Peak month was December 2025

Monthly value reached 5.86 lakh INR in that month.

Recommendation: Check whether seasonality, campaigns or supply explain the peak before forecasting it forward.

### Finding 5: Average value sits above the median

Mean is 2,376 INR and median is 2,268 INR, so larger records pull the average up.

Recommendation: Report median beside mean in reviews so a few large records do not hide the typical experience.

### Finding 6: Secondary metric moves with value, correlation 0.38

Average delivery delay minutes is 44.8 across the dataset.

Recommendation: Treat this as association only. Test changes on a small cohort before claiming cause and effect.

### Finding 7: Overall outcome rate is 75.1%

Average rating is 4.06 out of 5 in the synthetic records.

Recommendation: Set the next improvement target from the best category rate, then track weekly with the same definition.

## Files

| File | Purpose |
|---|---|
| README.md | Project file described in the run section |
| dashboard.png | Project file described in the run section |
| data/licious_fresh_delivery_excel_cleaned.csv | Project file described in the run section |
| linkedin_draft.md | Project file described in the run section |
| licious_fresh_delivery_excel_tracker.xlsx | Project file described in the run section |

## How to run or recreate

1. Open the cleaned CSV in the data folder and confirm the column names.
2. Recreate the KPI cards from the key insights table definitions.
3. Build the category bar chart, monthly trend, outcome rate chart and scatter view in that order.
4. Apply the colour theme and the Bookman style warm serif font family used on dashboard.png.
5. For SQL files, load the CSV into a table named records and run queries in order.
6. For Excel files, start on the Summary sheet, then inspect Data and Formulas Used.
7. For the Docker project, run docker compose up from the project folder, then open localhost port 8501.
8. Containers were not claimed as run during creation. The compose file is provided for local verification.

## Skills demonstrated

1. Business question framing for food and fresh grocery analytics.
2. Data cleaning and typed CSV preparation.
3. Aggregation by category, segment and month.
4. KPI definition with mean, median, share and outcome rate.
5. Correlation reading with honest causation limits.
6. Dashboard storytelling with colour, hierarchy and a distinct font.
7. Tool specific work in Advanced Excel.
8. Recommendation writing tied to computed evidence.

## What I learned

1. Averages need medians beside them when large records skew the mean.
2. Category rank changes when volume, value and outcome rate are read together.
3. Monthly peaks need a seasonality check before they become forecasts.
4. A dashboard reads faster when KPI cards answer scale before charts explain mix.
5. Honest synthetic data labelling keeps a learning portfolio credible in interviews.

## Limitations

1. Synthetic data cannot prove real customer or company behaviour.
2. No cost, margin or competitor data is included, so profit conclusions are out of scope.
3. Correlation in this file does not establish cause and effect.
4. Category effects were built into generation, so real data may rank categories differently.
5. The next version should use a public dataset with a cited source and refresh the findings.

## Sixty second interview explanation

I built this food and fresh grocery project to answer one question: Which product groups and delivery slots protect quality ratings on fresh orders?
I prepared 2,580 clearly labelled synthetic records, cleaned them into one typed table,
then compared category, segment and monthly views. The headline result is that
Ready to Cook contributes 19.6% of total value, while
Cold Cuts reaches a 81.6% outcome rate.
I used Advanced Excel for the analysis layer and designed the dashboard in Bookman style warm serif
so the story is readable in under a minute. My recommendation is to protect the
leading category, learn from the best outcome rate, and test changes on a small
cohort before scaling, because correlation here is not proof of causation.

## Author

Arijit Majumder, fresher Data Analyst. Strongest tools: Power BI, Advanced Excel and SQL.
