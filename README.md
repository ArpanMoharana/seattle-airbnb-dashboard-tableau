
<div align="center">

# 🏠 Seattle Airbnb Market Analysis
### Interactive Tableau Public Dashboard

[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-Live%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle%202016-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arpan-kumar-moharana/)
[![Portfolio](https://img.shields.io/badge/Portfolio-arpanmoharana.github.io-181717?style=for-the-badge&logo=github&logoColor=white)](https://arpanmoharana.github.io/)

An end-to-end data visualization project using **2016 Seattle Airbnb Open Data** to check nightly prices by zip code, bedroom pricing, competition, and yearly revenue trends.

</div>

<br>

## 📊 Dashboard Preview

<p align="center">
  <a href="https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1" target="_blank">
    <img src="dashboard-preview.png" alt="Seattle Airbnb Tableau Dashboard" width="100%" style="border-radius: 8px;" />
  </a>
</p>

<p align="center">
  👉 <a href="https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1"><strong>Click here to open the live dashboard on Tableau Public</strong></a>
</p>

---

## 🎯 Project Goal

Built around a simple business question: **where should someone buy a home in Seattle, how many bedrooms make the most sense, and when is the best time to list it on Airbnb** to earn more while watching competition.

---

## 🧩 What's Inside the Dashboard

| Chart | Type | What It Shows |
| :--- | :--- | :--- |
| **Price Per Zipcode** | Filled Map | Seattle zip codes shaded in matching colors with average nightly prices. |
| **Price by Zipcode** | Bar Chart | Average nightly prices across all 27 Seattle zip codes, sorted high to low. |
| **Avg Price per Bedroom** | Bar Chart | Average nightly price from 1 to 7 bedrooms (hiding `Null` and `0`-bedroom rows). |
| **Competition per Bedroom** | Text Table | Unique listing count (`CNTD(Id)`) per bedroom size to show where listings are crowded or scarce. |
| **Revenue for Year (2016)** | Line Chart | Weekly 2016 revenue trend from cleaned calendar prices to spot busy seasons. |

---

## 💡 Quick Takeaways

* **Area matters:** Some zip codes charge noticeably more per night than others.
* **Bigger homes, fewer rivals:** Prices climb up to 6 bedrooms, while listing counts drop off sharply after 1–2 bedrooms.
* **Timing counts:** Weekly revenue builds toward summer and stays strong near the end of the year.

---

## 📂 Dataset

* **Source:** [Seattle Airbnb Open Data (2016) on Kaggle](https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset)
* **Files Used:**
  * `listings.csv` — Property info, zip codes, bedrooms, IDs, and nightly prices.
  * `calendar.csv` — Daily availability and prices for 2016.
* **Skipped File:** `reviews.csv` was left out to stay under **Tableau Public's 15-million-row limit** and wasn't needed for these charts.
* **Heads-up:** Raw CSV files aren't uploaded here because of GitHub file size limits—grab them from Kaggle above.

---

## 🛠️ Data Prep & Fixes

<details>
<summary><strong>1. Table Join</strong> — Linked <code>listings.csv</code> and <code>calendar.csv</code></summary>

<br>

```text
listings.csv [Id] = calendar.csv [Listing Id]
```

</details>

<details>
<summary><strong>2. Price Cleaning</strong> — Removed <code>$</code> and <code>,</code> symbols</summary>

<br>

Raw prices had `$` and `,`, so direct number conversion turned them into `Null`. Both stayed `String` and were cleaned with:

* **Listings (`Price Clean`):**
  ```text
  FLOAT(REPLACE(REPLACE([Price], "$", ""), ",", ""))
  ```
* **Calendar (`Calendar Price Clean`):**
  ```text
  FLOAT(REPLACE(REPLACE([Price (Calendar.Csv)], "$", ""), ",", ""))
  ```

</details>

<details>
<summary><strong>3. Locale & Map Setup</strong> — Fixed US zip code recognition</summary>

<br>

```text
File → Workbook Locale... → English (United States)
```

Also set **Map → Edit Locations...** to **United States** and gave `Zipcode` the **ZIP Code/Postcode** geographic role.

</details>

<details>
<summary><strong>4. Filters & Date Granularity</strong> — Cleaned bedroom and revenue views</summary>

<br>

* Removed `Null` and `0`-bedroom entries from bedroom charts.
* Switched `Date` to weekly buckets for the 2016 revenue line.

</details>

---

## 🧰 Tools Used

| Tool | Role |
| :--- | :--- |
| **Tableau Public** | Joins, calculated fields, maps, interactive dashboard |
| **GitHub** | Project docs, version control, portfolio showcase |

---

## 👨‍💻 Author

**Arpan Kumar Moharana**

* 🌐 Portfolio: [arpanmoharana.github.io](https://arpanmoharana.github.io/)
* 💼 LinkedIn: [linkedin.com/in/arpan-kumar-moharana](https://www.linkedin.com/in/arpan-kumar-moharana/)
* 📈 Tableau Public: [MiniprojectTableau Dashboard](https://public.tableau.com/app/profile/a.m7135/viz/MiniprojectTableau_17977765916090/Dashboard1)
