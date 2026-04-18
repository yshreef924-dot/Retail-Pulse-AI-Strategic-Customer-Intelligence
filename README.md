# 🚀 RetailPulse AI: Strategic Customer Intelligence

**Turn raw transactions into revenue strategy — in seconds.**

---

## 🤔 The Problem
You have **thousands of customers** and one budget. Who gets the loyalty reward? Who needs a win-back campaign? Who's about to churn without a single warning?  
Most businesses answer these questions with gut instinct. **RetailPulse AI** answers them with **data**.

---

## 💡 The Solution
An end-to-end machine learning pipeline that ingests raw e-commerce transactions, engineers **RFM features** (Recency, Frequency, Monetary Value), and clusters customers into **4 actionable business archetypes** — all wrapped in a professional analytical framework.

---

## ✨ What You Get

| Segment | Who They Are | What To Do |
| :--- | :--- | :--- |
| 💎 **Champions** | High spenders, buy often, bought recently | Reward them. They're your revenue engine. |
| 🛒 **Loyal Regulars** | Steady, predictable, reliable | Keep them visible. Prevent silent drift. |
| 🌱 **New / Promising** | Recent first-timers with untapped potential | Nurture fast — the first 60 days are everything. |
| 😴 **At-Risk** | Once active, now quiet | Win them back before they're gone for good. |

> **Why does this matter?** A Champions cohort that represents 10% of customers can easily drive 40–50% of revenue. Identifying them is the difference between a generic newsletter and a targeted strategy.

---

## 🎬 System Workflow
**Upload Transactions** → **Auto-Cleaning** → **RFM Computation** → **AI Clustering** → **Interactive Insights** → **Export Results**

### The analysis features:
- 📊 **Segment Distribution** — Visual breakdown of your customer base.
- 🔵 **RFM Analysis** — Comparison between Recency, Frequency, and Monetary value.
- 📋 **Strategic Summary** — Avg. spend, frequency, and total revenue per segment.
- 🔍 **Actionable Business Intelligence** — Specific recommendations for each group.

---

## 🏗️ Project Structure
```text
📦 RetailPulse-AI/
├── 🐍 app.py                   # Streamlit web application (Dashboard)
├── 📓 online_retail.ipynb      # Full research & modeling notebook
├── 📊 online_retail_II.xlsx    # Source dataset (UCI Online Retail II)
└── 📄 requirements.txt         # Python dependencies
```
## ⚙️ How It Works
## 1. Data Cleaning
 Raw transactions are filtered aggressively:
 
 Only valid invoice numbers (cancellations dropped)
 Null Customer IDs removed
 Non-positive prices/quantities removed

## 2. RFM Feature Engineering
Each customer is reduced to three metrics:

- Recency — days since last purchase (lower = better)
- Frequency — number of unique invoices
- Monetary Value — total spend (£)

## 3. K-Means Clustering (k=4)
- Features are standardized using StandardScaler
- Optimal k=4 selected using:
  - Elbow Method
  - Silhouette Score

## 🚀 Getting Started
Prerequisites
Python 3.9 or higher
- pip
- Installation

```bash
# 1. Clone the repository
git clone https://github.com/Mohamedtarek00212/Retail-Customer-Segmentation.git
cd Retail-Customer-Segmentation

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the dashboard
streamlit run app.py
```
## 📓 Notebook Walkthrough
The Jupyter notebook (online_retail.ipynb) is the full research story behind the app:

✅ Exploratory Data Analysis with distribution plots and box plots

✅ Data quality audit (nulls, cancellations, invalid codes)

✅ 3D scatter visualisation of RFM space (before and after scaling)

✅ Elbow Method + Silhouette Score to justify k=4

✅ Violin plots of RFM distributions per cluster

✅ Deep-dive insights and actionable recommendations per segment

✅ Production readiness notes (model persistence, data pipeline, monitoring)

## 🧰 Tech Stack
| Tool             | Role                           |
| ---------------- | ------------------------------ |
| Pandas           | Data wrangling and aggregation |
| Scikit-learn     | StandardScaler + KMeans        |
| Plotly / Seaborn | Visualization                  |
| openpyxl        | Excel file I/O              |

## 📊 Dataset
UCI Online Retail II Dataset

- Transactions from a UK-based online retailer
- Period: December 2009 – December 2011
- ~1 million rows across 2 yearly sheets
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/)

## 🗺️ Roadmap
- [x] Add a date-range filter to analyse segment evolution over time
- [x] Persist the trained model with joblib for instant predictions
- [x] Add cohort retention analysis
- [x] Deploy to Streamlit Community Cloud with one-click demo

## 🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

## 📄 License
MIT — do whatever you want with it, just don't blame us if your marketing budget disappears into the Champions segment.




