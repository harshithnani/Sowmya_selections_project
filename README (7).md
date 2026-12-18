# Sowmya Selections Analysis (SQL + Power BI)

An end-to-end analysis of a real fabric/clothing business's customer purchase log: the data was cleaned and merged with **Python**, analysed in **MySQL**, and presented in an interactive **Power BI** report. The analysis focuses on **customer behavior, regional demand, product popularity and data quality**, and shows the business where to improve.

## Project Overview
| Stage | Tool | What was done |
|---|---|---|
| 1. Clean & merge | Python (pandas, Google Colab) | Merged the monthly Excel sheets, which came in different formats, into one table and matched the columns to the existing MySQL table |
| 2. Analyse | MySQL | Customer, regional, product and data-quality queries (CTEs, self-joins, CASE WHEN) |
| 3. Visualise | Power BI | Branded report with KPI cards, India state map, trend, gauge and slicers, built to match the Sowmya Selections logo |

## About the Data
- Source: private business records (monthly sheets combined into one table), covering [update the date range, e.g. December to November]
- Columns: `customer_name`, `city`, `state`, `phone_number`, `fabric_purchased`, `purchase_month` [add: unit price, quantity, total price, price status, date, if they are in your final table]
- Note: `fabric_purchased` can contain multiple comma-separated fabric names in a single cell (e.g. `"Black kota, Radha krisha saree"`)
- `phone_number` is used as a stand-in for a unique customer ID, since no formal customer ID exists in the source data
- The later months (June onward) came in a different format with an extra `date` column and some mismatched column names. They were standardised in Python before loading into MySQL.

⚠️ **Raw data is private and not included in this repo.** Only the SQL queries, the Python script, anonymised screenshots and aggregated findings are shared. The Power BI `.pbix` file is also **not** included, because it stores the raw customer data inside the file.

## Business Questions Answered
1. How many unique customers are there overall?
2. Which month had the most fabric purchases?
3. How to filter/search purchases for a specific fabric (given multi-value cells)?
4. How does customer count trend month-over-month?
5. What % of customers are repeat buyers (purchased in 2+ months)?
6. Do repeat customers tend to buy the same fabric again, or different ones?
7. Which states and cities drive the most demand, and how concentrated is it?
8. What % of records have missing city/state/phone data?
9. How many records have malformed name/address entries?

## SQL Techniques Used
- Aggregate functions (`COUNT`, `SUM`) with `GROUP BY`
- `CASE WHEN` for conditional counting, percentage calculations, and custom chronological sorting (since month names sort alphabetically by default)
- CTEs for multi-step logic (e.g. repeat customer rate)
- Self-joins to compare a customer's purchases against their own other purchases across months
- `LIKE` pattern matching to handle multi-value (comma-separated) cells
- Data quality auditing: NULL vs. empty-string handling, malformed field detection

## Power BI Report
![Report overview](screenshots/dashboard_overview.png)
<!-- Use a screenshot with customer names and phone numbers hidden. -->

**Design:** a light, elegant layout in plum and crimson, matched to the Sowmya Selections logo, with custom panels and a branded background.

**Report features**
- KPI cards: total revenue, sarees sold, total orders, average order value
- India state **Shape map** (custom simplified TopoJSON with cleaned state names) that highlights the top-selling state
- Monthly trend chart (revenue and orders), sorted by month number
- Gauge for [Repeat Customer % / Average Order Value] against a target
- Customer concentration chart (top customers or states as % of revenue)
- Slicers: month, state, product, review flag
- "Data gaps" view showing records that need checking

**DAX measures used** (examples)
```DAX
Total Revenue = SUM(Orders[Calculated Total])

Avg Order Value = DIVIDE([Total Revenue], [Total Orders])

Repeat Customer % = DIVIDE([Repeat Customers], [Total Customers])

Revenue Share % =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED(Orders[State])))
```

**Power Query:** the unit price field arrived as text (e.g. `"1,200; 1,400; 1,388"`). It was split with M code, counted and summed, then checked against the quantity and total price. Rows that did not reconcile were flagged `Check` instead of being guessed.

## Key Findings
See [insights.md](insights.md) for the full write-up with actual numbers.

### What the client should improve
<!-- Fill in with your real numbers. Examples of the shape: -->
- [Low repeat-purchase rate: N% of customers bought in more than one month]
- [Demand is concentrated: state X contributes N% of orders]
- [Weak months: month Y is N% below the average month]
- [Data gaps: N% of records have missing city/state/phone or price issues]

## Known Data Quality Issues (and how they were handled)
- **Comma-separated fabric cells**: a single row can list multiple fabrics purchased at once. Exact-match filtering (`fabric_purchased = 'X'`) misses these rows, so `LIKE '%X%'` is used instead. A fully normalized fabric-level breakdown (one row per fabric) is a noted next step.
- **Inconsistent city/state entry**: some rows have a city name entered in the `state` field (e.g. "Bengaluru" instead of "Karnataka"), a data entry inconsistency in the source, not a query error. Missing states were filled from the city where the match was clear.
- **Empty vs. NULL values**: blank cells loaded as empty strings (`''`) rather than SQL `NULL`, so all missing-data checks test for both.
- **Malformed name/address fields**: a handful of rows have address text merged into the `customer_name` field, due to an unescaped comma in the original export. Flagged via length-based detection rather than corrected automatically, since names vary naturally in length and a blind fix risks breaking valid short names.
- **Different file formats across months**: the later months used different column names and an extra date column. A Python script mapped the columns, standardised month names and kept the column order identical to the MySQL table.
- **Map state names**: the map file used accented and apostrophe spellings (e.g. "Tāmil nādu"), which did not match the data. The names were cleaned in the map file so every state matched.

## Repository contents
| File / folder | Description |
|---|---|
| `sql/` | MySQL queries |
| `python/merge_sowmya.py` | Script that merges and standardises the monthly files |
| `insights.md` | Findings with numbers |
| `screenshots/` | Anonymised Power BI screenshots |
| `README.md` | This file |

## Author
[Your name] · [LinkedIn link]
