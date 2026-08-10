# Sector Risk-Return Analysis: A SQL Window Functions Approach

## Summary

This study compares the risk (return volatility) and return of five sectors 
— Technology, Energy, Consumer/Retail, Finance, and Healthcare — using ten 
US-listed stocks (two per sector) over the period January 2025 to June 
2026. Daily returns were calculated directly inside SQL using the `LAG()` 
window function, then aggregated by sector. Healthcare showed the most 
favorable risk-return profile (lowest volatility, above-average return), 
while Technology showed the opposite (highest volatility, below-average 
return) — a result that runs against the common assumption that higher 
risk comes with higher return.

## Motivation

Comparing risk and return across sectors is a basic but important exercise 
in portfolio and risk analysis: it helps investors understand which parts 
of the market rewarded risk-taking over a given period, and which did not. 
This project also served as an opportunity to move core calculations — 
particularly daily return computation — from pandas into SQL, using window 
functions, which are common in real-world data and risk analytics work.

## Data & Methodology

I selected ten stocks across five sectors: AAPL and MSFT (Technology), XOM 
and CVX (Energy), WMT and COST (Consumer/Retail), JPM and BAC (Finance), 
and JNJ and PFE (Healthcare). Daily closing prices from January 2025 to 
June 2026 were pulled from Yahoo Finance and stored in a local SQLite 
database, along with a separate table mapping each ticker to its sector.

Daily returns were calculated inside SQL using the `LAG()` window function, 
partitioned by ticker and ordered by date, so that each stock's return 
series was computed independently:

```sql
(Price - LAG(Price) OVER (PARTITION BY Ticker ORDER BY Date))
  / LAG(Price) OVER (PARTITION BY Ticker ORDER BY Date) AS daily_return
```

The price/return table was then joined with the sector lookup table on 
ticker, and returns were aggregated by sector using `GROUP BY`, producing 
the mean daily return and standard deviation (volatility) for each sector.

## Findings

| Sector | Mean Daily Return | Volatility (Std. Dev.) |
|---|---|---|
| Energy | 0.00103 | 0.01593 |
| Healthcare | 0.00092 | 0.01384 |
| Finance | 0.00075 | 0.01598 |
| Technology | 0.00064 | 0.01801 |
| Consumer/Retail | 0.00057 | 0.01499 |

![Risk vs Return by Sector](risk_return_scatter.png)

The scatter plot above places each sector by its volatility (x-axis) and 
average daily return (y-axis). Healthcare stands out with the most 
favorable combination: the lowest volatility of any sector alongside an 
above-average return. Energy delivered the highest average return, but 
with volatility close to the middle of the group. Technology stands out 
in the opposite direction: it had the highest volatility of all five 
sectors, yet one of the lowest average returns. Consumer/Retail had the 
lowest average return of the period.

## Interpretation & Limitations

The results run counter to the common assumption that higher risk is 
compensated with higher return. Healthcare delivered a strong return with 
the least volatility, while Technology took on the most volatility for a 
below-average return. This does not mean the general risk-return 
relationship is wrong — over longer horizons and larger samples, it tends 
to hold more consistently — but it illustrates that the relationship can 
break down over shorter, specific periods, and that realized outcomes can 
differ meaningfully from theoretical expectations.

This study has several limitations. First, the sample covers a single, 
relatively short period (about a year and a half) and only two stocks per 
sector, so the results may reflect the specific companies chosen or 
period-specific events rather than a general sector-level pattern. Second, 
volatility here is measured only as the standard deviation of daily 
returns; it does not distinguish between upside and downside volatility, 
which may matter more to a risk-averse investor. Third, no adjustment was 
made for company size, dividends, or broader market movements, all of 
which could influence the comparison across sectors.