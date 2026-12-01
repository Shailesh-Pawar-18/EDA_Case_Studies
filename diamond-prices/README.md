# Diamond Price Analysis

> **Size (carat) drives price the most, and there is a price jump at 1 carat. At the same size, clarity then matters most. Plain averages by cut and colour are misleading because bigger diamonds are often a lower grade.**

![chart](images/02_price_vs_carat.png)

## Business question
A jewellery retailer wants to know what drives the price of a diamond (size, cut, colour or clarity), so it can price stock fairly and advise customers.

## Key insights
1. The raw data had problems. I removed 146 duplicate rows, 20 diamonds with a size of 0 mm and 3 with impossible sizes (above 20 mm). 53,772 diamonds remain.
2. Prices are skewed. The average price is $3,931 but the median is only $2,401, because a few very expensive diamonds pull the average up.
3. Carat (size) is the biggest driver of price. The correlation between carat and price is 0.92, while depth (-0.01) and table (0.13) hardly matter. Median price rises from $788 (up to 0.5 carat) to $5,852 (1 to 1.5 carat) and $15,392 (over 2 carat).
4. There is a jump at exactly 1 carat. The median price of 0.90 to 0.99 carat diamonds is $3,922, but $5,131 for 1.00 to 1.09 carat, about 31% more for a tiny difference in size.
5. Average price by grade is misleading. The "Ideal" cut has the lowest average price ($3,462) and "Fair" is higher ($4,341), because Ideal diamonds are smaller (0.70 carat on average against 1.04 for Fair). The same happens with colour: the lowest colour (J) averages $5,326 and the best (D) only $3,173.

The full list of insights, recommendations and limitations is in the notebook and in [`Diamond_Prices_Case_Study.pdf`](./Diamond_Prices_Case_Study.pdf).

![chart](images/05_price_by_cut.png)

## Files
| File | What it is |
|---|---|
| `notebook.ipynb` | The analysis with outputs (cleaning, charts, insights) |
| `Diamond_Prices_Case_Study.pdf` | The case study document |
| `data/` | The dataset used |
| `images/` | Charts saved from the notebook |

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

## Data source
Diamonds (seaborn-data repository on GitHub, originally from ggplot2)

## Tools
Python (pandas, Matplotlib, Seaborn) in a Jupyter Notebook.
