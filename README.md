# 🇮🇳 Digital Payments Intelligence
### A Data Analysis of India's Digital Payment Trends Using NPCI Data (2021–2026)

📊 *Transforming India's digital payment data into financial insights and business intelligence.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![NPCI](https://img.shields.io/badge/Data_Source-NPCI-008080?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-FinTech%20%7C%20Finance-17365D?style=for-the-badge)

---

## 📌 1. Project Overview

India's financial ecosystem is undergoing a significant transformation through the expansion of digital payment infrastructure.

**Digital Payments Intelligence** is an applied financial data analytics project that examines India's digital payment ecosystem using daily payment statistics attributed to the National Payments Corporation of India (NPCI).

The project uses Python and Google Colab to analyse transaction volumes, reported transaction values, average ticket sizes, growth patterns and payment-channel performance across 11 payment systems.

The objective is to understand how digital payment data can be converted into meaningful financial intelligence and actionable business insights for banks, FinTech companies and payment service providers.

Rather than focusing exclusively on UPI, the project takes a broader approach to understanding India's electronic payment ecosystem.

## 🎯 2. Business Problem & Project Objectives

**Business Problem**

How can daily digital payment transaction data help financial institutions understand payment-channel activity, identify growth patterns and make better operational and strategic decisions?

**Project Objectives**

- Analyse transaction volumes and reported values across 11 payment channels.
- Examine UPI daily transaction activity and trends.
- Calculate aggregate average ticket size (ATS).
- Evaluate payment-channel contribution by transaction volume and value.
- Calculate annual growth and Compound Annual Growth Rate (CAGR).
- Identify monthly and weekday transaction patterns.
- Examine relative volatility and correlations between selected payment channels.
- Identify unusual observations and data-quality issues.
- Develop evidence-based recommendations for financial institutions and payment businesses.

## 🏦 3. Data Source & Dataset Overview

**Primary Data Source:** National Payments Corporation of India (NPCI)

The project uses a supplied daily NPCI payment statistics dataset.

| Dataset Attribute | Details |
|---|---|
| Dataset frequency | Daily |
| Period covered | 1 May 2021 – 8 October 2026 |
| Total observations | 1,987 |
| Total columns | 23 |
| Payment channels | 11 |
| Key variables | Date, transaction value and transaction count |
| Data format | CSV |

### Payment Channels Analysed

The dataset contains paired transaction-value and transaction-count indicators for:

1. UPI – Unified Payments Interface
2. IMPS – Immediate Payment Service
3. AePS Cash Withdrawals
4. AePS Fund Transfers
5. BHIM Aadhaar Pay
6. APBS – Aadhaar Payment Bridge System
7. NACH Credit (excluding APBS)
8. NACH Debit
9. FASTag (NETC) Toll and Parking
10. ATM Network (NFS) Transactions
11. Cheques (CTS)

This provides a broader view of India's digital and electronic payment infrastructure, covering retail payments, assisted banking, bulk payments and electronic toll collection.

## 🛠️ 4. Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming and analytical calculations |
| Google Colab | Cloud-based notebook development and execution |
| Pandas | Data loading, cleaning, manipulation and aggregation |
| NumPy | Numerical calculations and validation |
| Matplotlib | Financial and transaction trend visualisations |
| Seaborn | Statistical visualisations, heatmaps and correlation analysis |

## ⚙️ 5. End-to-End Analytical Workflow

The project follows a structured 12-step analytical workflow.

### Step 1 – Business Problem Definition
Established the research question, identified the target stakeholders and defined the analytical questions relevant to digital payment businesses.

### Step 2 – Data Collection & Source Documentation
Identified the supplied NPCI daily payment statistics dataset and established the requirements for source and unit verification.

### Step 3 – Data Loading
Imported the CSV into Google Colab using Pandas and examined the dataset structure.

### Step 4 – Data Understanding
- Inspected rows, columns and data types.
- Identified transaction-value and transaction-count fields.
- Automatically mapped payment channels to their corresponding metrics.

### Step 5 – Data Quality Assessment
- Checked missing values.
- Examined duplicate rows and dates.
- Validated date fields.
- Checked negative numerical observations.
- Identified unusual observations requiring further investigation.

### Step 6 – Data Cleaning & Preparation
- Created a separate cleaned analytical dataset.
- Converted dates and numerical fields into appropriate formats.
- Removed invalid-date records and exact duplicate rows where applicable.
- Created year, month, weekday and year-month features.
- Preserved missing observations rather than automatically replacing them with zero.

### Step 7 – Exploratory Data Analysis (EDA)
Calculated:
- Total reported transaction value.
- Total transaction count.
- Aggregate average ticket size.
- Payment-channel value contribution.
- Payment-channel transaction-volume contribution.
- Yearly summaries and comparable-year growth.

### Step 8 – Data Visualisation
Developed 12 analytical visualisation exercises to understand payment-channel performance and transaction patterns.

### Step 9 – Statistical Checks & Verification
- Interquartile Range (IQR) outlier screening.
- Missing-value impact analysis.
- Inspection of unusually high observations.
- Reconciliation checks between calculated summaries and source columns.

### Step 10 – Business Insights
Interpreted payment-channel performance, transaction patterns, average ticket sizes, volatility and correlations.

### Step 11 – Business Recommendations
Developed strategic recommendations for banking institutions, FinTech companies and payment service providers.

### Step 12 – Executive Summary & Presentation
Structured the analytical findings into a business-oriented executive summary and group presentation framework.

## 📊 6. Data Visualisation & Analytical Exercises

The notebook includes the following 12 visualisation exercises:

| No. | Visualisation | Business Purpose |
|---|---|---|
| 1 | Total Transaction Volume by Channel | Compare payment-channel usage |
| 2 | Total Transaction Value by Channel | Compare reported financial activity |
| 3 | Average Ticket Size Comparison | Understand average transaction amounts |
| 4 | UPI Daily Transaction Count Trend | Examine UPI usage over time |
| 5 | UPI Daily Transaction Value Trend | Examine UPI value movements |
| 6 | UPI Yearly Value & Transaction Count | Compare annual UPI activity |
| 7 | Monthly Trends Across Selected Channels | Examine channel-level time patterns |
| 8 | Coefficient of Variation | Compare relative transaction-value volatility |
| 9 | Correlation Heatmap | Examine co-movement between selected channels |
| 10 | Payment-Channel Value Share | Evaluate contribution to total reported value |
| 11 | Payment-Channel Volume Share | Evaluate contribution to total transaction count |
| 12 | UPI Monthly Transaction Heatmap | Identify monthly patterns across years |

## 💰 7. Financial & Statistical Calculations

The project applies financial and statistical concepts to payment transaction data.

**A. Average Ticket Size (ATS)**

Average Ticket Size measures the average reported amount per transaction.

Formula:

ATS = Total Transaction Value ÷ Total Transaction Count

**B. Compound Annual Growth Rate (CAGR)**

CAGR measures the annualised growth rate over a specified period.

Formula:

CAGR = [(Ending Value / Beginning Value)^(1 / Number of Years) − 1] × 100

The notebook uses comparable full calendar years for its default value-CAGR comparison.

**C. Payment-Channel Contribution**

Value Share (%) = (Channel Total Value / Total Value Across Channels) × 100

Volume Share (%) = (Channel Transaction Count / Total Transaction Count Across Channels) × 100

**D. Coefficient of Variation (CV)**

CV (%) = (Standard Deviation / Mean) × 100

Used to compare relative variation across payment channels with different transaction scales.

**E. Correlation Analysis**

Used to examine the relationship between selected daily transaction-count series.

**F. Outlier Detection – IQR Method**

IQR = Q3 − Q1

Upper Screening Boundary = Q3 + (1.5 × IQR)

Values exceeding the boundary are flagged for review, not automatically classified as errors or fraud.

## 🔎 8. Data Quality & Analytical Discipline

Data validation is an important part of this project.

The supplied dataset contains:

- 1,987 daily records.
- No exact duplicate rows.
- No duplicate dates.
- No invalid dates detected.
- 56 missing numeric observations across the payment indicators.

Missing observations are retained as missing rather than automatically interpreted as zero.

The notebook also distinguishes between statistical outliers and confirmed data errors.

These practices help maintain analytical reliability and prevent unsupported conclusions.

## 💡 9. Business Intelligence & Strategic Recommendations

The analysis is designed to support decision-making in the following areas:

| Stakeholder | Potential Business Application |
|---|---|
| Banks | Monitor payment-channel activity and operational performance |
| FinTech Companies | Understand transaction trends and payment-channel opportunities |
| Payment Service Providers | Improve transaction monitoring and merchant services |
| Banking Operations | Support payment capacity and operational planning |
| Financial Analysts | Interpret transaction growth and value trends |
| Strategy Teams | Identify areas requiring further investigation and investment analysis |

**Key strategic recommendations:**

1. Strengthen digital payment reliability through transaction monitoring and operational controls.
2. Improve merchant reconciliation, settlement reporting and payment-related services.
3. Use transaction trends to support operational capacity planning.
4. Evaluate assisted payment access using AePS and ATM activity alongside geographic data.
5. Improve bulk-payment operations using NACH and APBS activity patterns.
6. Investigate missing values and unusual observations before making business decisions.

## ⚠️ 10. Analytical Limitations

The dataset provides transaction-level aggregates by day and payment channel, but does not contain:

- Bank-level revenue or transaction fees.
- Operating costs or profitability.
- Individual customer information.
- Fraud outcomes or failed transaction records.
- Settlement balances or actual liquidity positions.
- Detailed geographical or customer segmentation.

Therefore, the analysis is descriptive and exploratory. It cannot independently establish bank profitability, fraud rates, customer behaviour or causal relationships.

The original NPCI source URL, download date and monetary unit should also be verified against the source documentation before external publication.

## 🎓 11. Skills Demonstrated

### Technical Skills
- Python fundamentals
- Google Colab notebook development
- Pandas data manipulation
- NumPy numerical operations
- Data cleaning and validation
- Exploratory Data Analysis (EDA)
- Date and time feature engineering
- Financial metric calculations
- Statistical analysis
- Data visualisation
- Correlation analysis
- IQR-based outlier screening

### Financial & Business Skills
- Financial data interpretation
- Transaction growth analysis
- Average ticket size analysis
- Comparative payment-channel analysis
- Business problem-solving
- Evidence-based decision-making
- Strategic business recommendations
- FinTech and digital payment ecosystem understanding

## 📂 12. Repository Structure

```text
Digital-Payments-Intelligence/
│
├── README.md
│
├── data/
│   └── raw_data.csv
│
├── notebooks/
│   └── NPCI_Group_Google_Colab_Analysis_Graphs_Fixed.ipynb
│
├── reports/
│   └── Digital_Payments_Intelligence_Recruiter_Portfolio.pdf
│
└── case-study/
    └── FASTag_Toll_Payments_Case_Study.pdf
```

*Suggested repository structure. Rename the case-study PDF to match the actual file you upload. Check data redistribution permissions before publishing the raw CSV.*

## 🚀 13. Project Outcome

This project demonstrates how raw digital payment statistics can be transformed into structured financial analysis and business intelligence.

By combining Python-based data processing, financial calculations, statistical techniques and business interpretation, the project connects technical analytics with practical applications in banking, FinTech and digital payment operations.

The broader objective is to demonstrate the ability to understand financial data, identify meaningful trends, validate information and communicate evidence-based business insights.

---

### 📌 Project Information

**Project Name:** Digital Payments Intelligence

**Project Theme:** A Data Analysis of India's Digital Payment Trends Using NPCI Data

**Domain:** FinTech | Banking | Digital Payments | Financial Analytics

**Data Source:** NPCI daily payment statistics (supplied dataset)

**Period:** 2021–2026

**Tools:** Python | Google Colab | Pandas | NumPy | Matplotlib | Seaborn

**Project Category:** Applied Financial Data Analytics

**Academic Context:** MBA – Finance

---

⭐ *Turning India's digital payment data into meaningful financial intelligence.*
