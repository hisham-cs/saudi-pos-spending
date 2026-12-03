# Notes for Later Days

- **Power BI (Day 5):** DAX measures must NOT multiply by 1,000, since values are already
  in real units. Example: `Total Spend = SUM(fact_pos_weekly[value_sar])`
- **Power BI:** Calculate average ticket as SUM(value) ÷ SUM(transactions), not as an
  average of weekly averages, so busier weeks carry more weight
- **Annual comparisons:** Use full years only (2021–2024). Keep 2020 and 2025 in weekly
  and seasonal analysis. For 2025, compare Jan–Jul 2025 with Jan–Jul 2024
- **Real spending:** CPI is annual (2023 = 100), so real spending is calculated per
  full year only
- **Day 4 (EDA):** the notebook is `04_eda.ipynb`, not `03_eda.ipynb`
- **Day 4:** add a payday-week flag (week contains the 27th) to `dim_date`, alongside
  Ramadan and Eid flags
- **Day 4:** verify the visual growth estimates (+13%, +9%, +7%) with exact annual totals
- **Day 4:** check whether the Education August peak moving earlier in 2023–2024 matches
  school-year start dates
- **Day 6 (dashboard):** the city map uses `data/mapping/city_region.xlsx` and must note
  that the 10 cities cover 70.6% of spending
- **Day 6:** the main overview chart should be weekly spending with a 4-week average line
- **Day 6:** annotate key events on time charts: 2020 curfew, July 2020 VAT increase,
  Ramadan/Eid
