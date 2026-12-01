# Telecom Customer Churn Analysis

> **Month-to-month fiber customers without tech support churn at 58% (against 16% for everyone else) and make up 55% of all churn.**

![chart](images/02_churn_by_InternetService.png)

## Business question
A telecom provider loses about one in four customers. The business wants to know who is most likely to leave and which patterns it can act on through contracts, services and billing.

## Key insights
1. Overall churn is 26.5% (1,869 of 7,043 customers) — roughly 1 in 4 customers leaves.
2. Contract type is the strongest lever. Month-to-month customers churn at 42.7%, versus 11.3% on one-year and only 2.8% on two-year contracts.
3. Fiber optic customers churn twice as much as DSL. 41.9% vs 19.0% (customers with no internet: 7.4%). This points to a price, quality or competition problem in the fiber product.
4. Electronic-check payers are the most likely to leave (45.3%), against about 15-19% for every other payment method.
5. The first year is the danger zone. Customers in their first 12 months churn at 47.4% versus 9.5% after four years. The median tenure of churners is 10 months versus 38 for loyal customers.

The full list of insights, recommendations and limitations is in the notebook and in [`Customer_Churn_Case_Study.pdf`](./Customer_Churn_Case_Study.pdf).

![chart](images/03_churn_by_tenure.png)

## Files
| File | What it is |
|---|---|
| `notebook.ipynb` | The analysis with outputs (cleaning, charts, insights) |
| `Customer_Churn_Case_Study.pdf` | The case study document |
| `data/` | The dataset used |
| `images/` | Charts saved from the notebook |

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

## Data source
IBM Telco Customer Churn (GitHub: IBM/telco-customer-churn-on-icp4d)

## Tools
Python (pandas, Matplotlib, Seaborn) in a Jupyter Notebook.
