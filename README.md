# 🦠 COVID-19 Global Tracker: Power BI Project

![Power BI](https://img.shields.io/badge/Power%20BI-Global%20Tracker-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20Calendar%20Table-1F4E79)
![Model](https://img.shields.io/badge/Model-Star%20Schema-7048E8)
![Dataset](https://img.shields.io/badge/Data-Our%20World%20in%20Data-1E9E8F)

How did the pandemic spread across countries? A Power BI dashboard on 775.7 million reported cases and 7.06 million deaths across 231 countries (Jan 2020 to Aug 2024), built on a star schema with Power Query and DAX.

**Headline:** 2022 holds **54.7% of all reported cases**, January 2022 was the peak month at 94.7 million, and the fatality rate fell from **1.77% of cases in 2021 to 0.29% in 2022**.

![COVID-19 Global Tracker dashboard](Dashboard.png)

**Why this project stands out**

- ⭐ Cleans and models **395,311 country-day records** into a star schema
- ⭐ Writes **advanced DAX**: a calendar table, `TOPN`/`MAXX` peak-month logic and `SUMX` over `VALUES`
- ⭐ Finds that **2022 holds 54.7% of reported cases** while the fatality rate fell from 1.77% to 0.29% of cases

## 📌 Project Overview

The Our World in Data COVID-19 dataset records cases, deaths, vaccinations and government response for every country, every day. This project asks one business question:

> **How did the pandemic spread across countries?**

I cleaned the data in Power Query, built a star schema, wrote the DAX measures, and designed a one-page dashboard with a map, a timeline, continent and country rankings, and Year and Continent slicers.

| | |
|---|---|
| Period covered | 1 Jan 2020 to 14 Aug 2024 |
| Daily records analysed | 395,311 (one row per country per day) |
| Reported cases | 775,660,778 |
| Reported deaths | 7,057,776 |
| Countries reporting cases | 231 (of 237 in the country table) |
| Visuals | 10 (6 KPI cards, map, 2 line charts, 3 bar charts) plus 2 slicers |
| DAX measures | 6, plus a DAX calendar table |

## 🛠️ Tools Used

- **Power BI Desktop** (report and dashboard design)
- **Power Query** (cleaning and filtering)
- **DAX** (measures and the calendar table)
- **Data modelling** (star schema with one-to-many relationships)

## 🧰 Tools and Workflow

| Stage | What I did |
|---|---|
| 1️⃣ Load and filter | Power Query: removed 34,124 aggregate rows (`OWID_`), set data types, merged the country table |
| 2️⃣ Model | Star schema: `fact_Covid`, `dim_Country`, `dim_Calendar` (DAX) |
| 3️⃣ Measure | 6 DAX measures plus a calendar table |
| 4️⃣ Visualise | One-page dark-theme dashboard: map, timeline, rankings, Year and Continent slicers |
| 5️⃣ Validate | Case and death totals reconciled to the filtered CSV (775,660,778 cases, 7,057,776 deaths) |

## 💼 Skills Demonstrated

| Skill | Where it was used |
|---|---|
| Power Query | Filtering rows, data types, merging a country table |
| Data modelling | Star schema with one-to-many relationships |
| Advanced DAX | `CALENDAR`, `ADDCOLUMNS`, `CALCULATE`, `DISTINCTCOUNT`, `SUMX`, `VALUES`, `TOPN`, `MAXX`, `FORMAT` |
| Visual design | Map, line and bar charts, KPI cards, custom number formats, dark theme |
| Data validation | Documented checks on rows, countries and totals |
| Responsible reporting | Limitations on testing, reporting gaps and vaccination coverage stated clearly |

## 💡 Key Insights

1. 📈 **2022 was the year of the pandemic by case count.** It holds 54.7% of all reported cases, against 10.3% in 2020, 25.8% in 2021, 8.9% in 2023 and 0.3% in 2024. January 2022 alone has 94.7 million cases, 12.2% of the total.
2. 💔 **Deaths peaked a year before cases.** 2021 had the most deaths (3.55 million) while 2022 had the most cases. Deaths per reported case fell from 2.36% in 2020 and 1.77% in 2021 to 0.29% in 2022.
3. 🌏 **Asia and Europe carry 71.5% of reported cases.** Asia has 301.6M (38.9%) and Europe 252.6M (32.6%), followed by North America (124.5M, 16.0%) and South America (68.8M, 8.9%). Oceania (15.0M) and Africa (13.1M) together have 3.6%.
4. 🇺🇸 **Three countries account for 32.0% of cases.** The United States (103.4M), China (99.4M) and India (45.0M) lead the table. The top 10 countries hold 62.3%.
5. 🕐 **Waves hit continents at different times.** Europe peaked in January 2022 (42.0M cases in the month). Asia's largest wave came in December 2022 (58.7M cases), the biggest single continent-month in the data.
6. ⚰️ **Per person, smaller countries lead the death toll.** Among countries with over 1 million people, Peru has the most deaths per million (6,490), followed by Bulgaria (5,706), Bosnia and Herzegovina (5,069), Hungary (4,921) and North Macedonia (4,766).
7. 💉 **5.63 billion people were vaccinated at least once** (the sum of each country's latest count, where reported).

## 🎯 Recommendations

- Compare countries per million people, not raw totals. The United States and China lead on totals, but Peru and Bulgaria lead on deaths per million.
- Watch for variant-driven spikes. One month (January 2022) holds 12.2% of all cases, so health systems need surge capacity, not average capacity.
- Treat low case counts in low-testing regions, such as Africa (1.7% of cases), as a reporting gap before reading them as low spread.
- Track deaths per case, not only cases. It fell from 1.77% to 0.29% between 2021 and 2022, which shows how much deadlier the earlier waves were.

## ⚠️ Limitations

- Case counts depend on each country's testing and reporting, so they understate true infections, especially in low-testing countries.
- The vaccination columns are only about 16% populated, so the vaccinated total is a lower bound.
- Daily `new_cases` sums to 775,660,778, which differs slightly from the sum of each country's latest `total_cases` (775,625,912) because of later data revisions.
- Six countries in the country table never report a case, so 231 of 237 countries appear in the case measures.
- The map uses reported cases per million people, so small countries can look extreme.

## 🧹 Data Checks

| Check | Result |
|---|---|
| Rows before filtering | 429,435 daily rows |
| Aggregate rows removed | 34,124 rows with an `iso_code` starting with `OWID_` (World, continents, income groups) |
| Rows after filtering | 395,311 country-day rows in `fact_Covid` |
| Countries in `dim_Country` | 237 |
| Countries reporting cases | 231 |
| Total cases (Total Cases measure) | 775,660,778 |
| Total deaths (Total Deaths measure) | 7,057,776 |
| Fatality rate | 0.91% |
| Date range | 1 Jan 2020 to 14 Aug 2024 |

## 🧠 Power BI Skills Used

Power Query (filtering rows, changing data types, merging a country table), star schema modelling, one-to-many relationships, DAX calculated table (`CALENDAR`, `ADDCOLUMNS`), DAX measures (`SUM`, `DIVIDE`, `CALCULATE`, `DISTINCTCOUNT`, `SUMX`, `VALUES`, `TOPN`, `MAXX`, `FORMAT`), slicers, map, line and bar charts, custom number formats and dark-theme dashboard design.

## 📐 Data Model

A star schema with three tables:

- `fact_Covid`: one row per country per day (395,311 rows)
- `dim_Country`: one row per country (237 rows) with continent, population and other country facts
- `dim_Calendar`: a DAX date table from 1 Jan 2020 to 14 Aug 2024

Relationships are one-to-many, single direction, from `dim_Country` and `dim_Calendar` to `fact_Covid`.

## 🧮 DAX Measures

```DAX
Total Cases = SUM(fact_Covid[new_cases])

Total Deaths = SUM(fact_Covid[new_deaths])

Fatality Rate = DIVIDE([Total Deaths], [Total Cases])

Countries Reporting Cases =
    CALCULATE(DISTINCTCOUNT(fact_Covid[iso_code]), fact_Covid[new_cases] > 0)

People Vaccinated =
    SUMX(VALUES(fact_Covid[iso_code]), CALCULATE(MAX(fact_Covid[people_vaccinated])))

Peak Month =
VAR t = ADDCOLUMNS(VALUES(dim_Calendar[Year-Month]), "c", CALCULATE([Total Cases]))
VAR m = MAXX(TOPN(1, t, [c]), dim_Calendar[Year-Month])
RETURN FORMAT(DATE(VALUE(LEFT(m, 4)), VALUE(MID(m, 6, 2)), 1), "mmm yyyy")

dim_Calendar =
ADDCOLUMNS(
    CALENDAR(DATE(2020, 1, 1), DATE(2024, 8, 14)),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Year-Month", FORMAT([Date], "yyyy-mm")
)
```

## ▶️ How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `COVID-19 Global Tracker.pbix`.
3. Use the **Year** and **Continent** slicers to explore. Hold `Ctrl` to select more than one.
4. To refresh from the CSV files, go to **Transform data** and point the two queries at `covid_daily_data.csv` and `covid_country_info.csv`.

## 📁 Project Structure

```
powerbi-covid-19-global-tracker/
├── README.md
├── Dashboard.png
├── COVID-19 Global Tracker.pbix
├── COVID-19 Global Tracker.pdf
├── covid_daily_data.csv
└── covid_country_info.csv
```

| File | What it is |
|---|---|
| `COVID-19 Global Tracker.pbix` | The Power BI report |
| `COVID-19 Global Tracker.pdf` | The dashboard exported as PDF |
| `Dashboard.png` | Image of the dashboard shown at the top |
| `covid_daily_data.csv` | Daily country data: cases, deaths, vaccinations, stringency index |
| `covid_country_info.csv` | Country facts: continent, population, median age, GDP per capita and more |

## 📚 Dataset

Data: Hannah Ritchie, Edouard Mathieu, Lucas Rodés-Guirao, Cameron Appel, Charlie Giattino, Esteban Ortiz-Ospina, Joe Hasell, Bobbie Macdonald, Diana Beltekian and Max Roser, "Coronavirus Pandemic (COVID-19)", published online at [OurWorldinData.org](https://ourworldindata.org/coronavirus), from the [owid/covid-19-data](https://github.com/owid/covid-19-data) repository. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Vaccination data: Mathieu, E., Ritchie, H., Ortiz-Ospina, E. et al. A global database of COVID-19 vaccinations. *Nature Human Behaviour* (2021). The CSV files in this repository are a trimmed version of the original (10 daily columns and 11 country columns).

## 👤 Author

**Imanathul Reyyan**, BSc Applied Data Analytics, University of Colombo

🌐 [Portfolio](https://imanathulreyyan.github.io) | 💼 [LinkedIn](https://www.linkedin.com/in/imanathul-reyyan)

*Project 11 of 19 in my data analytics portfolio (Excel → SQL → Power BI → combined projects).*
