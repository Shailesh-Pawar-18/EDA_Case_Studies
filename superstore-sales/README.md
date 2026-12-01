# Superstore Sales Analysis

> **Furniture and heavy discounting are the profit leaks. Discounts above 20% are only about 14% of order lines but cause 89% of all losses.**

![chart](images/03_category_margin.png)

## Business question
A US retailer sells furniture, office supplies and technology. Sales are growing, but management wants to know which categories, regions and discount levels create profit and which destroy it, so they can protect margin while growing.

## Key insights
1. Healthy overall, growing fast. Sales of $2.30M and profit of $286K give a 12.5% margin. Sales grew 29% in 2017 and 20% in 2018 while margin stayed near 13%.
2. Furniture sells but barely earns. It has $742K in sales but only a 2.5% margin, against 17.0% for Office Supplies and 17.4% for Technology.
3. Three sub-categories lose money: Tables (-$17.7K, margin -8.6%), Bookcases (-$3.5K) and Supplies (-$1.2K).
4. Discounts above 20% are the biggest profit leak. Margin is 29.5% with no discount and 11.9% at 1-20%, but -15.3% at 21-40% and -77.4% above 40%. Those deep discounts are only 14% of order lines but cause 89% of all losses.
5. The loss-making states are discount-heavy. Texas, Ohio and Pennsylvania lose the most (-$25.7K, -$17.0K, -$15.6K). The five worst states give an average discount of 35% versus 8% elsewhere. This is an association, not proof of cause.

The full list of insights, recommendations and limitations is in the notebook and in [`Superstore_Sales_Case_Study.pdf`](./Superstore_Sales_Case_Study.pdf).

![chart](images/05_discount.png)

## Files
| File | What it is |
|---|---|
| `notebook.ipynb` | The analysis with outputs (cleaning, charts, insights) |
| `Superstore_Sales_Case_Study.pdf` | The case study document |
| `data/` | The dataset used |
| `images/` | Charts saved from the notebook |

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

## Data source
Sample Superstore (GitHub: leonism/sample-superstore)

## Tools
Python (pandas, Matplotlib, Seaborn) in a Jupyter Notebook.
