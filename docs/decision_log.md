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
