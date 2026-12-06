# Banking Transaction Analysis

## The Decision

Where should a bank focus customer engagement, and how can transaction patterns guide its channel strategy?

This analysis examines successful transactions across customer segments, age groups, banking channels, and states. VIP and Large Business customers account for the largest shares of transaction value, while channel usage varies across customer groups. Recorded activity drops sharply after June, so the later months need a data coverage check before they can guide business decisions.

## What the Business Needs to Know

| Successful Transactions | Transaction Value | Active Customers | Digital Channel Share |
|---:|---:|---:|---:|
| 901 | USD 4.20M | 198 | 42.1% of transactions with a known channel |

- **VIP customers contribute USD 1.20M (28.6%)** of transaction value, followed by **Large Business customers at USD 1.13M (27.0%)**.
- **Online Banking (20.2%) and Mobile App (20.1%)** are the most used recorded channels. These percentages include transactions with an `Unknown` channel in the denominator.
- **California leads with USD 2.02M** in recorded transaction value.
- Transaction value peaks at **USD 847,772 in June**, then falls sharply. The later months contain very few records.

![Transaction value by customer segment](images/transaction_value_by_segment.png)

## Recommended Actions

### 1. Test engagement strategies for high-value customers

VIP and Large Business customers together contribute approximately 55.6% of recorded transaction value. Test personalized service or retention offers, then compare engagement and transaction value with a suitable comparison group before expanding the approach.

![Top 10 customers by transaction value](images/top10_customers.png)

### 2. Tailor outreach to observed channel use

Mobile App accounts for 23.7% of transactions among customers aged 18–25, while ATM accounts for 25.5% among customers aged 66+. Use these patterns to test relevant communication and offer optional support for digital banking. Keep other channels accessible: usage is spread across Online Banking, Mobile App, POS, ATM, and Bank Teller.

![Share of transactions by channel and age group](images/channel_share_by_age_group.png)

### 3. Verify the monthly data before changing plans

Recorded transaction value and volume are relatively steady from January through June but drop sharply afterward. Check whether July–December records are complete before using that decline to adjust budgets, staffing, or growth plans.

![2024 monthly transaction trends](images/monthly_transaction_trends_2024.png)

## How I Built It

- **ETL:** Used Pandas to read customer and transaction files, remove negative amounts and exact duplicate rows, handle missing values, standardize city names, create age and time categories, merge the datasets, and export summary reports.
- **Analysis:** Filtered to successful transactions and calculated KPIs, customer segment contributions, channel usage, monthly trends, and geographic patterns.
- **Visualization:** Used Matplotlib, Seaborn, and Plotly for bar charts, heatmaps, trend charts, and a state map.
- **Tools:** Python, Pandas, Matplotlib, Seaborn, Plotly, Google Colab.

[View the notebook](banking_analysis.ipynb) · [Open in Google Colab](https://colab.research.google.com/drive/1y387xkD3mUi5N0AR-CJX35FJHsDtlqYb)

The input files are in [`datasets/`](datasets/). To rerun the notebook, place them at the Google Drive path specified by `data_path` in the ETL cell, or change `data_path` to their location.

## Data Limitations

The July–December decline may reflect incomplete coverage rather than a real change in activity. Some location and channel values are missing or marked `Unknown`; channel-share charts include `Unknown`, while the digital share KPI excludes it. These are descriptive findings, not evidence that a campaign will cause spending to increase. Transaction value is not bank revenue.
