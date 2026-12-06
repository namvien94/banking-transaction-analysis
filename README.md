# Banking Transaction Analysis

## The Decision

Which customer groups contribute the most transaction value, how do customers use banking channels, and where should the bank investigate opportunities for better service and engagement?

I built an ETL pipeline and analyzed successful transactions by month, customer segment, demographics, channel, time of day, and state. The findings point to opportunities to test engagement with high-value customers and tailor services to observed channel usage. They also reveal a sharp drop in recorded activity after June that needs a data coverage check before it can be treated as a business trend.

## At a Glance

- **Customer value is concentrated:** VIP and Large Business customers generate 55.6% of total transaction value, making them strong candidates for a measured retention pilot.
- **Channel behavior differs by age:** Mobile App leads among customers aged 18–25 (23.7% of their transactions), while ATM leads among customers aged 66+ (25.5%). Outreach and service options should reflect those patterns.
- **Digital banking could extend service beyond business hours:** Most transactions took place between 8 AM and 5 PM, but some occurred outside those hours, suggesting an opportunity to help more customers bank when it suits them. Test evening bill-pay reminders or targeted digital promotions to see whether customers engage more outside business hours.

## KPI Overview

| Successful Transactions | Transaction Value | Average Transaction Value | Active Customers | Digital Channel Share |
|---:|---:|---:|---:|---:|
| 901 | $4.20M | $4,662 | 198 | 42.1% of known-channel transactions |

### Monthly Transaction Trend

Transaction value and volume were relatively stable from January through June 2024. Value peaked at **$847,772 in June**, then recorded activity fell sharply: only a handful of transactions appear in each later month. I would verify whether July–December data is complete before interpreting the decline or making staffing and budget decisions from it.

![2024 monthly transaction trends](images/monthly_transaction_trends_2024.png)

## Customer Value and Segment Contribution

### Which segments contribute the most?

**VIP customers generate $1.20M, or 28.6% of transaction value**, followed by **Large Business customers at $1.13M, or 27.0%**.  
Together, these two segments account for about 55.6% of the recorded total.

This concentration makes them sensible groups for testing personalized service and retention efforts. Their transaction value alone does not show which customers are at risk of leaving or which offers would be effective.

![Transaction value by customer segment](images/transaction_value_by_segment.png)

### How does transaction value vary by gender?

Male customers account for **59.9% of transaction value**. Average transaction value is **$5,156 for male customers versus $4,077 for female customers**; transaction value per customer is **$24,914 versus $17,358**. Customer counts are similar at 101 and 97, respectively.

These are descriptive differences. Further analysis of customer mix and transaction types would be needed before using them to guide any targeted offer.

![Transaction value by gender](images/transaction_value_by_gender.png)

### Who are the highest-value individual customers?

Five of the top 10 customers by transaction value are in the VIP segment.  

**Michael Anderson**, a Large Business customer, has the highest recorded individual total at approximately **$109,983**, or **2.62% of overall transaction value**.

The top-customer view helps identify accounts for relationship review, while the segment view shows whether value is concentrated more broadly.

![Top 10 customers by transaction value](images/top10_customers.png)

## Transaction Channels and Customer Behavior

### Which channels are used most often?

Online Banking has **182 transactions (20.2%)**, followed closely by Mobile App with **181 (20.1%)**.  

POS, ATM, and Bank Teller also account for substantial activity, so customers use a mix of digital and in-person channels.  

![Transaction volume by channel](images/transaction_volume_by_channel.png)

### Does channel usage differ by customer segment?

Small Business customers use **Mobile App and Bank Teller most often (23.1% each)**. Online Banking is the most used channel among **Large Business (22.1%)** and **Standard (22.2%)** customers, while Mobile App leads among VIP customers (22.3%).

These patterns could help choose where to test customer communications, but the differences are modest and should not be treated as exclusive preferences.

![Share of transactions by channel and customer segment](images/channel_share_by_segment.png)

### When does channel activity occur?

Most recorded transactions occur between **8 AM and 5 PM**. POS reaches its highest hourly count at **1 PM (27 transactions)**, while Mobile App peaks at **3 PM (25 transactions)**. The hourly view can help frame a service-coverage review, subject to checking that the underlying time data is representative.

![Transaction volume by channel and hour](images/transaction_volume_by_channel_and_hour.png)

## Customer Age Groups

### How does transaction value vary by age?

Customers aged **51–65 contribute the highest total transaction value at $1.22M**, while customers aged **26–35 have the highest transaction value per customer at $22,821**. Customers aged **66+ average $4,910 per transaction**, about 22% above the $4,027 average for customers aged 18–25.

Total value, value per customer, and value per transaction answer different questions; viewing them together avoids mistaking a larger customer group for higher individual activity.

![Transaction value by age group](images/transaction_value_by_age_group.png)

### How does channel usage vary by age?

Mobile App represents **23.7% of transactions among customers aged 18–25**. ATM represents **25.5% among customers aged 66+**. These observed patterns suggest testing age-relevant communication and offering digital support where customers want it, while keeping other channels available.

![Share of transactions by channel and age group](images/channel_share_by_age_group.png)

## Geographic Transaction Analysis

**California leads with $2.02M in recorded transaction value**, followed by **Texas at $727K**. The notebook includes an interactive Plotly state map for comparing transaction value, transaction counts, and customer counts.

A higher state total may reflect a larger customer base, so I would compare value per customer and confirm geographic coverage before treating the difference as a growth opportunity.

![Transaction value by state](images/transaction_value_by_state.png)

## Recommended Actions

1. **Test engagement with VIP and Large Business customers.** Together they contribute about 55.6% of transaction value. Compare the results of a personalized service or retention pilot with a suitable comparison group.
2. **Use channel patterns to inform outreach tests.** Tailor the channel used for communications to observed behavior, measure response, and preserve access to digital and in-person service.
3. **Investigate the second-half data gap.** Confirm whether July–December transactions are complete before using the apparent decline to adjust operations or marketing.
4. **Review geographic opportunities in context.** Maintain engagement in California and examine customer counts and value per customer before expanding campaigns in other states.

## How I Built It

- **Extract and clean:** Read the customer and transaction CSV files with Pandas; removed negative transaction amounts and 20 exact duplicate transaction rows; handled missing fields and standardized city names.
- **Transform and merge:** Created age groups, transaction-size categories, month, hour, and time-of-day fields; joined customer and transaction data.
- **Aggregate and export:** Produced reports by city, customer segment, and transaction channel, along with a processed transaction file.
- **Analyze:** Filtered to successful transactions and calculated KPIs and comparisons across time, customers, channels, demographics, and geography.
- **Visualize:** Used Matplotlib for bar and trend charts, Seaborn for heatmaps, and Plotly for the interactive state map.

**Tools:** Python, Pandas, Matplotlib, Seaborn, Plotly, Google Colab

[View the analysis notebook](banking_analysis.ipynb) · [Open in Google Colab](https://colab.research.google.com/drive/1y387xkD3mUi5N0AR-CJX35FJHsDtlqYb)

The input files are in [`datasets/`](datasets/). To rerun the notebook in Colab, put the CSVs at the Google Drive location specified by `data_path` in the ETL cell, or change `data_path` to where you stored them.

## Data Limitations

- **Time coverage:** Very few transactions are recorded after June. The apparent decline may be a coverage issue rather than a real change in activity.
- **Missing categories:** Some location and channel values are missing or marked `Unknown`. Channel-share charts include `Unknown`; the 42.1% digital channel KPI excludes it.
- **Interpretation:** The analysis describes successful transactions and observed associations. It does not establish the effects of a proposed campaign, and **transaction value is not bank revenue**.
