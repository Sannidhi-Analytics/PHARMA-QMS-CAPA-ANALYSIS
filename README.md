# Pharma QMS CAPA Analysis

An end-to-end data analytics project simulating a real-world Pharmaceutical 
Quality Management System. Analyzed 500 CAPA records to identify compliance 
risks, measure SLA performance, benchmark site quality, and predict overdue 
outcomes using machine learning.

---

## Problem Statement
In the pharmaceutical industry, unresolved or overdue CAPAs directly impact 
regulatory compliance, patient safety, and audit outcomes. This project 
simulates a real-world QMS environment with 500 CAPA records across 3 
manufacturing sites and 4 departments.

---

## Key Business Questions
- Which departments and root causes drive the most overdue CAPAs?
- Are CAPAs being closed within regulatory SLA thresholds?
- Which site has the weakest quality performance?
- Can we predict overdue risk before it happens?

---

## Analysis Breakdown
| Section | Description |
|---|---|
| KPI Dashboard | Total, Open, Overdue, Critical CAPAs + Avg Closure Days |
| Risk Scoring | Composite score from Severity, Status, Closure Time |
| Overdue Heatmap | Root Cause vs Department cross-analysis |
| SLA Compliance | Closure benchmarked against severity thresholds |
| Site Benchmarking | Closure speed, overdue rate, critical % per site |
| Trend Analysis | Monthly CAPA volume + 3-month rolling average |
| Predictive Model | Logistic regression to flag overdue risk |
| Feature Importance | Top predictors of overdue CAPA outcomes |

---

## Key Findings
- Severity_Major is the strongest predictor of overdue CAPAs
- Warehouse department shows the highest overdue risk
- Documentation and Process deviations increase overdue likelihood
- Training gaps and SOP issues are the dominant root causes
- Critical CAPAs get prioritized and closed faster despite higher complexity

---

## Tools & Technologies
![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Scikit-learn](https://img.shields.io/badge/ScikitLearn-ML-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-lightblue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)

---

## Domain
Pharmaceutical Quality Management | GxP Compliance | CAPA Management | 
Regulatory Analytics

---

## Files
| File | Description |
|---|---|
| `Pharma_QMS_CAPA_Analysis.ipynb` | Full analysis notebook |
| `pharma_qms_dataset.csv` | Synthetic QMS dataset (500 rows) |
| `README.md` | Project documentation |
