# Indian IT Sector — Financial Analysis and DCF Valuation Model

A complete financial analysis and DCF valuation model for 5 major Indian IT companies built in Microsoft Excel using real data from Screener.in.

---

## Companies Covered

TCS, Infosys, HCL Technologies, Tech Mahindra, Wipro

Data period: FY22 to FY25 (April 2021 – March 2025)

---

## What This Project Covers

**Financial Analysis**
- Revenue trends, net profit margins, and year-on-year growth
- 12 financial ratios: ROE, ROA, D/E ratio, Interest Coverage, Asset Turnover, FCF Conversion, P/E and more
- Cash flow analysis across Operating, Investing, and Financing activities
- Executive scorecard ranking all 5 companies across 9 KPIs

**Valuation Model**
- CAPM — Cost of equity using Ke = Rf + Beta x (Rm - Rf)
- WACC — Weighted Average Cost of Capital with tax shield
- Capex calculation from Net Block changes (True FCF = CFO - Capex)
- 5-year FCF projections under Bull, Base, and Bear scenarios
- DCF valuation with Terminal Value to get Intrinsic Value per Share
- Sensitivity analysis and break-even growth rate calculation

**Comparables Analysis**
- EBITDA build-up and margins
- Enterprise Value = Market Cap + Debt - Cash
- Multiples: EV/EBITDA, P/E, EV/Revenue, P/Sales, P/CFO, Price/Book
- Peer comparison with sector averages

---

## Workbook Structure — 14 Sheets

| Sheet | Purpose |
|---|---|
| Raw Data | Source data from Screener.in. Single source of truth for all calculations. |
| Income Statement | Revenue, margins, YoY growth — all via Excel formulas referencing Raw Data |
| Ratio Analysis | 12 ratios calculated via formulas |
| Cash Flow Analysis | CFO, CFI, CFF with 4-year totals and trend assessment |
| Scorecard | Head-to-head ranking using INDEX/MATCH and COUNTIF |
| Assumptions | All model inputs: Rf, Rm, Beta, growth rates, shares, terminal growth rate |
| CAPM Calculation | Cost of equity per company, linked to Assumptions |
| WACC Calculation | Full WACC with tax shield, linked to Assumptions and CAPM |
| FCF Projections | 5-year FCF forecast under 3 scenarios with discounted values |
| DCF Valuation | Terminal Value, Intrinsic Value per Share, Margin of Safety |
| Scenario Analysis | Bull/Base/Bear comparison, sensitivity table, break-even analysis |
| Dashboard | One-page KPI summary with charts |
| Executive Summary | Project overview, company findings, and workbook guide |
| Comparables | EV/EBITDA, P/E multiples, Capex analysis, combined verdict |

---

## Key Results — Base Case DCF

| Company | IV per Share (Rs) | Current Price (Rs) | Signal |
|---|---|---|---|
| TCS | 2,905 | 2,513 | Fairly Valued |
| Infosys | 1,906 | 1,296 | Undervalued |
| HCL Tech | 1,710 | 1,362 | Undervalued |
| Tech Mahindra | 919 | 1,337 | Overvalued |
| Wipro | 310 | 201 | Undervalued |

WACC range: 10.15% (TCS) to 12.27% (Tech Mahindra)

---

## How the Model Works

All analysis sheets are fully formula-driven. The only hardcoded values are in Raw Data (source values) and Assumptions (yellow input cells).

Change any yellow cell in Assumptions — growth rates, Beta, Rf, or terminal rate — and the entire model updates automatically across all 14 sheets.

Formula chain:
```
Raw Data  →  Income Statement, Ratio Analysis, Cash Flow, Scorecard
Assumptions  →  CAPM  →  WACC  →  FCF Projections  →  DCF Valuation  →  Scenario Analysis
```

---

## Data Source

- Source: Screener.in consolidated annual financials
- Period: FY22 to FY25
- Currency: Indian Rupees (Rs Crore)
- Retrieved: March 2026

---

## Tools and Techniques Used

- Microsoft Excel
- Cross-sheet formula references
- IF, INDEX, MATCH, COUNTIF, SUM, AVERAGE functions
- DCF valuation with terminal value
- CAPM and WACC
- Scenario and sensitivity analysis
- Comparable company multiples analysis

---

## Key Assumptions

| Parameter | Value | Source |
|---|---|---|
| Risk-Free Rate | 6.80% | India 10-Year Govt Bond, March 2026 |
| Market Return | 12.00% | Nifty 50 long-run average |
| Terminal Growth Rate | 4.50% | Approximate India long-run GDP growth |
| Base FCF Growth — TCS | 8% | Based on historical CFO CAGR |
| Base FCF Growth — Infosys | 10% | Based on historical CFO CAGR |
| Base FCF Growth — HCL Tech | 10% | Based on historical CFO CAGR |
| Base FCF Growth — Tech Mahindra | 8% | Recovery assumption post FY24 crash |
| Base FCF Growth — Wipro | 7% | Conservative given stagnant revenue |

---

## Limitations

- FCF is derived from CFO minus Capex. For higher precision, use actual capex line items from the cash flow statement.
- Beta values are approximations. Bloomberg or NSE data would give more accurate figures.
- Market prices are as of March 2026. Update the Assumptions sheet for current prices before using results.
- DCF is highly sensitive to the terminal growth rate. A 0.5% change in terminal growth can shift intrinsic value by 15-25%.

---

## Author

Jidiga Charan Reddy
B.Tech — Computer Science and Business Systems, VIT-AP University
