# Megaline — Which Phone Plan Brings In More Revenue?

Statistical analysis for a telecom company, Megaline, comparing its two prepaid plans (**Surf** and **Ultimate**) to help decide where to spend the advertising budget.

## What I did
- Cleaned 5 tables (users, calls, messages, internet, plans): converted dates and added a `month` column
- Combined calls, texts and internet use into one record per user per month
- Calculated each user's monthly bill using the plan rules (call minutes rounded up, data rounded up to whole GB, overage charges)
- Compared calling, messaging, internet use and revenue between plans with descriptive statistics, histograms and box plots
- Tested two hypotheses with Welch's t-test (α = 0.05)

## Key findings
- Users on both plans **call about the same amount** (≈ 413 min/month on Surf vs ≈ 411 on Ultimate).
- **Ultimate users bring in more revenue on average**, mostly because of the higher monthly fee. Surf revenue varies more because it depends on overage charges.
- **Hypothesis 1:** average revenue differs between Surf and Ultimate. p ≈ 8.3e-14, so **reject H₀**.
- **Hypothesis 2:** average revenue in the NY-NJ area differs from other regions. p ≈ 0.004, so **reject H₀**.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
The notebook expects the data at `/datasets/` (megaline_users.csv, megaline_calls.csv, megaline_messages.csv, megaline_internet.csv, megaline_plans.csv). The data belongs to TripleTen, so it isn't included here.

## Tools
Python, pandas, NumPy, matplotlib, seaborn, SciPy (statistical tests), Jupyter Notebook

## Files
- `requirements.txt`: Python packages needed
- `notebook.ipynb`: the full analysis

---
*Completed as part of the TripleTen bootcamp. The dataset was provided by TripleTen and is not included in this repository.*
