# DAX Measures

All 44 measures in the Power BI model, grouped by what they are used for. They live in a single `_Measures` table.

**Conventions used throughout**

- Years are compared by **average weekly spending**, not annual totals, because 2020 and 2025 are partial years and 2023 has 53 weeks.
- Year-over-year measures return blank before **2022**, the first year with a full previous year.
- `DIVIDE` is used instead of `/` so a missing denominator returns blank instead of an error.
- `fact_real_spend` is an annual table with no link to `dim_date`, so its measures filter on `fact_real_spend[year]` and count weeks directly.

---

## 1. Base measures

Used on every page.

```dax
Total Spending = SUM(fact_total[value_sar])
```

```dax
Total Transactions = SUM(fact_total[transactions])
```

```dax
Weeks = DISTINCTCOUNT(fact_total[week_start])
```

```dax
Avg Weekly Spending = DIVIDE([Total Spending], [Weeks])
```

```dax
Avg Transaction = DIVIDE([Total Spending], [Total Transactions])
```
Total value ÷ total count, not the average of weekly averages, so busy weeks carry their real weight.

```dax
Avg Weekly Transactions = DIVIDE([Total Transactions], [Weeks])
```

---

## 2. Year-over-year growth (Overview)

```dax
Avg Weekly Spending PY =
CALCULATE([Avg Weekly Spending], SAMEPERIODLASTYEAR(dim_date[date]))
```

```dax
YoY Growth % =
IF(
    HASONEVALUE(dim_date[year]) && SELECTEDVALUE(dim_date[year]) >= 2022,
    DIVIDE([Avg Weekly Spending] - [Avg Weekly Spending PY], [Avg Weekly Spending PY])
)
```
Only shown for a single full year from 2022, so 2021 is not compared against the partial 2020.

```dax
Avg Transaction YoY % =
VAR prev = CALCULATE([Avg Transaction], SAMEPERIODLASTYEAR(dim_date[date]))
RETURN
IF(
    HASONEVALUE(dim_date[year]) && SELECTEDVALUE(dim_date[year]) >= 2022,
    DIVIDE([Avg Transaction] - prev, prev)
)
```

```dax
Transactions YoY % =
VAR prev = CALCULATE([Avg Weekly Transactions], SAMEPERIODLASTYEAR(dim_date[date]))
RETURN
IF(
    HASONEVALUE(dim_date[year]) && SELECTEDVALUE(dim_date[year]) >= 2022,
    DIVIDE([Avg Weekly Transactions] - prev, prev)
)
```

---

## 3. Peak week and moving average (Overview)

```dax
Peak Week Spending = MAXX(VALUES(fact_total[week_start]), [Total Spending])
```

```dax
Peak Week Date =
VAR t = ADDCOLUMNS(VALUES(fact_total[week_start]), "@v", [Total Spending])
RETURN "Week of " & FORMAT(MAXX(TOPN(1, t, [@v], DESC), fact_total[week_start]), "d mmm yyyy")
```
Builds a table of weeks with their spending, keeps the top one, and returns its date as text for the card.

```dax
4W Avg Spending =
VAR cur = MAX(fact_total[week_start])
RETURN
CALCULATE(
    AVERAGEX(VALUES(fact_total[week_start]), [Total Spending]),
    REMOVEFILTERS(dim_date),
    fact_total[week_start] > cur - 28,
    fact_total[week_start] <= cur
)
```
`REMOVEFILTERS(dim_date)` lets the window reach back past the start of the selected year, so the line does not restart every January.

---

## 4. Sectors

```dax
Sector Spending = SUM(fact_sector[value_sar])
```

```dax
Sector Share % = DIVIDE([Sector Spending], CALCULATE([Sector Spending], ALL(dim_sector)))
```

```dax
Sector Growth 21-24 % =
DIVIDE(
    CALCULATE([Sector Spending], dim_date[year] = 2024),
    CALCULATE([Sector Spending], dim_date[year] = 2021)
) - 1
```
2021 and 2024 both have 52 weeks, so annual totals can be compared directly here.

---

## 5. Cities

```dax
City Spending = SUM(fact_city[value_sar])
```

```dax
City Share % = DIVIDE([City Spending], CALCULATE([City Spending], ALL(dim_city)))
```

```dax
City Growth 21-24 % =
DIVIDE(
    CALCULATE([City Spending], dim_date[year] = 2024),
    CALCULATE([City Spending], dim_date[year] = 2021)
) - 1
```

**Card measures**

```dax
Riyadh Share % = CALCULATE([City Share %], dim_city[city] = "Riyadh")
```

```dax
Riyadh Change pts =
[Riyadh Share %] - CALCULATE([Riyadh Share %], REMOVEFILTERS(dim_date), dim_date[year] = 2021)
```

```dax
Jeddah Share % = CALCULATE([City Share %], dim_city[city] = "Jeddah")
```

```dax
Jeddah Change pts =
[Jeddah Share %] - CALCULATE([Jeddah Share %], REMOVEFILTERS(dim_date), dim_date[year] = 2021)
```

```dax
Makkah Growth % = CALCULATE([City Growth 21-24 %], dim_city[city] = "Makkah")
```

```dax
Outside Cities Share % = CALCULATE([City Share %], dim_city[city] = "Other")
```

**Text labels for cards**

```dax
Period 21-24 = "2021 → 2024"
```

```dax
Stable Note = "Stable at about 30%"
```

---

## 6. Seasons

`vs_normal_pct` is calculated in Python: each week compared with the median of the 9 weeks around it.

```dax
Avg vs Normal % = AVERAGE(fact_week_effects[vs_normal_pct]) / 100
```

```dax
Effect Weeks = COUNTROWS(fact_week_effects)
```

**Heatmap**

```dax
Heat % = [Avg vs Normal %]
```

```dax
Heat Cell = IF(NOT ISBLANK([Avg vs Normal %]), " ")
```
Returns a blank space so the matrix cell shows only its background colour, which is set by rules on `Avg vs Normal %`.

**Eid table**

```dax
Fitr Before % = CALCULATE([Avg vs Normal %], fact_week_effects[before_fitr] = 1)
```

```dax
Fitr Week % = CALCULATE([Avg vs Normal %], fact_week_effects[fitr_first] = 1)
```

```dax
Adha Before % = CALCULATE([Avg vs Normal %], fact_week_effects[before_adha] = 1)
```

```dax
Adha Week % = CALCULATE([Avg vs Normal %], fact_week_effects[adha_first] = 1)
```

---

## 7. Real spending

**Real (2023 prices)**

```dax
Real Spending = SUM(fact_real_spend[real_value_sar])
```

```dax
Real Weekly Avg =
VAR y = SELECTEDVALUE(fact_real_spend[year])
VAR w = CALCULATE([Weeks], ALL(dim_date), dim_date[year] = y)
RETURN DIVIDE([Real Spending], w)
```
`fact_real_spend` has no link to the date table, so the number of weeks in the year is counted separately from `fact_total`.

```dax
Real YoY % =
VAR y = SELECTEDVALUE(fact_real_spend[year])
VAR prev = CALCULATE([Real Weekly Avg], fact_real_spend[year] = y - 1)
RETURN DIVIDE([Real Weekly Avg] - prev, prev)
```

```dax
Real Growth 21-24 % =
DIVIDE(
    CALCULATE([Real Spending], fact_real_spend[year] = 2024),
    CALCULATE([Real Spending], fact_real_spend[year] = 2021)
) - 1
```

**Nominal (same table, for side-by-side comparison)**

```dax
Nominal Spending = SUM(fact_real_spend[value_sar])
```

```dax
Nominal Weekly Avg =
VAR y = SELECTEDVALUE(fact_real_spend[year])
VAR w = CALCULATE([Weeks], ALL(dim_date), dim_date[year] = y)
RETURN DIVIDE([Nominal Spending], w)
```

```dax
Nominal YoY % =
VAR y = SELECTEDVALUE(fact_real_spend[year])
VAR prev = CALCULATE([Nominal Weekly Avg], fact_real_spend[year] = y - 1)
RETURN DIVIDE([Nominal Weekly Avg] - prev, prev)
```

```dax
Nominal Growth 21-24 % =
DIVIDE(
    CALCULATE([Nominal Spending], fact_real_spend[year] = 2024),
    CALCULATE([Nominal Spending], fact_real_spend[year] = 2021)
) - 1
```

```dax
Price Effect pts = [Nominal Growth 21-24 %] - [Real Growth 21-24 %]
```
How many points of growth came from higher prices alone.

---

## Calculated columns

| Table | Column | What it does |
|---|---|---|
| `dim_date` | `week_no` | `WEEKNUM(dim_date[date], 1)`, the column axis of the heatmap |
| `dim_sector` | `sector_label` | Short display names (e.g. "Electronic & Electric Devices" → "Electronics", "Other" → "Unclassified" so it is not confused with "Other" cities) |
| `fact_week_effects` | `before_fitr`, `before_adha` | 1 if the **next** week is an Eid week and this week is not |
| `fact_week_effects` | `fitr_first`, `adha_first` | 1 if the **previous** week was flagged as the week before Eid, so this is the first Eid week |
| `fact_week_effects` | `week_type` | One label per week (before Eid, Eid week, payday, other Ramadan, normal) for the bar chart on the Seasons page |
