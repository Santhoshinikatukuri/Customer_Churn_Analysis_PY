# Customer Churn Analysis: Identifying At-Risk Telecom Customers

**Tools:** Python, pandas, seaborn, SciPy, scikit-learn, Jupyter

> Replace every [bracket] with your own results from the notebook. Delete this line when done.

## Business Problem
A telecom company is losing customers. Which customers are leaving, why, and where should the retention team focus first?

## Dataset
IBM Telco Customer Churn sample: 7,043 customers, 21 columns (contract, services, tenure, charges, payment method, churn flag).

## Approach
1. **Cleaning:** converted `TotalCharges` from text to numeric; [11] blank rows were new customers with tenure 0, so I [filled them with 0]. Checked for duplicates and missing values.
2. **EDA:** churn rate by contract, internet service, payment method, tenure group and charge band.
3. **Statistical tests:** chi-square with Cramér's V for categorical drivers; Welch t-test and Mann-Whitney for tenure and charges; Wilson confidence interval for the churn rate.
4. **Modeling:** logistic regression and random forest in a scikit-learn pipeline, stratified split, class weighting, 5-fold cross-validation, threshold tuning.
5. **Recommendations:** actions tied to the findings below.

## Key Findings
- Overall churn rate: **[X]%** (95% CI [X]% to [X]%).
- **Contract:** month-to-month customers churn at [X]%, versus [X]% on two-year contracts.
- **Tenure:** customers in their first 12 months churn at [X]%, versus [X]% after 4 years.
- **Services:** [fiber optic / no tech support / no online security] customers churn at [X]%.
- **Payment:** [electronic check] users churn at [X]%.
- **Highest-risk segment** (month-to-month + fiber optic + tenure ≤ 12 months): [X]% of customers, [X]% churn rate.
- Strongest drivers by Cramér's V: [feature 1], [feature 2], [feature 3]. [gender / other] showed [no / weak] relationship.

## Model Results
| Model | ROC-AUC (test) | ROC-AUC (5-fold CV) | Churn recall | Churn precision |
|---|---|---|---|---|
| Logistic Regression | [X] | [X] | [X] | [X] |
| Random Forest | [X] | [X] | [X] | [X] |

I chose **[model]** because [reason, e.g. similar performance and easier to explain].
Lowering the threshold from 0.5 to [0.3/0.4] raised recall from [X] to [X] and flagged [X] more customers, a trade-off the retention team can choose based on cost.

## Recommendations
1. **Contract incentives:** offer discounts or perks to move month-to-month customers onto 1-year plans, starting with the high-risk segment.
2. **First-year onboarding:** add proactive check-ins during months 1 to 12, when churn is highest.
3. **Service bundles:** promote [tech support / online security] to customers without them.
4. **Billing:** encourage a switch from [electronic check] to automatic payments.
5. **Targeting:** use the model's risk list to prioritize outreach rather than contacting everyone.

## Limitations
- One snapshot in time, with no dates, so no seasonality or trend.
- Results show association, not causation.
- No cost data, so the threshold is not optimized for real retention cost.

## Repository Structure
```
├── telco_churn_analysis.ipynb
├── data/            (dataset or download link)
├── images/          (charts used in this README)
└── README.md
```

## How to Run
```
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels jupyter
jupyter notebook telco_churn_analysis.ipynb
```

## Screenshots
![Churn by contract](images/churn_by_contract.png)
![Cramér's V drivers](images/cramers_v.png)
![ROC curves](images/roc_curves.png)
