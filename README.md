# Fed Rate Decisions and Emerging-Market Currency Response

This project examines whether US Federal Reserve policy-rate decisions move
emerging-market (EM) currencies in the days right after the announcement, and
whether EM currencies react more strongly than the broad US dollar index
(DXY).

## Question

When the Fed hikes, standard reasoning says the dollar strengthens and EM
currencies weaken; when it cuts, the reverse. Does this actually show up in a
short window around each decision — and do EM currencies move more than DXY
itself?

## Data & Tools

- **Fed dates:** FRED series `DFEDTARU` (federal funds target upper limit).
  Taking `diff()` isolates the dates the rate actually changed and separates
  hikes from cuts. Dates shifted back one day to match the announcement.
  Sample: 20 hikes, 11 cuts (2015–2025).
- **Currencies / index:** USD/BRL, USD/ZAR, USD/INR, USD/MXN, and DXY via
  Yahoo Finance. TRY excluded (its structural depreciation would swamp any
  event effect).
- **Tech stack:** Python, pandas, fredapi, yfinance, sqlite3, scipy,
  matplotlib.

## Method

For each rate-change event, the cumulative currency return over a 3-day
window (decision day + 2) is computed, then tested against zero with a
one-sample t-test (`ttest_1samp`). This is done for each currency, an
equal-weighted EM basket, and DXY, separately for hikes and cuts.

## Result (short version)

The EM basket shows a nominally significant reaction to both hikes and cuts,
but in the **opposite direction** to theory — and it does not survive a
correction for multiple comparisons. DXY shows no reliable reaction at all.
The honest reading is a weak signal, not strong proof: over the decision-day
window there is no clean, theory-consistent effect, which is most consistent
with Fed decisions being priced in before they are announced. The one durable
observation is that EM currencies move somewhat more than DXY around
decisions.

## How to run

1. Run `fetch_data.py` once to download the data and build the SQLite
   database. (Requires a free FRED API key in a `.env` file as `FRED_API_KEY`.)
2. Run `analysis.py` to reproduce the tests, the ranking, and the chart.

## Files

- `fetch_data.py` — pulls Fed dates (FRED) and currency/DXY data (yfinance),
  writes them to SQLite.
- `analysis.py` — reads from the database, computes event-window returns,
  runs the tests, ranks the currencies, and builds the chart.
- `functions.py` — helper functions for reshaping the currency series and
  computing window returns.
- `report.md` — full write-up: methodology, findings, and interpretation.

See **[report.md](report.md)** for the full analysis and the limitations that
matter for reading these results.