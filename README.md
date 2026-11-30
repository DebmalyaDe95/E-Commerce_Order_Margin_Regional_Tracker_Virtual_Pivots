# E-Commerce Order, Margin & Regional Sales Tracker

An Excel tracker built from the Sample Superstore order data. It combines line-level order calculations with a dashboard for regional sales, estimated net profit, and shipping performance.

## Workbook

Open [`E-Commerce_Order_Margin_Regional_Tracker_Virtual_Pivots.xlsx`](E-Commerce_Order_Margin_Regional_Tracker_Virtual_Pivots.xlsx) in Microsoft Excel.

## What’s inside

- **Dashboard** — KPI cards and charts with dropdown filters for Region, Category, Segment, and Order Year.
- **Orders** — the source order lines plus lookup-driven cost, shipping, estimated net profit, ship days, SLA days, and order status calculations.
- **Product Costs** — a product catalog with an estimated historical average unit cost for each product.
- **Shipping Slabs** — editable shipping charges by line-sales range and expected ship-time SLAs by ship mode.
- **Pivot Analysis** — formula-driven “virtual pivot” summaries for region, category, region by category, ship mode, and ship status. These update from the Dashboard dropdown filters.
- **Source Data** — the imported source rows retained for reference.

The summaries are formula-driven rather than native Excel PivotTables. The Dashboard charts are standard Excel charts, and the filters are dropdowns rather than slicers.

## Calculation notes

- **Estimated unit cost** is calculated per product as total `(Sales − recorded Profit)` divided by total `Quantity` in the supplied data. It is a historical estimate, not a verified current supplier cost.
- **Estimated COGS** equals estimated unit cost multiplied by line quantity.
- **Shipping charge** is applied per order line using the line’s Sales amount and the editable thresholds on **Shipping Slabs**: $3 from $0, $6 from $50, $10 from $250, and $15 from $750.
- **Estimated net profit** equals `Sales − Estimated COGS − Shipping Charge`.
- **Order status** compares calendar days from Order Date to Ship Date against the ship-mode SLA: Same Day 0 days, First Class 1, Second Class 2, Standard Class 4. It indicates whether the order shipped within this assumed SLA; it does not measure final delivery.
- The original **Profit** field is retained on **Orders** for comparison. The source does not provide actual product costs or shipping charges.

## Using the dashboard

1. Open **Dashboard** in Excel.
2. Choose values in the Region, Category, Segment, and Order Year dropdowns. Choose **All** to include every value for a filter.
3. Review the KPI cards and charts. The supporting formula summaries are on **Pivot Analysis**.
4. To change shipping assumptions, edit the thresholds or charges on **Shipping Slabs**. Keep the minimum sales thresholds in ascending order for the approximate VLOOKUP to work correctly.

## Source data

The workbook contains the supplied `Sample - Superstore.csv` rows on **Source Data** and **Orders**. Confirm the dataset’s license and suitability before redistributing the workbook publicly; it includes customer names and postal codes.
