# Customer Churn Analysis

**Who is leaving, and what should the business look at first?**

An end-to-end exploratory analysis that merges customer, subscription, and support data from a SQLite database, cleans and engineers features with pandas, and surfaces the segments where churn concentrates.

> **Heads-up:** this is a 21-customer sample. The findings show *where to investigate*, not proven causes, and they should not be generalized without more data.

---

## Headline findings

| Finding | Evidence |
|---|---|
| **Overall churn is 28.6%** | 6 of 21 customers cancelled |
| **Contract type is the sharpest divide** | Monthly: **55.6%** (5 of 9) vs Annual: **8.3%** (1 of 12) |
| **Basic plan churns most** | Basic: **60%** (3 of 5) vs Standard 22% vs Premium 14% |
| **Monthly + Basic is the riskiest combination** | 3 of 4 Monthly-Basic customers churned |
| **Acquisition channel stands out** | Referral: 5 of 6 churned; Organic: 0 of 9 |
| **Every churned customer had a support complaint** | 6 of 7 customers with a complaint churned; 0 of 14 without one did |
| **Churned customers pay less and are worth less** | Avg. monthly charge 12.3 vs 21.5; avg. CLTV 341 vs 1,017 |

**Why customers said they left:** switched to competitor (2), too expensive (1), not enough content (1), poor streaming quality (1), forgot to cancel trial (1).

> **Note on support data:** only 7 of 21 customers have a complaint record, and 6 of those 7 churned. All 4 customers with an escalation churned. With so few records, treat this as a strong lead, not a conclusion.

---

## Business question

Which customer segments show higher churn, and what should the business investigate?

## Recommended actions

1. **Fix the monthly-contract experience.** Review onboarding, pricing, and service issues for monthly customers. Test renewal reminders and an easy path to a longer-term plan.
2. **Review the Basic plan.** Look for feature gaps, pricing concerns, or support problems. Two of the three churned Basic customers cited content or switching to a competitor.
3. **Audit referral-acquired customers.** Five of six churned. Check whether expectations set at referral match the product, or whether the referral incentive attracts short-term users.
4. **Act on complaints early.** Escalated complaints were followed by cancellation in every case. Faster resolution and proactive follow-up are worth testing.
5. **Validate at scale.** Repeat this analysis on a larger, representative dataset and compare churn over time before making major decisions.
6. **Track results.** Monitor churn by contract, plan, and channel after any retention change.

---

## How it works

```
data_raw/ (SQLite: customers, subscriptions, support)
        │
        ▼
01_data_cleaning_and_analysis.ipynb   → join tables, clean, engineer features, calculate churn
        │
        ▼
Processed_data/processed/             → churn_analysis.csv + cleaned SQLite DB
        │
        ├──▶ 02_data_visualization.ipynb     → visual exploration
        └──▶ Final_Data_Insights/Data_Insights.ipynb → final insights
```

1. Clean and combine customer, subscription, and support data.
2. Calculate churn and retention rates.
3. Compare churn across contract, plan, subscription channel, and state.
4. Review cancellation reasons, monthly charges, tenure, complaints, and escalations.
5. Summarize insights and recommend follow-up actions.

## Repository structure

```
├── data_raw/                              Raw SQLite database and exported CSV
├── notebooks/
│   ├── 01_data_cleaning_and_analysis.ipynb
│   └── 02_data_visualization.ipynb
├── Final_Data_Insights/
│   └── Data_Insights.ipynb                Final churn insights
└── Processed_data/processed/              Analysis-ready CSV and SQLite
