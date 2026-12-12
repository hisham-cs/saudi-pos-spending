<div align="center">

# 💳 Saudi Card Spending Analysis

**How much do people in Saudi Arabia spend by card, and what moves it?**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0F6B4F?style=flat-square)

270 weeks of point-of-sale data, a star-schema model with 40+ DAX measures, and a six-page Power BI dashboard.

[Findings](#findings) · [Dashboard](#dashboard) · [Model](#model) · [Data](#data) · [Setup](#setup)

---

</div>

End-to-end analysis of weekly point-of-sale (POS) card spending in Saudi Arabia, published by SAMA and shared by KAPSARC, covering 270 weeks from May 2020 to July 2025, split by sector and by city. The data was cleaned, validated and explored in Python, adjusted for inflation with the official consumer price index, then modeled and visualized in a six-page Power BI dashboard. Card spending grew 41% between 2021 and 2024, but growth slowed every year, and after removing inflation it was 33%. The number of transactions doubled while the average transaction fell by 30%, which points to cards replacing cash for small everyday purchases. The dashboard also measures the calendar effects: the last week of Ramadan is the busiest week of the year on average, the Eid weeks themselves fall below normal, and payday lifts spending every month. Before any analysis, the data was validated: sectors and cities add up to the national total in all 270 weeks, and every large weekly jump or drop was traced to a known event.

<a id="findings"></a>

## 📊 Key findings

| Finding | Number |
|---|---|
| Spending keeps growing, but more slowly | Average weekly spending rose from SAR 9.08bn (2021) to 12.78bn (2024), +41%. Yearly growth: +18%, +10%, +9%, and +6% in 2025 so far |
| Most of the growth is real | After inflation (2023 prices), growth was 33% against 41% nominal |
| More payments, smaller payments | Weekly transactions doubled (99M → 199M) while the average transaction fell from SAR 91 to SAR 64 |
| Restaurants are catching up with groceries | Restaurants & cafés grew 54% against 40% for groceries; electronics fell 24% |
| Riyadh is gaining share | Riyadh rose from 31.0% to 33.7% of spending and Makkah grew fastest (+74%), while Jeddah fell from 16.1% to 14.0%. Cities outside the main ten held at about 30% |
| The busiest week comes before Eid al-Fitr | On average +36% vs a normal week (2021–2025); the highest week in the data was the last week of Ramadan 2025 (23 Mar 2025, SAR 20.1bn) |
| Eid weeks are quiet | Eid al-Fitr week −8% and Eid al-Adha week −10% vs normal on average |
| Payday moves spending too | Payday weeks are 10–12% above normal; 7 of the 10 biggest weekly jumps fall in weeks containing the 27th |
| Shoppers bought early to avoid the VAT increase | Before VAT rose from 5% to 15% on 1 July 2020, electronics, furniture and jewelry spending jumped, then fell 33–48% below the early-June level in July, while restaurants stayed high |
| Education peaks once a year | Tuition payments push Education to about SAR 1bn in a single week, always the week before school starts or the first school week |

The drop in average transaction value is not a sign of weaker spending. SAMA reports that electronic payments rose from 57% of retail payments in 2021 to 79% in 2024, so many of the new card transactions are small purchases that used to be paid in cash. That same shift means part of the 41% growth is money moving from cash to cards, not new spending. The data covers card payments only, so this explanation is a hypothesis that the data cannot prove.

<a id="dashboard"></a>

## 📈 Dashboard

Six-page Power BI dashboard with a shared sidebar for navigation and filters. Every page title states the page's main finding.

| Page | Question it answers | Key result |
|---|---|---|
| 1 — Overview | How much is spent, and is it still growing? | SAR 12.8bn a week in 2024; growth slowing from 18% to 9% a year |
| 2 — Sectors | Which sectors are large, and which are growing fastest? | Four sectors hold 58% of spending; restaurants grow faster than groceries |
| 3 — Cities | Where is the money spent? | Riyadh gains share, Jeddah loses it, the rest of the country stays at about 30% |
| 4 — Seasons | Which weeks of the year are different? | The week before Eid al-Fitr averages +36%; Eid weeks fall below normal |
| 5 — Real spending | How much of the growth is just inflation? | 41% nominal becomes 33% real |
| 6 — About | Where does the data come from, and what can it not say? | Data, method, limitations and key findings |

### Page 1 — Overview

![Overview](docs/images/01_overview.png)

Four headline cards (average weekly spending, peak week, average transaction, transactions per week), each with its change from the previous year. Below them, weekly spending with a 4-week moving average, annual averages for 2021–2024, and the top five sectors by share. The year buttons in the sidebar filter the whole page.

### Page 2 — Sectors

![Sectors](docs/images/02_sectors.png)

A scatter plot places every sector by share of spending against growth from 2021 to 2024, with reference lines at the national growth rate, so large sectors and fast-growing sectors can be told apart at a glance. A ranked bar chart shows growth by sector, and a side-by-side comparison tracks groceries against restaurants.

### Page 3 — Cities

![Cities](docs/images/03_cities.png)

A map with bubbles sized by spending, four cards on how city shares changed since 2021, and a line chart of share over time for Riyadh, Jeddah and the cities outside the main ten. A region filter narrows the map.

### Page 4 — Seasons

![Seasons](docs/images/04_seasons.png)

A heatmap shows every week of every year coloured by how far it was above or below a normal week, which makes Ramadan and Eid stand out without labels. A bar chart averages the effect by type of week (before Eid, Eid week, payday, other Ramadan weeks, normal weeks), and a table shows every Eid year by year. The table also explains the outliers: when Eid falls late in a Sunday–Saturday week, the shopping days and the holiday days land in the same week and cancel out.

### Page 5 — Real spending

![Real spending](docs/images/05_real_spending.png)

Nominal and real weekly spending side by side for 2021–2024, yearly growth before and after inflation, and a table of real growth by sector with the number of points that came from higher prices alone. Hotels, restaurants and education lose the most growth once prices are removed.

### Page 6 — About

![About](docs/images/06_about.png)

Data source, method, limitations, tools, and a short list of key findings.

<a id="model"></a>

## 🧩 Data model

A star schema with eight tables. All relationships are many-to-one, single direction.

| Table | Type | Grain |
|---|---|---|
| `fact_total` | Fact | One row per week: total value and number of transactions |
| `fact_sector` | Fact | One row per week and sector (17 sectors) |
| `fact_city` | Fact | One row per week and city (10 cities plus "Other") |
| `fact_week_effects` | Fact | One row per week: Ramadan, Eid and payday flags, and % vs a normal week |
| `fact_real_spend` | Fact | One row per year and sector: nominal and real value (2021–2024) |
| `dim_date` | Dimension | One row per day, with Hijri dates (Umm al-Qura) and season flags, marked as the date table |
| `dim_sector` | Dimension | One row per sector, with a short display label |
| `dim_city` | Dimension | One row per city, with region, latitude and longitude |

Some decisions worth noting:

- **Years are compared by average weekly spending**, not by annual totals, because 2020 starts in May, 2025 ends in July, and 2023 has 53 weeks. Year-over-year growth is only shown from 2022, the first year with a full previous year to compare against.
- **A "normal" week** is the median of the 9 weeks around it (4 before, the week itself, 4 after). The median is not pulled up or down by Eid spikes and drops. This rolling median is calculated in Python, where it is much simpler than in DAX.
- **The 4-week moving average** ignores the year filter so the line does not restart at the beginning of each year.
- **Real spending** comes from an annual table that is not linked to the date table, so its weekly average counts the weeks of each year directly instead of relying on the date filter.
- **Before-Eid and first-Eid-week flags** are calculated columns that look one week ahead or behind, so the effect lands on the right week even though Eid moves about eleven days earlier every year.

The full list of measures is in [`docs/dax_measures.md`](docs/dax_measures.md).

<a id="data"></a>

## 🧹 Data preparation

The source file mixes three tables in one (national by sector, by city, and the national total) and four indicators in one value column. It was cleaned in Python:

- The two percentage-change indicators were dropped, and transaction count and value were pivoted into their own columns
- Figures were converted from thousands to real units (transactions and SAR)
- One week dated on a Saturday (2020-06-20) was a one-day entry error and was corrected to Sunday 2020-06-21, leaving 270 consecutive weeks with no gaps
- City names were standardized, and Arabic names were added for every sector and city
- The file was split into three tables (`pos_total`, `pos_sector`, `pos_city`) so the same spending is never counted twice

Before any analysis, the cleaned data was validated:

| Check | Result |
|---|---|
| Do the 17 sectors add up to the national total? | Yes, in all 270 weeks. Largest difference 0.0052%, from rounding to the nearest thousand in the source |
| Do the 11 cities add up to the national total? | Yes, in all 270 weeks, same largest difference (checked to be a coincidence, not a copied variable) |
| How much falls outside the 10 named cities? | 29.4% of spending, which is why "Other" was kept rather than dropped |
| Can the 10 biggest weekly jumps and drops be explained? | Yes, every one: Eid, Ramadan, payday, the 2020 curfew, or the July 2020 VAT increase. No data errors found |

For the inflation adjustment, each sector was matched to a division of the consumer price index published by the General Authority for Statistics (annual, 2023 = 100), saved in `data/mapping/sector_cpi_mapping.xlsx`. Real value = value ÷ (CPI / 100), so all real figures are in 2023 prices. Each city was mapped to its region and coordinates in `data/mapping/city_region.xlsx`. Every decision made along the way, and the reason for it, is recorded in [`docs/decision_log.md`](docs/decision_log.md).

## 📁 Repository structure

```
.
├── notebooks/
│   ├── 01_data_understanding.ipynb  # first look at the raw files
│   ├── 02_cleaning.ipynb            # cleaning, reshaping and splitting into 3 tables
│   ├── 03_validation.ipynb          # totals check and unusual weeks explained
│   └── 04_eda.ipynb                 # date table, CPI, analysis and dashboard tables
├── data/                            # not included (see Setup)
│   └── mapping/                     # city → region and sector → CPI mappings
├── powerbi/
│   ├── saudi_pos_dashboard.pbit     # dashboard template, no data
│   └── saudi_pos_theme.json         # Green & Sand theme
├── docs/
│   ├── decision_log.md              # every cleaning and modeling decision
│   ├── dax_measures.md              # all DAX measures
│   └── images/                      # dashboard screenshots
├── requirements.txt
└── README.md
```

<a id="setup"></a>

## ⚙️ How to run

The data is not stored in this repository. Download two files from the KAPSARC Data Portal into `data/raw/`:

- [Point of Sale Transactions by Sector and City](https://datasource.kapsarc.org/explore/dataset/point-of-sale-transactions-by-sector-and-city/), saved as `kapsarc_pos.csv`
- The consumer price index by division (annual), saved as `kapsarc_cpi.csv`

Both files are semicolon-separated, as exported by the portal. Then:

```
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux

pip install -r requirements.txt

jupyter notebook
```

Run the notebooks in order (01 → 04). This creates the files in `data/processed/`.

Then open `powerbi/saudi_pos_dashboard.pbit` in Power BI Desktop. If it cannot find the data, go to **Transform data → Data source settings** and point each source to your `data/processed/` folder.

## ⚠️ Limitations

POS data covers card payments in shops only, so cash and online purchases are not included, and the cash-to-card explanation for smaller transactions cannot be proven from this data. The largest sector, "Other" (16% of spending), is unclassified, and cities outside the main ten are grouped as "Other" with no region. There is no sector-by-city breakdown in the source, so questions like "restaurants in Jeddah" cannot be answered. The CPI is annual and ends in 2024, so real spending covers 2021–2024 only, and a few sectors with no matching CPI division (electronics, construction, unclassified) use the general index. Because the data is weekly (Sunday to Saturday), an Eid that falls late in the week puts the shopping days and the holiday days in the same week, which hides or splits its effect. Explanations for some city and sector trends, such as pilgrims returning to Makkah after COVID limits, are hypotheses that were not tested.

## 🛠️ Tech stack

Python (pandas, matplotlib, hijri-converter, Jupyter), Power BI (Power Query, DAX, star schema), custom JSON theme.