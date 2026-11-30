# 📊 Telecom Customer Churn Prediction & Equipment Upgrade Proposal

An end-to-end Data Science & Business Analytics project analyzing subscriber behavior and equipment lifecycle to reduce voluntary churn and maximize net retention margin for a telecom operator (**Company A**).

---

## 🎯 Business Objective
- **Challenge:** High voluntary churn (~49.56%) puts recurring revenue at risk, while blanket retention discounts dilute Average Revenue Per User (ARPU).
- **Goal:** Build a predictive churn scoring pipeline to identify the **top 20% highest-risk subscribers** and evaluate a targeted **Equipment Upgrade & Plan Right-Sizing** proposal.

---

## 🛠️ Tech Stack & Methodology
- **Language & Libraries:** Python, Pandas, NumPy, Scikit-Learn, XGBoost, Matplotlib, Seaborn
- **Data Integration:** Merged `Client.csv` (100,000 × 50) and `Record.csv` (100,000 × 51) via `Customer_ID` into a unified **100,000 × 100** dataset.
- **Feature Engineering:** Created behavioral friction indicators including equipment-to-tenure ratio, overage revenue share, failed call rate, and recent usage momentum (`avg3mou` vs. `avg6mou`).
- **Modeling:** Compared a regularized **Logistic Regression** baseline against an **XGBoost Classifier** on a stratified 70/30 train-test split (`30,000` holdout subscribers).

---

## 📈 Key Findings & Model Results
- **Equipment Age Drives Churn:** Churned subscribers hold noticeably older devices on average (**421 days** vs. **363 days** for retained users), with churn exceeding **55%** in the highest equipment-age quartiles.
- **Usage Momentum:** Churned subscribers experience a steeper median decline in monthly minutes (`change_mou` of **-10.0%** vs. **-3.0%**).
- **Model Performance (`XGBClassifier`):** Achieved **~0.696 ROC-AUC** and **64.02% holdout accuracy** (`0.6403` Macro F1), outperforming the linear baseline and identifying `eqpdays`, `months`, and `refurb_new_N` as top churn drivers.

---

## 💡 Business Proposal & Quantified Financial Impact
- **Two-Pillar Precision Strategy (Top 20% Risk Cohort):**
  1. **Subsidized Handset Upgrade:** 0%-interest installment plans or upgrade vouchers for high-risk subscribers with ageing devices (`eqpdays > 420`).
  2. **Plan Right-Sizing & Bonus Bundle:** Proactive flex/data bundle adjustments for subscribers experiencing usage drops or overage bill shock.
- **Simulated 6-Month Impact (per 100K users):** Targeting 20,000 high-risk users at $15/user cost ($300K budget) with a conservative 15% retention lift retains ~2,130 subscribers and generates **+$319,830 net financial gain (+106.6% ROI)**.

---

## 📂 Repository Contents
- `RaneemAlaa-v3.ipynb` — Complete Python notebook covering data merging, EDA, feature engineering, model training, diagnostics, and ROI simulation.
- `Raneem Alaa — Company A Business Proposal Presentation.pdf` — Executive business proposal slide deck summarizing analytical insights and rollout roadmap.

---

**Author:** Raneem Alaa | GCI World 2026 Final Project
