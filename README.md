# Sales Dashboard (Excel)

Interactive Excel dashboard analyzing regional and product sales performance using PivotTables, slicers, and dynamic charts.

Overview

This project turns a raw sales transaction log into an interactive dashboard that lets a user explore revenue and quantity sold by **date, region, and item** — helping answer a common business question: *which regions and products are driving revenue, and where should focus or marketing spend go next?*

Dashboard

![Sales Dashboard Screenshot](images/dashboard.png)

Approach

- Data source: Raw transaction-level sales data (Date, Customer, Region, Item, Qty, Price, Amount) across 4 regions and 7 products.
- Data preparation: Cleaned and structured the raw data into a proper Excel Table for reliable PivotTable references.
- Analysis: Built PivotTables to summarize revenue and quantity by Region, Month, and Item.
- Dashboard: Combined KPI cards, column/bar charts, and an area chart into a single dashboard view, with slicers for Date, Region, and Item so the whole view updates interactively.

![Sales Dashboard Screenshot](images/pivot_tables.png)


Business Questions Answered

1. Which regions generate the most revenue, and where is growth potential?
   South (£1.24M) and West (£1.17M) lead, together making up ~62% of total revenue. North lags well behind at £667K — less than half of South's total — flagging it as either an underserved market or a region needing a different sales approach.

2. Which products drive revenue vs. which just drive volume?
   Backpack and Pen Set generate the most revenue (£666K and £644K) despite not selling the most units — both carry a high average price (~£1,892 and ~£1,508). Charger and USB Drive sell the most units (446 each) but rank lower on revenue, since they're priced lower per sale. This distinction matters for pricing and promotion strategy: volume leaders aren't always revenue leaders.

3. Who are the most valuable customers?
   Yui Nakamura is the top customer by a clear margin (£564K across 59 orders), followed by Ava Jenkins (£482K) and Ethan Lee (£459K). The top 3 customers account for roughly 39% of total revenue — a concentration worth watching from a retention standpoint.

4. Is there seasonality in sales?
   Yes. Revenue peaks sharply in July (£441K) and October (£469K), roughly 3x the lows seen in June (£115K) and February (£125K). This kind of swing is useful for planning inventory and staffing around predictable high-demand months.

5. Which region/product combinations underperform?
   North is the weakest region across almost every product, most notably Notebook (£25K, by far the lowest of any region-item pair) and Desk Lamp (£57K). This is a candidate area for a targeted push — e.g. a regional promotion or investigating distribution gaps.

 Key Insights (Summary)

- Total revenue: About £3,865K across 500 transactions and 2,803 units sold (Sept 2025 – Jan 2027).
- Top region: South (£1.24M) — North is the weakest at £667K.
- Top revenue product: Backpack (£666K), driven by a high average price rather than high volume.
- Top volume products: Charger and USB Drive (446 units each) — priced lower, sold more often.
- Top customer: Yui Nakamura (£564K, 59 orders) — the top 3 customers drive ~39% of revenue.
- Seasonality: Clear summer peak (Jul–Oct) and in Dec(Christmas); notable dips in Feb and Jun.

Tools Used

- Excel (PivotTables, Slicers, Charts, Dashboard design)

Files

- sales_dashboard.xlsx — full interactive workbook (Data, Pivot, and Dashboard sheets)
- images/dashboard.png — dashboard screenshot for quick preview
