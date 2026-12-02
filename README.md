# Financial Models

Equity valuation models in Excel: discounted cash flow (DCF) analysis, three-statement builds, WACC, trading comps and sensitivity tables.

Part of **Independent Financial Modeling Projects** (May 2024 – Present):

- Built 5–7 year unlevered DCF models for large-cap tech and industrial companies, comparing implied value to the market price to form buy / hold / sell views.
- Built full three-statement models (income statement, balance sheet, cash flow, debt and equity schedules) for equity pitches to The Green and White Fund (MSU).
- Ran WACC × terminal growth, WACC × exit multiple, growth × margin and beta × risk-free sensitivity tables to define a defensible per-share value range.

**All five models were refreshed on 12/2/2026** with prices as of the 12/1/2026 close, a 5.05% 10-year Treasury yield, Damodaran's 4.62% implied equity risk premium (12/1/2026), and the latest SEC filings. Each was recalculated in Excel with zero formula errors.

## Index

| Model | Company | Method | Price (12/1/26) | Implied value (base case) | Upside / (downside) |
|---|---|---|---|---|---|
| [MU DCF.xlsx](MU%20DCF.xlsx) | Micron Technology (MU) | 7-year unlevered DCF (FY27–FY33), bull / base / bear scenarios, 12.2% WACC | $731.58 | $733 (bull $1,108 / bear $447) | +0% |
| [GOOGL DCF.xlsx](GOOGL%20DCF.xlsx) | Alphabet (GOOGL) | 5-year DCF (FY27–FY31), perpetuity growth primary, exit-multiple cross-check, trading comps, 10.5% WACC | $299.98 | $180 (exit multiple $380, comps $280) | (40%) |
| [AAPL DCF.xlsx](AAPL%20DCF.xlsx) | Apple (AAPL) | 5-year DCF (FY27–FY31), 20x exit multiple primary, perpetuity cross-check, trading comps, 10.0% WACC | $351.19 | $227 (perpetuity $150, comps $208) | (35%) |
| [NKE DCF.xlsx](NKE%20DCF.xlsx) | Nike (NKE) | Three-statement model (FY22A–FY29E) + DCF, 9.1x peer EV/EBITDA exit, bottom-up beta, 9.3% WACC | $36.27 | $24.64 (comps $17.58) | (32%) |
| [FIX DCF.xlsx](FIX%20DCF.xlsx) | Comfort Systems USA (FIX) | Three-statement model (2021A–2028E) + DCF, 14.5x EV/EBITDA exit, bottom-up beta, 10.5% WACC | $1,222.06 | $1,389 | +14% |

## Model notes

- **MU** – Thesis: HBM / AI memory supercycle. FY2026 revenue was $133.2B at a 74.6% operating margin. The live case is selected on the DCF tab (Bull / Base / Bear drivers on the Scenarios tab). The Base case keeps guidance-level FY2027, then models a ~22% revenue decline in FY2029 as new cleanroom capacity lands. Also includes a "what's priced in" block (market-implied terminal growth is ~2.4%), an exit-multiple cross-check and a WACC × g grid. Tabs: DCF, Executive Summary, Scenarios, WACC, Income Statement, Cash Flow Statement.
- **GOOGL** – Historicals come from SEC filings through Q3 2026, with FY2026E = 9 months actual + Q4E. Bear / base / bull selector. The equity bridge includes $139B of net cash, $128B of non-marketable equity stakes and a Q4 2026E stub cash flow. The key debate is the AI capex cycle: the 2026 guide is $195–205B and FCF was negative in Q3. At today's price the market implies ~6% perpetual growth. Tabs: Summary (with valuation-range chart), DCF, WACC, Comps, Financials.
- **AAPL** – Rebuilt from my Green and White Fund applicant case study (FS26). It now uses FY2026 10-K actuals, five projection years, named mega-cap comps and a corrected net-cash bridge ($56.8B net cash). Apple trades at ~30x TTM EBITDA vs. a ~17x peer median. Tabs: Summary, DCF, WACC, Comps, Financials.
- **NKE** – Green and White Fund financial-modeling exercise. Full three-statement build with segment revenue, working capital, capex, intangibles, equity and a debt schedule that has a circularity switch. FY2027E sits inside the company's guidance (revenue down high-single digits, adjusted EPS $1.15–$1.35). Notes & Sources tab included.
- **FIX** – Green and White Fund equity pitch (December 2026). Three-statement model on FactSet historicals, with backlog-driven growth (Q3 2026 backlog $17.8B, +90% y/y), a bottom-up WACC from five specialty-contractor peers, and an exit-multiple × WACC data table. Notes & Sources tab included.

## Conventions

- Blue = hardcoded input, black = formula, green = link to another tab. $ in millions except per-share data.
- Each workbook records its sources and a dated refresh log on its Summary, Executive Summary or Notes & Sources tab.
- Market data sources: Yahoo Finance and other quote pages (dated on each tab), the CBOE 10-year Treasury yield index (^TNX), Damodaran Online (ERP), SEC EDGAR filings and FactSet (Green and White Fund models).

*These models are personal / educational work, not investment advice.*
