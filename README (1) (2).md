# Retention & Cohort Analysis (Python)

An end-to-end cohort and customer retention analysis project built in **Google Colab (Python)** using `pandas`, `matplotlib`, and `seaborn`. The project explores customer acquisition, retention dynamics, and cohort revenue performance based on an e-commerce dataset (`client base.xlsx`, 11,904 order records across 3,000 customers).

---

## 📂 Project Structure

```text
python-eda-cohort-analysis/
├── notebooks/
│   └── Retention_&_Cohort_Analysis.ipynb   # Main Google Colab notebook with code & charts
├── docs/
│   └── index.html                          # Exported HTML report / dashboard
├── requirements.txt                        # Python libraries used in the project
└── README.md
```

---

## 🛠️ What Was Done in Google Colab

### 1. Data Loading & Basic Structure Inspection
* Imported core libraries (`pandas`, `matplotlib.pyplot`, `seaborn`) and uploaded the Excel dataset via `google.colab.files`.
* Loaded the `orders` and `customers` sheets into DataFrames using `pd.read_excel()`.
* Performed exploratory structure and data quality checks:
  * Checked dataset dimensions (`.shape`: `11,904` rows), column names (`.columns`), and sample rows (`.head()`).
  * Verified data types and memory usage (`.info()`) and generated descriptive statistics (`.describe()`).
  * Checked for missing values (`.isna().sum()`, `.notna().sum()`) and duplicate user records (`.duplicated().sum()`, identifying `8,904` repeat order records).

### 2. Feature Engineering (Dates & Cohorts)
* Converted `registration_date` and `order_date` to `datetime64[ns]` format using `pd.to_datetime()`.
* Created cohort and time-period columns:
  * `cohort_month` — formatted as `YYYY-MM` from the customer's registration date.
  * `order_month` — formatted as `YYYY-MM` from the order date.
  * `month_elapsed` — calculated the exact difference in months between `order_date` and `registration_date` using `.dt.year` and `.dt.month`.

### 3. Customer Acquisition & Sales Dynamics
* Grouped data by `cohort_month` (`.nunique()` on `user_id`) to calculate monthly new customer acquisition (`acq_counts` / Cohort Size).
* Aggregated monthly sales metrics (`monthly`) using `.groupby("order_month").agg()` to track total **Orders** (`count`) and **Revenue** (`sum`).

### 4. Customer Retention & Cohort Analysis
* Calculated active returning users per cohort and lifecycle month (`retention_counts`).
* Built a cohort pivot table (`pivot_table(index="cohort_month", columns="month_elapsed")`) and computed **Retention Rate (%)** by dividing active users by initial `cohort_size` (`.div(cohort_size, axis=0)`).

### 5. Cohort Revenue & Cumulative Revenue
* Aggregated cohort revenue by `cohort_month` and `month_elapsed` (`rev_by_cohort`).
* Calculated **Cumulative Revenue** (`revenue_cum`) across cohort lifetimes using `.groupby("cohort_month")["revenue"].cumsum()` and reshaped the results into pivot matrices for visualization.

### 6. Data Visualization & Reporting
Built 6 analytical visualizations using `matplotlib` and `seaborn`:
1. **New Customers by Month (Cohort Size)** — annotated bar chart (`sns.barplot`).
2. **Monthly Revenue & Order Dynamics** — dual-axis chart (`plt.subplots` with bar chart for Revenue and line chart for Orders).
3. **Returning Customers by Cohort (Count)** — cohort heatmap (`sns.heatmap`).
4. **Customer Retention Rate (%)** — percentage cohort heatmap (`fmt=".1f"`).
5. **Cohort Revenue by Lifecycle Month** — revenue heatmap (`fmt=".0f"`).
6. **Cumulative Cohort Revenue** — cumulative revenue heatmap.

---

## 🧰 Tools & Libraries Used
* **Environment:** Google Colab (Python 3)
* **Data Manipulation:** `pandas` (`read_excel`, `info`, `describe`, `isna`, `duplicated`, `to_datetime`, `groupby`, `agg`, `pivot_table`, `nunique`, `cumsum`, `div`)
* **Visualization:** `matplotlib`, `seaborn`
