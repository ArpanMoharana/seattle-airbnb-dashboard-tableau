# Seattle Airbnb Market Analysis — Tableau Dashboard

[View the live dashboard on Tableau Public](https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1)

![Seattle Airbnb Tableau dashboard preview](dashboard-preview.png)

## Project Overview

An interactive Tableau analysis of Seattle Airbnb listing prices, bedroom counts, and weekly revenue in 2016.

## Dashboard Visualizations

1. **Price per Zipcode (Map):** Color-coded Seattle zip code map showing average nightly rates.
2. **Price by Zipcode (Bar Chart):** Average nightly rates across 27 Seattle zip codes, sorted from highest to lowest.
3. **Avg Price per Bedroom:** Average nightly rate from 1 to 7 bedrooms; listings with null or 0 bedrooms are excluded.
4. **Competition per Bedroom Number:** Distinct listing counts (`CNTD(Id)`) by bedroom count.
5. **Revenue for Year (2016):** Weekly revenue trend line based on cleaned calendar prices.

## Data and Preparation

The project uses the [Seattle Airbnb Open Data (2016) dataset on Kaggle](https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset). Only `listings.csv` and `calendar.csv` were used. The raw CSV files are not included in this repository because of file size limits. `reviews.csv` was excluded to stay under Tableau Public's 15-million-row limit.

In Tableau, `listings.csv` and `calendar.csv` are related using `Id = Listing Id`. The workbook locale is set to English (United States) so Seattle zip codes render correctly on the map.

Currency strings containing `$` and `,` were cleaned with these calculated fields:

```text
Price Clean:
FLOAT(REPLACE(REPLACE([Price], "$", ""), ",", ""))

Calendar Price Clean:
FLOAT(REPLACE(REPLACE([Price (Calendar.Csv)], "$", ""), ",", ""))
```

## Author

**Arpan Kumar Moharana**

- [Portfolio](https://arpanmoharana.github.io/)
- [LinkedIn](https://www.linkedin.com/in/arpan-kumar-moharana/)
