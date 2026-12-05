# PhonePe Pulse - Data Visualisation Dashboard (Power BI)

Interactive geo-visualisation dashboard built in **Power BI Desktop** on the PhonePe Pulse data (BADM project).

Project Video : https://drive.google.com/file/d/1jaSwk7KEDc2e16eiQJUyS2efGUvfjYYm/view?usp=drive_link

## Files
- `PhonePe_Dashboard.pbix` - the Power BI report
- `PhonePe_Dashboard.pdf` - PDF export of the dashboard
- Dashboard screenshots (PNG files in this repo)

## Dashboard features
- Shape map of India (state level) with a metric dropdown: transaction value, count, average ticket, registered users, growth
- 10 dropdown controls: year, quarter, state, transaction type, region, device brand, Metric, Top N, Order, Growth basis
- 7 KPI cards (transaction count and value, registered users, average ticket, YoY growth, CAGR, transactions per user)
- Top states / districts by transaction value, top states by registered users
- Quarterly trend line, transaction-type donut, regional comparison, device brand share
- Growth chart with year-over-year, quarter-over-quarter and CAGR (2018 to 2022)
- Leaderboard table and written insights panel
- Cross-filtering and drill-down by clicking the map or any chart

## Method
1. Cleaned PhonePe Pulse CSVs loaded through Power Query
2. Star schema: dim_state, dim_date, dim_district linked to the fact tables (many-to-one)
3. DAX measures in a `_Measures` table, including SWITCH/SELECTEDVALUE metric selector, RANKX Top-N, and time-intelligence (YoY, QoQ, CAGR) on a custom year-quarter index

## Data notes
- Registered users is a quarter-end snapshot, so it is not summed across quarters
- Device/brand data ends at 2022 Q1

## Headline numbers (all years, from the data)
- Transactions: about 71.7 billion
- Transaction value: about Rs 121.41 trillion
- Registered users: about 434 million

## Tools
Power BI Desktop, DAX, Power Query
