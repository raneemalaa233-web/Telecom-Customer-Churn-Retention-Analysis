# 📊 Telecom Customer Churn Prediction & Equipment Upgrade Proposal

An end-to-end **Data Science, Machine Learning & Business Analytics** project analyzing subscriber behavior, usage momentum, and handset lifecycle data to reduce voluntary churn and maximize net retention margin for a telecom operator (**Company A**).

---

## 🎯 Business Problem & Strategic Objective
- **Commercial Challenge:** In a competitive, high-penetration telecom market, voluntary subscriber churn (~49.56%) puts recurring revenue at risk, while blanket retention discounts dilute **Average Revenue Per User (ARPU)** by subsidizing customers who would stay organically.
- **Analytical Goal:** Build a reproducible churn-scoring pipeline to rank subscribers by near-term attrition risk, isolate the **top 20% highest-risk cohort**, and evaluate a targeted **Handset Upgrade & Plan Right-Sizing** program.

---

## 🛠️ Tech Stack & End-to-End Pipeline
- **Tools & Libraries:** `Python`, `Pandas`, `NumPy`, `Scikit-Learn`, `XGBoost`, `Matplotlib`, `Seaborn`
- **1. Data Integration:** Joined `Client.csv` (100,000 rows × 50 columns) and `Record.csv` (100,000 rows × 51 columns) on `Customer_ID` into a unified **100,000 × 100** analytical dataset.
- **2. Data Quality & Leakage Control:** Audited missingness across demographic and behavioral fields, excluded non-predictive identifiers, and applied median/mode imputation and encoding strictly inside the training fold using a `scikit-learn` pipeline.
- **3. Domain Feature Engineering:** Engineered behavioral friction ratios capturing upgrade fatigue and usage shifts:
  - `eqp_to_tenure_ratio` (`eqpdays / (months × 30 + 1)`) — handset age relative to subscriber tenure.
  - `overage_rev_share` (`ovrrev_Mean / (|rev_Mean| + 1)`) — out-of-bundle bill shock relative to spend.
  - `failed_call_rate` (`drop_blk_Mean / (attempt_Mean + 1)`) — normalized dropped/blocked call friction.
  - `recent_vs_6m_mou_ratio` (`(avg3mou + 1) / (avg6mou + 1)`) — recent 3-month minute momentum vs. 6-month baseline.
- **4. Modeling & Validation:** Benchmarked a regularized **Logistic Regression** baseline against an **XGBoost Classifier** on a stratified 70/30 train-test split (**30,000** test subscribers).
- ![XGBoost Confusion Matrix and Top Features](IMG_20261130_161006_726.jpg)
- 

---

## 📈 Key Exploratory & Modeling Findings
- **Equipment Age Is a Primary Signal:** Churned subscribers hold older handsets on average (**421 days** vs. **363 days** for retained users), with churn exceeding **55%** in the highest equipment-age quartiles.
- **Usage Momentum Drops Earlier:** Churned subscribers show a steeper median decline in monthly minutes (`change_mou` of **-10.0%** vs. **-3.0%**).
- **XGBoost Performance:** Achieved **~0.696 ROC-AUC**, **64.02% holdout accuracy**, and **0.6403 Macro F1**, outperforming the linear baseline and highlighting `eqpdays`, `months`, and `refurb_new_N` among top churn drivers.
![Equipment Age and Churn EDA](IMG_20261130_161007_088.jpg)

---

## 🖼️ Key Visualizations & Visual Artifacts
All full-resolution charts and diagnostics are saved inside `RaneemAlaa-v3.ipynb` and summarized in the presentation deck (`Raneem Alaa — Company A Business Proposal Presentation.pdf`):

| Visual / Output | Focus Area | Key Takeaway |
| :--- | :--- | :--- |
| **Target Distribution (`churn`)** | Class balance across 100K users | Nearly balanced split: ~50.44% stayed (`0`) vs. ~49.56% churned (`1`). |
| **Top 20 Missingness Chart** | Data completeness audit | Demographic/household columns show higher missingness (up to ~49%) than core usage fields. |
| **Equipment Age, Tenure & Quartile Churn** | Multi-panel EDA | Churn rises with handset age (`eqpdays` mean 421d vs. 363d) and surpasses 55% in upper quartiles. |
| **XGBoost Confusion Matrix & Top 15 Features** | Model evaluation & drivers | Captures 9,669 true churners on the test set; ranks `eqpdays` and `months` at the top. |

---

## 💡 Business Proposal & Quantified Financial Impact
- **Precision Targeting (Top 20% Risk Cohort — 20,000 users per 100K base):**
  1. **Subsidized Handset Upgrade:** 0%-interest installment plans or upgrade vouchers for high-risk subscribers with aging devices (`eqpdays > 420`) tied to renewal commitments.
  2. **Plan Right-Sizing & Bonus Bundle:** Proactive flex/data bundle adjustments and short-term bonus allowances for users experiencing usage drops or overage bill shock.
- **6-Month ROI Simulation (per 100,000 subscribers):** Targeting 20,000 high-risk subscribers at a **$15/user** incentive cost (**$300,000** total budget) with a conservative **15%** retention lift retains **~2,130** subscribers and generates **+$319,830 net financial gain (+106.6% ROI)**.

---

## ⚠️ Limitations, Rollout Plan & Next Steps
- **Controlled A/B Pilot:** Validate incremental lift using a randomized treatment vs. holdout control group before full-scale commercial rollout.
- **Churn Distinction & Drift Monitoring:** Separate voluntary churn from credit/billing disconnections, and retrain periodically as usage and tariff patterns evolve.

---

## 📂 Repository Contents
- `RaneemAlaa-v3.ipynb` — Complete Python notebook covering data merging, EDA, feature engineering, modeling, evaluation, and financial simulation.
- `Raneem Alaa — Company A Business Proposal Presentation.pdf` — Slide deck presenting the analytical findings, commercial proposal, and ROI simulation.

---

**Author:** Raneem Alaa | GCI World 2026 Final Project
