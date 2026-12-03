# Decision Log

| Day | Decision | Reason |
|---|---|---|
| 2 | Correct week 2020-06-20 to 2020-06-21 | Date was a Saturday, the 2020-06-21 week was missing, and the week had complete data, so it was a one-day entry error |
| 2 | Keep `week_end` column | Clearer week labels in the dashboard, and needed to split weeks across months on Day 4 |
| 2 | Drop percentage-change indicators | They can be derived from count and value, and calculating them ourselves keeps control over the method |
| 2 | Convert figures from thousands to real units in Python | Clearer column names, and avoids multiplying by 1,000 more than once in Power BI |
| 2 | Save 3 separate files instead of one | The source contains 3 different views of the same spending; separating them prevents triple-counting |
| 2 | Add Arabic name columns | Allows choosing the dashboard language later without re-cleaning |
| 2 | Keep "Other" in cities and sectors | It is a real share of spending; excluding it would understate totals |
| 3 | Validate in a separate notebook (`03_validation.ipynb`) that reads the processed files | Keeps cleaning and validation separate, and shows the cleaned output was tested |
| 3 | Rename the planned EDA notebook from `03_eda.ipynb` to `04_eda.ipynb` | Notebook 03 is now validation |
| 3 | Accept differences below 1% between parts and total | The source rounds each figure to the nearest thousand; the actual max is 0.0052% |
| 3 | Investigate the identical 0.0052% result in both checks | Identical results can hide errors; confirmed different weeks, so a coincidence |
| 3 | Use Restaurants & Café as a comparison group for the VAT analysis | Separates the curfew-reopening effect from the pre-VAT buying effect |
| 3 | Create the city reference table manually in Excel with coordinates | Small static table; coordinates avoid Power BI misplacing cities by name |
| 3 | Exclude "Other" from the city reference table | Not a single location; the map notes it covers 70.6% of spending |
