# Stock Market Analysis Dashboard (Power BI)

An interactive 4-page Power BI dashboard comparing **Amazon, Apple and Google** stock performance from **January 2000 to March 2023**, covering price trends, trading volume, returns, volatility, moving averages and yearly performance.

![Dashboard demo](screenshots/dashboard_demo.gif)

## Pages

| Page | What it shows |
|---|---|
| **Overview** | Best performer, most volatile stock, highest average volume, 52-week high, normalized price trend, trading volume share (donut) and a company comparison table |
| **Amazon / Apple / Google** | Average volume, latest close, total return, average annual return, volume vs close by year, 50/200-day moving averages, price vs 52-week high, and a yearly performance table |

| Amazon | Apple | Google |
|---|---|---|
| ![Amazon](screenshots/02_amazon.jpg) | ![Apple](screenshots/03_apple.jpg) | ![Google](screenshots/04_google.jpg) |

## Key metrics (DAX)

- **Total Return %** and **Avg Annual Return %** (first vs latest close over the selected period)
- **Volatility**: standard deviation of daily open-to-close returns
- **MA 50 / MA 200**: 50- and 200-day moving averages of the close price
- **52W High**: highest close over the trailing period
- **Yearly Performance**: year close price, year high and yearly return %, calculated on real trading days (first and last trading day of each year)
- **Best Performer / Most Volatile / Highest Avg Volume**: dynamic `TOPN` measures that respond to the date filter

## Tools and techniques

- **Power BI Desktop**: Power Query for data cleaning, a DAX measure layer, and a date table related to the stock fact table
- **PBIP project format**: the report and model are saved as text (JSON/TMDL), so every change is tracked in Git
- Custom theme, gradient background, sidebar page navigation and icon KPI cards

## Project structure

```
AAG_Dashboard  Shubb.pbip            ← open this in Power BI Desktop
AAG_Dashboard  Shubb.Report/          ← report pages and visuals
AAG_Dashboard  Shubb.SemanticModel/   ← tables, relationships and DAX measures
data/                                 ← source CSVs (daily OHLCV prices)
screenshots/                          ← page previews
```

## How to open

1. Install **Power BI Desktop** (free, Windows).
2. Clone or download this repo.
3. Open `AAG_Dashboard  Shubb.pbip`.
4. In **Transform data → Data source settings**, point each source to the CSVs in the `data/` folder, then click **Refresh**.

## Data

Daily stock prices (Open, High, Low, Close, Adj Close, Volume) for Amazon, Apple and Google, plus Microsoft and Netflix, which are used in the model.

---
**Author:** Shubham Lakhwan · Data Analyst
