Macro-regime-asset-analysis

Most portfolio trackers only show returns and risk: "here is my return, here is my volatility." That is static. The more useful question, the one fund managers and economists ask, is whether a portfolio holds up when the economy turns bad.

A portfolio that looks strong in good times but collapses in a recession has not been shown to be good. It has simply not been tested yet.

What I am trying to find out
Recession protection. When GDP growth slows, which assets protect the portfolio and which ones fall apart? (Unemployment is in the dataset but is not used to define regimes.)
Inflation hedging. When inflation runs high, does gold actually help, as it is widely claimed, or is that overrated?
Real diversification. Is the portfolio secretly one large bet on "the economy stays fine," or is it diversified against different economic outcomes?
The end deliverable
A dashboard where I can select a regime, such as Slowdown or High Inflation, and immediately see, across 8 assets:
which assets held their value and which fell apart,
average return and volatility in that regime,
how the assets correlate with each other in that regime.

Dashboard screenshot

How to use the workbook

The workbook is Excel_macro_driven_project_updated.xlsx. Open it in Excel. Formulas recalculate automatically when you open the file. If numbers look out of date, press Ctrl+Alt+F9.

1. Set your portfolio weights

Go to the Weights sheet.

Enter the share of your portfolio in each yellow cell, row 3 (B3:I3).
The assets are in this order: Nifty 50, Nifty Bank, Gold, Liquid Fund, USD/INR, Bitcoin, Nifty IT, Brent.
The weights must add up to 100%. Cell B5 shows "OK" when they do, and a warning when they don't.
The weights supplied in the file are an example portfolio. Replace them with your own.
2. Choose a regime

Go to the Dashboard sheet and click the dropdown in cell B23. Choose one of:

Expansion + Normal Inflation
Expansion + High Inflation
Slowdown + Normal Inflation
Slowdown + High Inflation
Slowdown (any): all months with slowing growth, regardless of inflation

Rows 43 onwards update to show the portfolio's results for the chosen regime. Rows 24 to 39 show individual asset results for the four specific regimes. They do not cover "Slowdown (any)".

3. Read the results

Dashboard, rows 43 to 46: the number of months in the regime, the portfolio's average monthly return and volatility, and its worst drawdown.

Dashboard, rows 49 to 59: a correlation matrix for the chosen regime. Values close to 1 mean two assets move together. Values near 0 mean they move independently.

Dashboard, chart to the right of row 42: the portfolio compared with the Nifty 50 over time.

Recession Summary sheet:

Rows 5 to 6: the two slowdown episodes, with start and end dates and the portfolio's return over each.
Row 8: the worst drawdown during any slowdown month.
Rows 15 to 23: which asset contributed most to the portfolio's result in slowdown months.
Rows 28 to 31: the portfolio compared with individual assets, by regime.
4. Check the sensitivity table

The Sensitivity (static) sheet shows how the results change when the GDP growth and inflation thresholds change. These values are fixed and do not update when you change the weights or the regime selector. They were calculated with the example weights.

How the workbook is built
Price and the macro sheets (GDP, CPI, Repo rate, Unemployment) hold the raw data.
Master monthly labels each month with its regime, based on year-on-year GDP growth (below 4% is a slowdown) and CPI inflation (above 6% is high inflation).
Returns calculates monthly returns, drawdowns, and the portfolio's returns (columns BA to BG).
regime analysis, Sharpe, and correlation summarise the results across the full period.
Notes
The regime analysis uses 112 months of data, from January 2017 to April 2026, because year-on-year growth needs 12 months of history.
Results are based on past data and are not forecasts.
Some results rest on very few months. The Slowdown + High Inflation regime has only 6 months.
Limitations I have disclosed
Small samples. Only 6 months fall in the stagflation-type regime. The Slowdown label also combines a sudden shock (COVID, where GDP fell 23.1% year-on-year in the quarter starting April 2020) with milder slowdowns.
Hand-chosen thresholds. The 4% and 6% cut-offs were chosen by me. A threshold sensitivity table shows that some results change materially at nearby values.
Same-month data. GDP and CPI are released with a lag, so using them in the month they describe overstates how well the model would have worked in real time.
Historical, not predictive. These are past results from one 10-year period, not forecasts.


