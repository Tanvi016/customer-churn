# Customer Churn & Usage Pattern Analysis 📉🔄

An end-to-end Exploratory Data Analysis (EDA) project focused on decoding customer behavior and churn drivers for subscription-based platforms (SaaS / OTT). With customer retention being a primary driver of recurring revenue, this project aims to identify at-risk segments, evaluate usage patterns, and provide data-driven retention strategies to stabilize the user base.

## 👤 Author

**Tanvi Nagvekar**

---

## 📂 Dataset Overview

The analysis is conducted on the **Customer Subscription Churn & Usage Patterns** dataset, representing a comprehensive view of user interactions and billing histories.

* **Data Scale:** 2,800 unique customer records (Zero missing values).
* **Core Structural Attributes:** * *Demographics/Plan:* `user_id`, `signup_date`, `plan_type` (Basic, Standard, Premium), `monthly_fee`, `tenure_months`.
* *Engagement Metrics:* `avg_weekly_usage_hours`, `last_login_days_ago`.
* *Friction/Service Metrics:* `support_tickets`, `payment_failures`.
* *Target Variable:* `churn` (Yes/No).



---

## 💡 Key Issues Solved

High churn rates pose a direct threat to revenue sustainability. This project acts as a diagnostic tool by addressing several core business problems:

1. **Retention Instability Diagnosis:** Quantifying the baseline churn metric to understand the severity of customer drop-offs.
2. **Lifecycle Vulnerability:** Identifying exactly *when* customers are most likely to leave (e.g., early trial periods vs. late-stage fatigue) by segmenting user tenure.
3. **Engagement vs. Drop-off:** Establishing the link between declining weekly usage hours, inactivity (last login), and imminent churn.
4. **Friction Identification:** Measuring how transactional issues (payment failures) and service hurdles (support tickets) compound the risk of cancellation.

---

## 🛠️ Methodology & Analytical Approach

### 1. Data Preprocessing & Profiling

* **Structural Formatting:** Converted raw text fields like `signup_date` into proper datetime objects for time-series extraction.
* **Automated Profiling:** Leveraged the `sheryanalysis` library to rapidly generate baseline statistics, verify data integrity (confirming 0 null values), and categorize numerical vs. categorical distributions.

### 2. Exploratory Data Analysis (EDA)

* **Baseline Churn Benchmarking:** Calculated the absolute churn rate, revealing a severe **57.32%** churn rate across the 2,800 customers.
* **Tenure Segmentation:** Engineered a new `tenure_bucket` feature, categorizing users into distinct lifecycle stages (*0–3 months, 3–6 months, 6–12 months, 12–24 months, 24–36 months*) to map retention survival curves.
* **Visual Diagnostics:** Plotted bar charts and proportion matrices to visually correlate customer tenure stages with their respective churn probabilities.

---

## 💻 Tech Stack

* **Programming Language:** Python
* **Data Manipulation & Processing:** Pandas, NumPy
* **Data Visualization & Analysis:** Matplotlib, Seaborn, SheryAnalysis

---

## 🚀 Key Insights & Business Recommendations

Based on the EDA, blanket discounts are ineffective. Retention requires targeted, behavioral interventions:

* **Detect Content Fatigue Early:** Track declining watch/usage hours week-over-week. Flag users with consistent engagement drops and proactively recommend new or trending content to reduce boredom-induced churn.
* **Prevent “Binge → Drop” Churn:** Identify users who consume heavily over a short period and then stop. Push immediate follow-up recommendations to extend their engagement lifecycle after peak consumption ends.
* **Improve Trial-to-Paid & Billing Experience:** A significant portion of churn is transactional. Monitor payment failures tightly, simplify subscription management, and send proactive reminders before card expiry.
* **Segment Users by Engagement Risk:**
* *High Risk:* Low usage + prolonged inactivity + payment/support issues.
* *Medium Risk:* Gradual decline in weekly usage hours.
* *Low Risk:* High usage and frequent, consistent logins.



---

## ⚙️ How to Run Locally

1. **Clone the repository:**
```bash
git clone https://github.com/Tanvi016/Customer-Churn-Analysis.git
cd Customer-Churn-Analysis

```


2. **Install requirements:**
Ensure your Python environment has the necessary analytical packages:
```bash
pip install pandas numpy matplotlib seaborn sheryanalysis

```


3. **Execute the analysis:**
Open the Jupyter Notebook to explore the interactive EDA:
```bash
jupyter notebook customer_churn_eda.ipynb

```
