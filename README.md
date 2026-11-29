# FMCG Sales Performance Dashboard (Power BI)

A monthly sales review for a UAE FMCG distributor. It answers three questions: are we on target, where is the gap, and what should we do before month-end? The dashboard is built in Power BI from simulated SAP SD billing extracts and SAP BW planning tables.

![Overview page](images/01_overview.jpg)

## The business question
Sales grew 7.2% on last year, yet the business is still below plan and below its margin target. Where is the gap: which channels, categories, SKUs, promotions and sales territories?

## Dataset
This is **synthetic data** for a fictional UAE distributor. It is **not** real company, customer or brand data.
- **SAP SD billing extracts:** 25 monthly CSV files (Nov 2024 – Nov 2026), about 240,000 invoice (F2) and credit-memo (G2) lines, with SAP field names (VBELN, KUNNR, MATNR, FKIMG, KZWI1, NETWR, WAVWR…)
- **Master data:** 1,200 outlets, 520 SKUs in 6 categories, 4 channels (Key Accounts, Traditional Trade, HoReCa, Wholesale), 5 regions and 20 sales executives
- **SAP BW-style tables:** monthly sales plan, a forecast taken on day 28 of each month, trade spend, a promotion calendar and SKU velocity targets
- **Documentation:** a data dictionary (SAP field, business name, SAP source table, BW InfoObject) and KPI definitions are included in the Excel workbook

## How it was built
- **Power Query:** the monthly CSVs are combined with "From Folder", so a new month is just a refresh. Technical SAP field names are renamed to business names, and data types are set.
- **Data model:** a star schema. Fact_Billing, Fact_Plan, Fact_Forecast and Fact_TradeSpend share conformed dimensions (Calendar, Channel, Category, Region) through 19 one-to-many relationships.
- **DAX:** around 40 measures, including:
  - time intelligence (SAMEPERIODLASTYEAR, DATEADD)
  - customer retention
  - SKU velocity
  - forecast accuracy
  - Pareto ranking
  - promotion ROI
  - traffic-light colour measures
- **Interactivity:** slicers are synced across all pages, and clicking any chart cross-filters the page.

## Pages
| Page | What it shows |
|---|---|
| Overview | 8 KPIs with traffic lights, revenue vs target, category mix, channel, margin and region |
| SKU & Pareto | Pareto curve, top 10 SKUs and bottom 10 SKUs for delisting review |
| Promotions | Promotion scorecard (uplift, extra discount, ROI) and sales uplift by promotion |
| Sales Team | Revenue and growth by sales executive, customers served, calls per day, strike rate |
| Forecast & Returns | Forecast vs actual by month, forecast accuracy by channel, returns by category and channel |
| About the data | Sources, model, measure definitions and key findings |

## Key findings (Dec 2025 – Nov 2026)
- **Net revenue:** AED 64.57M, up 7.2% on last year, but only **97.0% of target**. HoReCa is the only channel above plan.
- **Gross margin:** **26.0%** against a 28% target. Fragrance & Personal Care earns 36.2%, while Dairy & Chilled earns only 16.6%.
- **SKU concentration:** **187 of 520 SKUs (36%)** build 80% of revenue. The tail is mostly high-margin fragrance, so it should be bundled rather than delisted.
- **Promotions:** all 6 promotions lifted sales (up to +17.9%), but **none paid back** the extra discount.
- **Forecasting:** accuracy is **95.4%** overall. HoReCa is the least predictable channel at 92.6%.
- **Returns:** Traditional Trade and HoReCa return about **twice as much** as Key Accounts (4.3% and 4.0% vs 2.0%).
- **Territories:** two Traditional Trade territories are declining, SE-07 (−3.4%) and SE-09 (−2.3%).

## Recommendations
1. Protect the margin mix: push high-margin categories in channels that already over-deliver.
2. Approve promotions on contribution, not volume, and ask suppliers to co-fund the discount.
3. Review the SKU tail quarterly: bundle slow movers rather than delisting high-margin lines.
4. Run a mid-month gap review on the 10th and 20th, starting with the declining Traditional Trade territories.

## Files
| File | Description |
|---|---|
| `FMCG_Sales_Dashboard.pbix` | Power BI report (open with Power BI Desktop, which is free) |
| `FMCG_Sales_Performance_Dashboard.pdf` | All six pages as a PDF |
| `FMCG_Sales_Analytics_Data.zip` | The synthetic SAP SD billing CSVs plus the master and BW workbook with its data dictionary |
| `FMCG_Portfolio_Theme.json` | Power BI theme file |
| `images/` | Screenshots of each page |

To refresh the report on your own computer, unzip the data and update the folder path in Power Query (**Transform data → Data source settings**).

## Author
**Biji Chellappan**, Business & Data Analytics Professional
[LinkedIn](https://www.linkedin.com/in/biji-chellappan-801b0a24/) · [Portfolio](https://biji-sales-coordinator.netlify.app/)
