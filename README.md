# Excel Revenue and Profit Analysis

## Project overview

This project is a Microsoft Excel course case study based on a fictional Adventure Works sales dataset. The goal was to prepare a financial worksheet for a management review by calculating purchase costs, shipping costs, total costs, retail prices, revenue, profit, and overall profit margin.

## Business task

The worksheet tracks products purchased and sold during the year. I created formulas that convert the source data into financial results management could use to review business performance.

## Calculations created

| Metric | Excel formula example |
| --- | --- |
| Purchase Cost | `=E4*F4` |
| Shipping Costs | `=F4*$P$1` |
| Total Costs | `=G4+H4` |
| Retail Price | `=(E4+$P$1)*1.5` |
| Revenue | `=K4*J4` |
| Profit | `=L4-I4` |
| Profit Margin | `=(L201-I201)/L201` |

The shipping rate uses the absolute reference `$P$1`, allowing the formula to be filled down without changing the rate cell.

## Results

- Overall profit: **$37,533,159.87**
- Overall profit margin: **33.33%**
- The formulas were applied across 197 product rows using Excel Autofill.

## Skills demonstrated

- Microsoft Excel formulas and calculations
- Relative and absolute cell references
- Autofill and consistent formula application
- Cost, revenue, profit, and profit-margin analysis
- Currency and percentage formatting
- Basic financial-data validation

## Completed worksheet

![Completed Excel revenue analysis](screenshots/completed-revenue-analysis.png)

## Files

- `Adventure-Works-Revenue-Analysis.xlsx` — completed workbook with formulas
- `screenshots/completed-revenue-analysis.png` — screenshot of the completed analysis

## Note

This is a guided educational case study completed for skills development. Adventure Works is a fictional company used in Microsoft training materials.
