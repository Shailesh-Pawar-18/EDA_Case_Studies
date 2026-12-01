# Netflix Content Analysis

> **The library is 69% movies, was built mostly after 2016, is full of recent releases, and has international content as its largest genre.**

![chart](images/02_added_per_year.png)

## Business question
A content strategy team wants to understand what the Netflix catalog is made of (movies vs TV shows, countries, genres, ratings) and how it changed over time.

## Key insights
1. Movies dominate. Of 7,770 clean titles, 5,372 are movies (69.1%) and 2,398 are TV shows (30.9%).
2. The catalog was built very quickly. Titles added per year rose from 88.0 in 2015 to 2,153.0 in 2019 (the peak). Only 1.9% of titles were added before 2016. Additions fell 6.7% in 2020 (2021 is only a partial year in this data).
3. The library is fresh. 70% of titles were released in 2015 or later, the median gap between release and arriving on Netflix is 1 year, and 64% arrive within two years of release.
4. A few countries dominate. By first-listed country, the United States accounts for 39.6% of titles, India 13.2% and the United Kingdom about 7.9%; the top three together are 61%.
5. International content is the biggest genre. International Movies (2,437) and Dramas (2,105) lead the movie side; International TV Shows (1,197) and TV Dramas lead TV. (A title can carry several genres.)

The full list of insights, recommendations and limitations is in the notebook and in [`Netflix_Content_Case_Study.pdf`](./Netflix_Content_Case_Study.pdf).

![chart](images/05_genres.png)

## Files
| File | What it is |
|---|---|
| `notebook.ipynb` | The analysis with outputs (cleaning, charts, insights) |
| `Netflix_Content_Case_Study.pdf` | The case study document |
| `data/` | The dataset used |
| `images/` | Charts saved from the notebook |

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

## Data source
Netflix Movies and TV Shows (TidyTuesday 2021-04-20, originally from Kaggle)

## Tools
Python (pandas, Matplotlib, Seaborn) in a Jupyter Notebook.
