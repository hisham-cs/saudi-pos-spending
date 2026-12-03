# Notes for Later Days

- **Power BI (Day 5):** DAX measures must NOT multiply by 1,000, since values are already
  in real units. Example: `Total Spend = SUM(fact_pos_weekly[value_sar])`
- **Power BI:** Calculate average ticket as SUM(value) ÷ SUM(transactions), not as an
  average of weekly averages, so busier weeks carry more weight
- **Annual comparisons:** Use full years only (2021–2024). Keep 2020 and 2025 in weekly
  and seasonal analysis. For 2025, compare Jan–Jul 2025 with Jan–Jul 2024
- **Real spending:** CPI is annual (2023 = 100), so real spending is calculated per
  full year only
