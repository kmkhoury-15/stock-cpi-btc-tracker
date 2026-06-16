# Markets × Policy

A single-page web app that reproduces your Python script in the browser: pick a **term label**, a **start/end date**, and a **CPI basis (YoY/MoM)**, and it plots

1. **Index performance** — S&P 500, Dow, NASDAQ, and Bitcoin, each rebased to its first close in the window, and
2. **Monetary policy & inflation** — the **Fed Funds Rate** (left axis, dark green) against **CPI change** (right axis, red), exactly like the dual-axis subplot in the script.

It runs **entirely client-side**, so it works on GitHub Pages with no server.

---

## Why the data source changed

GitHub Pages serves static files only — it can't run Python, `yfinance`, or `pandas_datareader`. Browsers also block direct calls to Yahoo Finance and FRED (CORS). So the app pulls the same quantities from **[Alpha Vantage](https://www.alphavantage.co/)**, which is CORS-enabled and covers everything with one free key:

| Script (Python) | This app (Alpha Vantage) |
|---|---|
| `^GSPC`, `^DJI`, `^IXIC` via yfinance | `SPY`, `DIA`, `QQQ` daily closes (editable) |
| `BTC-USD` | `DIGITAL_CURRENCY_DAILY` (BTC/USD) |
| `FEDFUNDS` (FRED) | `FEDERAL_FUNDS_RATE` monthly |
| `CPIAUCSL` (FRED) | `CPI` monthly |

**Caveats** (also listed in the page footer): the free tier returns *unadjusted* closes and uses ETF proxies, so figures track the indices closely but won't match a dividend-adjusted index to the basis point. `QQQ` follows the Nasdaq-100, not the full Composite — swap it for `ONEQ` in the **Advanced** panel if your key supports it.

---

## Get a free API key

1. Go to <https://www.alphavantage.co/support/#api-key>.
2. Request a key (instant, free).
3. Paste it into the **API key** field. It's stored only in your browser, and each series is cached for 12 hours, so changing the term/dates/CPI basis costs **no** additional requests. The free tier has a small daily request cap — the cache is what keeps you under it.

---

## Deploy to GitHub Pages

1. Create a new repository (e.g. `markets-policy`).
2. Add **`index.html`** to the repository root. (`README.md` is optional.)
3. In the repo: **Settings → Pages → Build and deployment → Source: _Deploy from a branch_**, branch `main`, folder `/ (root)`, **Save**.
4. Wait ~1 minute; your app is live at `https://<your-username>.github.io/<repo>/`.

For a root-level site, name the repo `<your-username>.github.io` and it serves at `https://<your-username>.github.io/`.

### One-liner from this folder

```bash
git init
git add index.html README.md
git commit -m "Markets × Policy dashboard"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
# then enable Pages in repo Settings
```

---

## Local preview

It's a static file — just open `index.html`, or serve it:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

---

## Features

- Synchronized crosshair across both panels with a live readout strip (date + every series value).
- Toggle any series via its legend.
- Downloadable CSV of the aligned, computed data — the analog of the DataFrames the script returned.
- Graceful, specific errors for a missing/invalid key, rate limits, bad symbols, and empty ranges.

For research and education only. Not investment advice.
