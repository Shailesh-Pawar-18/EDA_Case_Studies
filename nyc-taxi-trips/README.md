# NYC Taxi Trips Analysis

> **Demand peaks from 5 pm to 9 pm and is concentrated in Manhattan. Distance almost fully explains the fare. Cash tips are not recorded, so tip analysis must use card trips only.**

![chart](images/02_trips_by_weekday.png)

## Business question
A taxi company wants to know when and where people ride, how fares work and what affects tips, so it can place taxis better and understand revenue.

## Key insights
1. The data needed cleaning. I removed 51 trips with a distance of 0 and 1 trip from 28 February. 44 trips had no payment type (labelled "Unknown"). 6,381 trips remain.
2. Demand peaks in the evening. The busiest hour is 18:00 with 416 trips. The four hours from 17:00 to 20:59 hold 25% of all trips. The quietest hour is 5:00 with only 51 trips.
3. Raw weekday counts are misleading. Friday has the most trips in total (1,104) only because March 2019 had five Fridays. Per day, Wednesday is the busiest (240 trips a day), and Sunday and Monday are the quietest (173 and 176).
4. Manhattan dominates. 82% of pickups are in Manhattan. The busiest pickup zones are Midtown Center (229), Upper East Side South (211) and Penn Station/Madison Sq West (210).
5. Distance almost fully explains the fare. The average trip is 3.0 miles and 14 minutes and costs $13.03. The correlation between distance and fare is 0.95, with a median of $5.42 per mile.

The full list of insights, recommendations and limitations is in the notebook and in [`NYC_Taxi_Trips_Case_Study.pdf`](./NYC_Taxi_Trips_Case_Study.pdf).

![chart](images/04_fare_vs_distance.png)

## Files
| File | What it is |
|---|---|
| `notebook.ipynb` | The analysis with outputs (cleaning, charts, insights) |
| `NYC_Taxi_Trips_Case_Study.pdf` | The case study document |
| `data/` | The dataset used |
| `images/` | Charts saved from the notebook |

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

## Data source
NYC taxi trips, March 2019 (seaborn-data repository on GitHub, from NYC TLC trip data)

## Tools
Python (pandas, Matplotlib, Seaborn) in a Jupyter Notebook.
