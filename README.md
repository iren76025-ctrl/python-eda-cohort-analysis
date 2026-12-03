# Python EDA & Cohort Retention Analysis

## Project Overview

This project presents an Exploratory Data Analysis (EDA) and cohort retention study of e-commerce customer behavior and sales dynamics throughout 2025 using Python. The analysis covers data quality validation, feature engineering, new customer acquisition tracking, monthly revenue and order trends, cohort retention matrices (both user counts and percentage rates), cumulative cohort revenue, and an interactive HTML dashboard.

Open in Googl Colab https://colab.research.google.com/drive/1yKeCA38LTUXiBW5GK2Lv3A57gkasBQvj

## Tools

* **Python**
* **Pandas** (data cleaning, validation, date transformations, grouping, pivot tables)
* **Matplotlib / Seaborn** (heatmaps, bar charts, dual-axis line plots)
* **Google Colab / Jupyter Notebook**
* **GitHub** for project publication and GitHub Pages hosting

## Dataset

The analysis uses a clean e-commerce dataset (`df_orders`) containing **11,904 orders** from **3,000 unique customers** across 2025, with zero missing values across all columns:

| Column | Description |
| :--- | :--- |
| `user_id` | Unique customer identifier (`3,000` unique users; `8,904` repeat order records) |
| `registration_date` | Customer registration date (`YYYY-MM-DD`) |
| `order_date` | Order transaction date (`YYYY-MM-DD`) |
| `order_id` | Unique order identifier |
| `purchase_amount` | Order monetary value in USD (mean: `$132.11`, min: `$20.00`) |
| `order_channel` | Customer acquisition/order channel (e.g., Email, Google Ads, Unknown) |
| `payment_method` | Payment method used (e.g., Debit Card, Credit Card) |
| `items_count` | Number of items in the order (mean: `2.64`) |
| `delivery_days` | Order delivery duration in days (mean: `4.85`) |
| `order_status` | Current status of the order |
 Open in Google Colab https://drive.google.com/drive/folders/1nT42I2f6jdKGU9VNm_2L8sfOJgCi-5-o?hl=uk-UA
## Repository Structure

```text
python-eda-cohort-analysis/
├── README.md
├── data/
│   └── client_base.xlsx
├── docs/
│   └── index.html
└── notebooks/
    └── retention_&_cohort_analysis.ipynb
```

## Analysis Steps

1. Loaded the dataset and performed comprehensive Exploratory Data Analysis (EDA): checked column names (`.columns`), data types (`.info()`), descriptive statistics (`.describe()`), missing values (`.isna().sum()`), and user duplication/uniqueness (`.duplicated().sum()`, `.nunique()`).
2. Converted `registration_date` and `order_date` to `datetime64` format and engineered cohort features: `cohort_month`, `order_month`, and `month_elapsed` (months since customer registration).
3. Analyzed monthly new customer acquisition dynamics (cohort sizes from January to December 2025).
4. Evaluated monthly sales performance by aggregating total revenue and order counts across 2025.
5. Built cohort pivot tables (`retention_pivot`) to track returning customer counts by cohort and lifetime month, and normalized them into percentage retention matrices (`retention_pct`).
6. Computed cohort revenue and cumulative cohort revenue (`cumsum()`) across months elapsed.
7. Visualized acquisition bar charts, dual-axis sales charts, and cohort retention/revenue heatmaps using Seaborn and Matplotlib.
8. Exported a final consolidated HTML dashboard (encoding figures in base64) and formulated actionable business conclusions.

## Key Python Topics Used

* **EDA & Data Quality:** `.info()`, `.describe()`, `.isna().sum()`, `.notna().sum()`, `.duplicated().sum()`, `.nunique()`
* **Date & Feature Engineering:** `pd.to_datetime()`, `.dt.to_period('M')`, `.dt.year`, `.dt.month`
* **Grouping & Aggregations:** `.groupby()`, `.agg()`, `.cumsum()`, `.sort_values()`, `.reset_index()`
* **Cohort Modeling:** `.pivot_table()`, row-wise percentage normalization (`div(cohort_size, axis=0) * 100`)
* **Visualization & Reporting:** `sns.barplot()`, `sns.heatmap()`, `ax.twinx()`, `io.BytesIO()`, `base64` HTML dashboard export

## Key Insights

Based on the analyzed 2025 dataset (11,904 orders, 3,000 unique users):

* **Data Completeness & Repeat Behavior:** The dataset has zero missing values. Out of 11,904 orders, there are 3,000 unique customers and 8,904 repeat purchase rows, confirming strong repeat buying activity.
* **Customer Acquisition Peak:** New user acquisition peaked sharply in **July 2025 (452 new users)** compared to 175–317 users in other months, gradually tapering down to **175 users in December 2025**.
* **Revenue & Order Volume Surge:** Monthly revenue and order volume peaked in summer, reaching **$176,556** in July and **$179,603** in August (with a record **1,409 orders** in August), up from $71,546 (554 orders) in January 2025.
* **Strong Month-1 Retention:** On average, **50% to 58%** of customers return in the first month after registration (e.g., **54.9%** for the July cohort and a peak of **60.5%** for the September cohort). By Month 3, retention stabilizes at **30–38%** before gradually declining.
* **Cumulative Revenue Leaders:** Most cohort revenue is generated within the first **3–4 months** of a customer's lifecycle. The **July 2025 cohort** generated the highest cumulative revenue (**$259,783** over 6 months), followed by the **January 2025 cohort** (**$190,411** over 12 months).

## Recommendations / Next Steps

* **Scale July 2025 Acquisition Channels:** Audit the marketing campaigns and traffic sources (`order_channel`) that drove the July 2025 acquisition spike (452 users) to replicate successful customer acquisition strategies.
* **Launch Month 2–3 Trigger Campaigns:** Introduce automated CRM workflows, personalized email offers, or loyalty bonuses during Months 2 and 3 post-registration to flatten the retention drop-off after Month 1.
* **Channel & Order Value Segmentation:** Break down cohort retention and cumulative LTV by `order_channel` and `items_count` to identify which channels bring the highest-retaining customers.

## Files

* `notebooks/retention_&_cohort_analysis.ipynb` — complete Python notebook with EDA, cohort calculations, heatmaps, and conclusions
* `docs/index.html` — final interactive HTML dashboard
* `data/client_base.xlsx` — e-commerce dataset (11,904 orders, 3,000 users)
