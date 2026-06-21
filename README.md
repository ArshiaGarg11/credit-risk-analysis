# Customer Credit Scoring & Default Prediction

## Project Overview
Built a machine learning pipeline to predict loan default risk using 150,000 real borrower records. 
Segmented applicants into 3 risk tiers (Low/Medium/High) to support data-driven lending decisions 
and portfolio risk management.

## Key Results
- Decision Tree model achieved **ROC-AUC of 0.84**
- High Risk borrowers defaulted at **31.8%** vs **1.6%** for Low Risk borrowers
- Identified that even **1 instance of 90-days-late payment** predicts 33% default probability
- Segmented 30,000 test applicants — 66% classified as Low Risk (safely approvable)

## Tools & Technologies
- **Python** — pandas, numpy, scikit-learn, matplotlib, seaborn
- **Power BI** — interactive risk dashboard
- **Dataset** — Give Me Some Credit (Kaggle, 150,000 records)

## Dashboard
![Power BI Dashboard](powerbi_dashboard.png)

## Exploratory Data Analysis

### Default Rate by Age
![Default Rate by Age](default_rate_by_age.png)
> Borrowers aged 20-35 default at nearly double the average rate (13% vs 6.68%)

### Default Rate by Debt Ratio
![Default Rate by Debt Ratio](default_rate_by_debt.png)
> Debt ratio above 1.0 correlates with 16%+ default rate — more than double the average

### Default Rate by Late Payments
![Default Rate by Late Payments](default_rate_by_late_payments.png)
> Even 1 instance of 90-days-late payment jumps default probability to 33%

## Risk Scorecard
| Risk Tier | Applicants | Default Rate |
|-----------|------------|--------------|
| Low Risk  | 19,759 (66%) | 1.6% |
| Medium Risk | 6,771 (23%) | 8.0% |
| High Risk | 3,470 (11%) | 31.8% |

## Project Structure
- `analysis.ipynb` — Full pipeline: data cleaning, EDA, model building, risk scorecard
- `risk_scorecard_results.csv` — Model predictions with risk tier assignments
- `scorecard_summary_clean.csv` — Summarized default rates by risk tier
- `CostumerCreditRisk_Dashboard.pbix` — Power BI dashboard file

## Business Recommendation
A lending institution using this model can:
1. **Auto-approve** Low Risk applicants (66% of pool) with minimal review
2. **Apply additional scrutiny** to Medium Risk applicants — consider higher interest rates
3. **Reject or require collateral** for High Risk applicants to reduce default exposure
