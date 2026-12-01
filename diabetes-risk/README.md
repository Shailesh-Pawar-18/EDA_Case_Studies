# Diabetes Risk Analysis

> **Glucose and BMI separate patients best: 70% of patients with glucose 126+ and BMI 30+ have diabetes, against 3.2% for glucose under 100 and BMI under 30.**

![chart](images/03_glucose_groups.png)

## Business question
A screening programme wants to know which routine measurements are most linked to a positive diabetes result, so it can decide what to check first.

## Key insights
1. 34.9% of patients have diabetes (268 of 768), so the data is moderately imbalanced.
2. Glucose is the strongest signal. Correlation with the outcome is 0.49, and average glucose is 142 for patients with diabetes versus 111 without. The diabetes rate is 7.3% under 100, 28.0% at 100-125 and 59.3% at 126 and above.
3. BMI matters a lot. The rate is 6.5% for normal BMI, 24.4% for overweight and 45.6% for BMI 30 and above. 62% of this group is in the 30+ band.
4. Risk rises with age, then levels off. 21.6% at ages 21-30, 48.4% at 31-40 and 56.6% at 41-50.
5. More pregnancies, higher rate — 50.7% for 6 or more versus 20.2% for 1-2 — but the pattern is not a straight line and overlaps with age.

The full list of insights, recommendations and limitations is in the notebook and in [`Diabetes_Risk_Case_Study.pdf`](./Diabetes_Risk_Case_Study.pdf).

![chart](images/05_age_groups.png)

## Files
| File | What it is |
|---|---|
| `notebook.ipynb` | The analysis with outputs (cleaning, charts, insights) |
| `Diabetes_Risk_Case_Study.pdf` | The case study document |
| `data/` | The dataset used |
| `images/` | Charts saved from the notebook |

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

## Data source
Pima Indians Diabetes (UCI; public copy from jbrownlee/Datasets with a header row added)

## Tools
Python (pandas, Matplotlib, Seaborn) in a Jupyter Notebook.
