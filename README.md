# Equity Valuation & Investment Analysis — CBA, Wesfarmers & an ASX ETF

## Overview

A real-company equity research exercise completed for **MAF101 — Fundamentals of Finance** at Deakin University. The analysis evaluates two ASX-listed blue-chip stocks, **Commonwealth Bank of Australia (CBA)** and **Wesfarmers (WES)**, using the **iShares Core S&P/ASX 200 ETF (IOZ)** as a proxy for the broader Australian market. It also includes a macro-driven case study on the **S&P 500 Index** and a mortgage repayment/loan-structuring exercise, both part of the same assignment.

## Methodology

- **Risk & return profiling**: Daily expected return (`AVERAGE`) and risk (`STDEV.S`) were calculated for CBA, WES and IOZ from adjusted closing prices covering **1 July 2024 – 30 June 2025**, then annualized (return × 252 trading days; standard deviation × √252) and expressed as a risk/return ratio.
- **Beta (β) calculation**: Using IOZ as the market proxy, beta for each stock was derived from the correlation (ρ) between each stock's returns and the market's, combined with their respective standard deviations.
- **Dividend Discount Model (DDM)**: Applied as the theoretical framework for the S&P 500 case study, explaining how expected future dividends and the discount rate drive index-level price movements (e.g. the April 2025 tariff shock and subsequent recovery).
- **Loan amortization analysis**: Excel `PMT`/`PV` functions were used to compare an ordinary-annuity vs. annuity-due mortgage refinancing structure (BNZ vs. DBA bank conversion) and recommend the lower-cost option.

## Data Sources

Historical adjusted closing price data for the three ASX-listed instruments:
- `CBA.xls` — Commonwealth Bank of Australia
- `WES.xls` — Wesfarmers
- `IOZ.xls` — iShares Core S&P/ASX 200 ETF (market proxy)

## Key Conclusions

- CBA showed the highest expected annualized return (**40.52%**) at moderate annualized risk (**21.79%**), followed by WES (28.35% return, 20.21% risk) and IOZ (11.13% return, 13.45% risk).
- CBA (β ≈ 1.13) and WES (β ≈ 1.01) both moved roughly in line with or slightly more aggressively than the broader ASX market proxy.
- The report recommends CBA for investors seeking higher expected returns, but notes that **diversification is still advisable**, and suggests using a longer historical window (24 months) rather than 12 months for more stable long-term return forecasting.
- Separately, the loan-structuring case study recommended the annuity-due (quarterly) repayment option over the standard monthly option, based on lower total interest paid.

## Tools

- Microsoft Excel (financial functions: `PMT`, `PV`, `AVERAGE`, `STDEV.S`, `CORREL`) for financial modeling and valuation calculations
- Microsoft Word for the written report

## Repository Structure

```
analysis/
  report/             Final written report (DOCX + PDF)
  valuation-model/    Final Excel valuation workbook
data/                 Historical price data (CBA, WES, IOZ)
assets/               Key results tables (expected return, risk, beta)
```

## Author

Rafael Justin Rattu — Business Analytics, Deakin University

---
*This repository contains an academic exercise and is not financial advice.*
