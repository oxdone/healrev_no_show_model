# 🏥 HealRev: Healthcare Revenue Recovery Analytics

> An end-to-end data science project identifying *$376M in healthcare revenue leakage* and building a production-ready ML system to recover *$2M+ annually* through predictive no-show intervention.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![SQLite](https://img.shields.io/badge/Database-SQLite-orange.svg)
![XGBoost](https://img.shields.io/badge/ML-XGBoost-red.svg)
![Pandas](https://img.shields.io/badge/Data-Pandas-150458.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

---

## 📊 Executive Summary

This end-to-end healthcare analytics project analyzes *1.25 million+ records* across three real-world datasets to identify revenue leakage opportunities and deploy a machine learning solution that delivers measurable financial impact.

| Metric | Value |
|--------|-------|
| 💰 *Total Revenue at Risk Identified* | $376,383,021 |
| 🎯 *ML Model Performance (AUC-ROC)* | 0.7471 |
| 🚀 *Recall (No-Shows Caught)* | 76.45% |
| 📈 *Annual Net Benefit Projection* | $683,705 |
| 💵 *3-Year Strategic Value* | $2,051,115 |
| ⚡ *Model ROI* | 1.83x |

---

## 📑 Table of Contents

- [Problem Statement](#-problem-statement)
- [Business Impact](#-business-impact)
- [Methodology](#-methodology)
- [Key Findings](#-key-findings)
- [Technical Stack](#-technical-stack)
- [Project Structure](#-project-structure)
- [How to Reproduce](#-how-to-reproduce)
- [Results & Model Performance](#-results--model-performance)
- [Future Enhancements](#-future-enhancements)
- [About the Author](#-about-the-author)

---

## 🎯 Problem Statement

Hospitals and healthcare providers lose *5-10% of net patient revenue annually* due to:

- *Claim denials and underpayments* from insurance providers
- *Patient no-shows* and appointment cancellations
- *Uncollected patient balances* and self-pay gaps
- *Medicare reimbursement variability* across diagnosis codes

These revenue leakage points cumulatively cost the US healthcare system *$150+ billion annually*. This project quantifies the problem and delivers a data-driven solution to recover lost revenue.

---

## 💰 Business Impact

### Revenue Leakage Identified (Three Pillars)

| Pillar | Source | Revenue at Risk |
|--------|--------|-----------------|
| *Patient Financial Responsibility* | Synthea Synthetic Data | Patient liability across encounters |
| *Appointment No-Shows* | Kaggle Brazilian Healthcare | $4,463,800 annual loss |
| *Medicare Reimbursement Gaps* | CMS DE-SynPUF | $180,416,152 patient liability |

### Recovery Potential

- *Conservative (10% improvement)*: $37,638,302
- *Moderate (25% improvement)*: $94,095,755
- *Aggressive (50% improvement)*: $188,191,510

### ML Solution Impact (No-Show Prediction Model)

- *Net Benefit (Test Set)*: $136,741
- *Annualized Net Benefit*: $683,705
- *3-Year Strategic Value*: $2,051,115
- *ROI*: 1.83x return on intervention investment

---

## 🔬 Methodology

The project follows a structured *5-phase analytics workflow*:

### Phase 1: Data Engineering
- Designed normalized SQLite schema for 8 tables
- Loaded and validated 1.25M+ records from 3 datasets
- Created indexes for query performance optimization

### Phase 2: Data Quality & Profiling
- Comprehensive null analysis and data type validation
- Statistical profiling of all numerical and categorical features
- Identification and remediation of data anomalies

### Phase 3: Revenue Leakage Analysis
- *Pillar 1*: Patient financial responsibility (Synthea)
- *Pillar 2*: No-show revenue loss analysis (Kaggle)
- *Pillar 3*: Medicare reimbursement gaps (CMS DE-SynPUF)
- Master executive dashboard consolidating all findings

### Phase 4: Predictive Modeling
- Feature engineering: 14 raw features → 34 engineered features
- Models trained: Logistic Regression, Random Forest, XGBoost
- Class imbalance handled via SMOTE oversampling
- Hyperparameter tuning and threshold optimization

### Phase 5: Business Deployment
- Risk-tier patient segmentation (High/Medium/Low/Minimal)
- Tier-specific intervention strategies with ROI calculations
- Deployment-ready scoring function
- Actionable patient intervention lists

---

## 🎯 Key Findings

### Top Revenue Leakage Drivers

1. *Medicare Patient Liability*: Patients bear 16.24% of total Medicare-related costs ($180M)
2. *Lead Time Effect*: Appointments booked 15-30 days out have highest no-show risk
3. *Top DRG (939)*: Generated $7M+ in Medicare payments — high concentration risk
4. *Diabetes*: Most costly chronic condition driver in patient population
5. *Geographic Variance*: SANTOS DUMONT neighborhood shows 28.92% no-show rate

### Model Predictive Features

The XGBoost model identified these top predictors:
- *Lead time categories* (booking distance) — strongest signal
- *Prior no-show history* — patient behavior pattern
- *Neighborhood risk score* — geographic effects
- *SMS received* — counter-intuitive confounder (correlates with high-risk bookings)
- *Age group* — demographic risk profile

---

## 🛠️ Technical Stack

### Languages & Frameworks
- *Python 3.10+* — Core analytics language
- *SQL (SQLite)* — Data warehouse queries

### Key Libraries
- *Data Manipulation*: Pandas, NumPy
- *Visualization*: Matplotlib, Seaborn
- *Machine Learning*: Scikit-learn, XGBoost
- *Imbalanced Data*: Imbalanced-learn (SMOTE)
- *Database*: SQLite3, SQLAlchemy

### Tools
- *Jupyter Notebook* — Development environment
- *DB Browser for SQLite* — Database exploration
- *Git/GitHub* — Version control

----
## 📁 Project Structure
