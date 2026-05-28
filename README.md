# 🏦 Banking Fraudulent Transactions — Data Analysis

> An end‑to‑end exploratory data analysis (EDA) and business‑intelligence project that investigates fraudulent banking transactions across Indian cities, uncovering the *where*, *how*, and *who* behind fraud — backed by Python analysis and an interactive Power BI dashboard.

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557c" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0" alt="Seaborn"/>
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License"/>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Key Insights](#-key-insights)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Analysis Highlights](#-analysis-highlights)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🔎 Overview

This project performs a comprehensive analysis of **~1.05 million banking transactions** to identify, quantify, and visualize patterns in fraudulent activity. It combines a **Python (Jupyter) analytical layer** for data exploration with a **multi‑page interactive Power BI dashboard** for executive‑level reporting.

The goal is to convert raw transaction logs into **actionable intelligence** — answering questions such as *which cities are fraud hotspots*, *which transaction types are riskiest*, and *how fraud has evolved over time*.

---

## 🎯 Business Problem

Financial fraud directly erodes revenue and customer trust. Banks need to understand:

- **How much** of their transaction volume and value is fraudulent?
- **Where** (geographically) is fraud concentrated?
- **What** transaction types, card types, and expense categories carry the most risk?
- **Who** (demographically) is most affected?
- **When** does fraud spike over time?

This analysis answers each of these to support **risk monitoring, resource allocation, and fraud‑prevention strategy**.

---

## 📊 Dataset

The analysis is built on `Fraud_Detection_Data.csv`, containing transaction‑level records.

| Column | Description |
|---|---|
| `Date` | Date of the transaction |
| `nameOrig` | Unique customer / originating account identifier |
| `amount` | Transaction amount |
| `oldbalanceOrg` | Account balance before the transaction |
| `newbalanceOrig` | Account balance after the transaction |
| `City` | City where the transaction originated |
| `type` | Transaction type (`CASH_OUT`, `PAYMENT`, `CASH_IN`, `TRANSFER`, `DEBIT`) |
| `Card Type` | Card category (`Silver`, `Signature`, `Platinum`, `Gold`, `Classic`, `Mass`) |
| `Exp Type` | Expense category (`Food`, `Fuel`, `Bills`, `Entertainment`, `Grocery`, `Travel`, etc.) |
| `Gender` | Customer gender (`M` / `F`) |
| `isFraud` | Target flag — `1` = fraudulent, `0` = legitimate |

**Scale:** ~1.05M transactions • ~1M unique customers • 100+ cities • multi‑year span (2011–2015).

> 📌 *Note: The raw CSV is not included in this repository due to size/privacy. Place your `Fraud_Detection_Data.csv` in the project root before running the notebook.*

---

## 🛠 Project Workflow

```
Raw CSV  ─►  Data Loading  ─►  Cleaning & Type Casting  ─►  Aggregation & Grouping
   │                                                              │
   └──────────────►  Python EDA (Matplotlib / Seaborn)  ◄─────────┘
                                   │
                                   ▼
                     Power BI Data Model & DAX Measures
                                   │
                                   ▼
                   Interactive 3‑Page BI Dashboard (HLD / LLD / LLD1)
```

1. **Data Ingestion** — Load transactions with `pandas`.
2. **Exploration** — Inspect shape, uniqueness, and distributions of cities, types, card types, and gender.
3. **Feature Aggregation** — Group by `City`, `type`, `Exp Type`, `Gender`, and `Card Type` to compute fraud rates and monetary impact.
4. **Visualization** — Build bar, line, and pie charts to surface patterns.
5. **BI Reporting** — Model the data in Power BI with custom DAX measures and slicers for self‑service analytics.

---

## 💡 Key Insights

| Metric | Value |
|---|---|
| **Total Customers** | ~1.05M |
| **Fraudulent Transactions** | ~176K |
| **% Fraudulent Transactions** | **16.76%** |
| **Total Transaction Amount** | ₹39,875M |
| **Total Fraud Amount** | ₹4,532M |
| **Successful Transaction Amount** | ₹35,343M |
| **Success Rate (by amount)** | **88.63%** |

**Notable findings:**

- 🏙️ **Metro cities dominate volume** — Bengaluru, Greater Mumbai, Ahmedabad, and Delhi show the highest transaction counts; smaller cities like Godhra and Azamgarh show the **highest fraud *rates*** (25–27%).
- 💳 **`CASH_OUT` and `PAYMENT`** are the most frequent transaction types, while **`TRANSFER`** carries a disproportionately high fraud incidence.
- 🧾 **Expense categories are evenly risky** — fraud rate hovers around **16–17%** across Food, Fuel, Bills, Entertainment, Grocery, and Travel.
- 💠 **Card type distribution is balanced** — Silver, Platinum, Signature, and Gold each account for ~24–26% of customers.
- 📈 **Temporal trend** — transaction and fraud volume rose into 2012–2013, peaked, then declined toward 2015.

---

## 📈 Power BI Dashboard

The interactive dashboard spans **three report pages**, each at a different level of detail:

| Page | Focus |
|---|---|
| **HLD** (High‑Level Design) | Executive KPIs — fraud count, fraud %, city‑wise expense matrix, transactions by type |
| **LLD** (Low‑Level Design) | Deep‑dive — fraud % by expense type & gender, fraud % by transaction type, success/total amount KPIs, yearly trend lines |
| **LLD1** | Granular tables — expense‑type fraud breakdown, gender & card‑type splits, decomposition tree, customer counts |

**Interactive controls:** slicers for *Expense Type*, *Transaction Type*, *Card Type*, *City*, and *Gender* enable dynamic, self‑service filtering across all visuals.

> 🖼️ Dashboard screenshots are available in the [`/assets`](./assets) folder.

---

## 🧰 Tech Stack

- **Language:** Python 3.10
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`
- **Notebook:** Jupyter
- **BI Tool:** Microsoft Power BI (DAX measures, slicers, decomposition tree)
- **Data Format:** CSV

---

## 📁 Repository Structure

```
Banking-Fraudulent-Transactions-Analysis/
│
├── Banking_Fraudulent_transactions-DataAnalysis.ipynb   # Python EDA notebook
├── Fraud_Detection_Data.csv                             # Source dataset (add locally)
├── Banking-Fraudulent_Transaction_Data_Analysis.pbix    # Power BI dashboard
├── assets/                                              # Dashboard screenshots
│   ├── dashboard_HLD.png
│   ├── dashboard_LLD.png
│   └── dashboard_LLD1.png
├── requirements.txt                                     # Python dependencies
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Jupyter Notebook / JupyterLab
- Microsoft Power BI Desktop (to open the `.pbix` file)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Banking-Fraudulent-Transactions-Analysis.git
cd Banking-Fraudulent-Transactions-Analysis

# 2. (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add the dataset
#    Place Fraud_Detection_Data.csv in the project root

# 5. Launch the notebook
jupyter notebook Banking_Fraudulent_transactions-DataAnalysis.ipynb
```

### `requirements.txt`
```
numpy
pandas
matplotlib
seaborn
jupyter
```

---

## 🔬 Analysis Highlights

A few representative analyses performed in the notebook:

```python
# Fraud rate by city (%)
fraud_percentage_by_city = Data.groupby('City')['isFraud'].mean() * 100

# Fraud rate by transaction type (%)
fraud_percentage_by_type = Data.groupby('type')['isFraud'].mean() * 100

# City-wise monetary impact: fraud vs successful share of total amount
city_wise_summary = Data.groupby('City').agg(
    TotalAmount=('amount', 'sum'),
    FraudAmount=('amount', lambda x: x[Data['isFraud'] == 1].sum()),
    SuccessfulAmount=('amount', lambda x: x[Data['isFraud'] == 0].sum())
)
city_wise_summary['%FraudTransaction_amount'] = (
    city_wise_summary['FraudAmount'] / city_wise_summary['TotalAmount'] * 100
)

# Transaction volume trend over time
Data['Date'] = pd.to_datetime(Data['Date'])
transaction_volume_over_time = Data.groupby(Data['Date'].dt.to_period("Y")).size()
```

The notebook visualizes each of these with annotated bar, line, and pie charts for quick interpretation.

---

## 🔮 Future Improvements

- 🤖 **Predictive modeling** — train classification models (Logistic Regression, Random Forest, XGBoost) to *predict* `isFraud` rather than just describe it.
- ⚖️ **Class‑imbalance handling** — apply SMOTE / class weighting for robust fraud detection.
- 🧮 **Feature engineering** — derive balance‑delta, transaction‑frequency, and time‑based features.
- ⏱️ **Real‑time scoring** — deploy as an API for live transaction risk scoring.
- 📡 **Automated refresh** — connect Power BI to a live data source with scheduled refresh.

---

## 👤 Author

**Harsh Pandey**

If you find this project useful, please ⭐ the repository!

---

## 📄 License

This project is released under the **MIT License** — feel free to use, modify, and distribute with attribution.
