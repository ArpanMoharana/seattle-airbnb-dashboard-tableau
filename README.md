<div align="center">

# Seattle Airbnb Market Analysis
### Interactive Tableau Public Dashboard

[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-Live%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle%20(2016)-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset)
[![Portfolio](https://img.shields.io/badge/Portfolio-arpanmoharana.github.io-181717?style=for-the-badge&logo=github&logoColor=white)](https://arpanmoharana.github.io/)

An end-to-end data visualization project analyzing **2016 Seattle Airbnb Open Data** to evaluate nightly pricing by zip code, bedroom-level profitability, market competition, and seasonal revenue trends.

</div>

---

## Dashboard Preview

<p align="center">
  <a href="https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1">
    <img src="dashboard-preview.png" alt="Seattle Airbnb Tableau Dashboard" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1">
    <strong>Open the Interactive Dashboard on Tableau Public →</strong>
  </a>
</p>

---

## Project Objective

Built around a real-world investment use case: **helping a prospective host decide where to buy, what property size to target, and when to list a home on Airbnb in Seattle** to maximize profit while understanding local competition.

---

## Dashboard Breakdown

| Visualization | Chart Type | What It Shows |
| :--- | :--- | :--- |
| **Price Per Zipcode** | Filled Map | Geographic view of Seattle zip codes color-coded to match the pricing bar chart, displaying average nightly rates. |
| **Price by Zipcode** | Bar Chart | Average nightly rates across all 27 Seattle zip codes, sorted from highest to lowest. |
| **Avg Price per Bedroom** | Bar Chart | Nightly rate progression across 1 to 7 bedrooms (excluding `Null` and `0`-bedroom listings). |
| **Competition per Bedroom** | Text Table | Distinct listing counts (`CNTD(Id)`) by bedroom count to highlight market saturation vs. opportunity. |
| **Revenue for Year (2016)** | Line Chart | Weekly revenue trend across 2016 using cleaned calendar pricing to pinpoint peak booking seasons. |

---

## Key Insights

- **Location drives pricing:** Higher-end zip codes command significantly higher nightly averages, with the map and bar chart highlighting clear geographic clusters.
- **More bedrooms = higher rate, lower competition:** Average nightly price climbs steadily up to 6-bedroom properties while distinct listing counts drop sharply beyond 1–2 bedrooms.
- **Seasonality matters:** Weekly revenue rises into the summer months and stays strong toward the end of the year, indicating clear peak periods for listing availability.

---

## Dataset

- **Source:** [Seattle Airbnb Open Data (2016) on Kaggle](https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset)
- **Tables Used:**
  - `listings.csv` — Property details, zip codes, bedrooms, listing IDs, and nightly prices.
  - `calendar.csv` — Daily availability and pricing across 2016.
- **Excluded Table:** `reviews.csv` was excluded to stay within **Tableau Public's 15-million-row limit** and because review text was not required for the final dashboard.
- **Note:** Raw CSV files are not stored in this repository due to GitHub file size limits. Download them directly from the Kaggle link above.

---

## Data Modeling & Cleaning Challenges

### 1. Table Relationship
Connected `listings.csv` and `calendar.csv` in Tableau using the key pair:

    listings.csv [Id] = calendar.csv [Listing Id]

### 2. Currency String Parsing (`$` and `,` → `Null`)
Raw price columns contained `$` symbols and commas, causing Tableau to return `Null` values when converted directly to numbers. Both fields were kept as **String** and cleaned using calculated fields:

- **Listings (`Price Clean`):** `FLOAT(REPLACE(REPLACE([Price], "$", ""), ",", ""))`
- **Calendar (`Calendar Price Clean`):** `FLOAT(REPLACE(REPLACE([Price (Calendar.Csv)], "$", ""), ",", ""))`

### 3. Map Rendering & Locale Fix
Seattle zip codes failed to render initially due to default locale mismatch. Fixed by setting:

    File → Workbook Locale... → English (United States)

and configuring `Map → Edit Locations...` to **United States** with `Zipcode` assigned the **ZIP Code/Postcode** geographic role.

### 4. Filtering & Data Quality
- Excluded `Null` and `0`-bedroom entries from bedroom pricing and competition charts so comparisons reflect valid rentable homes.
- Adjusted `Date` granularity to weekly intervals for the 2016 revenue trend line.

---

## Tools & Tech Stack

- **Tableau Public** — Data modeling, calculated fields, geographic mapping, interactive dashboarding
- **GitHub** — Documentation, version control, and portfolio hosting

---

## Author

**Arpan Kumar Moharana**  
B.Tech Computer Science in Artificial Intelligence and Data Science — MIT World Peace University

- **Portfolio:** [arpanmoharana.github.io](https://arpanmoharana.github.io/)
- **LinkedIn:** [linkedin.com/in/arpan-kumar-moharana](https://www.linkedin.com/in/arpan-kumar-moharana/)
- **Tableau Public:** [View Profile & Live Viz](https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1)
