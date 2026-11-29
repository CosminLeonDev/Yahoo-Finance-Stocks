# Stock market dashboard in Power BI

An interactive Power BI report for following stocks and market indices: price and volume over time, technical indicators and the day's top gainers and losers, in one page that reads in seconds.

Built by [Cosmin Leon](https://leondata.eu), freelance senior Power BI & Microsoft Fabric consultant ([Leon Data](https://leondata.eu)).

![Stock market dashboard](https://github.com/user-attachments/assets/114a9928-d369-4a02-a236-974a0718a815)

## What it answers
- How are the main indices (NASDAQ Composite, S&P 500) moving today, and against the previous close?
- How has a stock moved over a chosen period, and is it inside or outside its normal range (Bollinger Bands)?
- Which stocks gained or lost the most today, and on what volume?

## How it is built
- **Power BI Project (PBIP)** with the semantic model in **TMDL** and the report in **PBIR**, so the model, the DAX and the layout are readable and reviewable on GitHub.
- **Star schema:** one fact table (`factStocks`) with daily prices and volume, dimensions for calendar, stocks (symbol, company, sector, industry), currency and period.
- **Power Query function** (`fnStockData`) that loads the price history for each symbol in `dimInputStocks` when the report is refreshed.
- **97 DAX measures** in a dedicated measure table: price changes, ranges, moving averages and Bollinger Bands, gainers and losers.
- **Report:** filter panel on the left with bookmarks (show, hide, reset), KPIs across the top, the candlestick chart with volume below.

```
Yahoo Finance chart API -> Power Query (fnStockData) -> factStocks + dimensions -> DAX measures -> report
```

## Run it
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Clone this repository and open `Yahoo Finance Stocks.pbip`.
3. Press **Refresh**. The data is downloaded from Yahoo Finance at that moment.
4. To follow other stocks, edit the list in `dimInputStocks` (Transform data).

## Data
The price data comes from Yahoo Finance when you refresh the report. **No market data is stored in this repository**: Yahoo Finance data is for personal use, so it is not redistributed here. The report is for learning and demonstration, not investment advice.

## Licence
Code and report definition: [MIT](LICENSE). Company names and logos belong to their owners.

---
More dashboards, articles and the dashboard standard I follow: **[leondata.eu](https://leondata.eu)** · [LinkedIn](https://www.linkedin.com/in/cosmin-leon/) · cosmin@leondata.eu
