# Amazon Sales Intelligence | Power BI portfolio project

**Fictional sample data. Not affiliated with Amazon.**

## Open in Power BI Desktop (Windows)
1. Clone this repository or extract the entire GitHub ZIP. Keep the report and semantic model folders beside the PBIP file.
2. Open `Amazon Sales.pbip` with a recent Power BI Desktop. If needed, enable Power BI Project / enhanced report format in File > Options and settings > Options > Preview features and restart.
3. Select Home > Refresh to load the embedded sample orders into the model. On a fresh copy, the visuals can be blank until this first refresh. No external CSV connection is required.
4. Use the six report tabs and filters (Year, Region, Category). Click chart marks to cross-filter. Use File > Save As to save a `.pbix` if desired.

## Report pages
1. Executive Overview
2. Sales Trends
3. Product Performance
4. Regional Sales
5. Customer Insights
6. Fulfillment & Returns

## Model
2,400 synthetic orders for 2024–2025; 22 columns, 14 DAX measures. Revenue, cost and profit are recognized only for delivered orders. Order count includes all statuses. Return and delivery rates use all orders as denominator. Ratings exclude non-delivered orders. Average order value uses delivered orders. Amounts are INR.

Sample CSV is included for inspection and portfolio reproducibility; model data is embedded. Header artwork consists of original retail-themed illustrations, not product photographs.

## Validation
Generated PBIP/PBIR and TMSL files were checked for JSON syntax, page/visual references and embedded-data integrity. A fresh GitHub checkout was opened in Power BI Desktop for Windows. Home > Refresh populated the Executive Overview; selecting 2024 changed the cards and charts, and clearing the filter restored the baseline (29.5% profit margin). The preview is a design approximation, not a screenshot of Power BI.
