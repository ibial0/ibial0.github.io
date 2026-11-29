# Spot CTR — Binance Spot Campaign Tracker

A single-page tracker for Binance **spot trading campaigns**: which campaigns are live, what they pay,
what they cost you in fees, and when the reward deadline closes. Published at **https://spotctr.online**.

## What it does

| Area | Purpose |
| --- | --- |
| Featured campaigns | The live campaign set, filterable by status, reward type and chain |
| Ending soon | Campaigns whose reward deadline is closest, so you do not miss a claim |
| Reward board | What each campaign pays, in one comparable view |
| My dashboard | The campaigns you joined, with your own progress against each one |
| Cost calculator | Trading fee versus expected reward, so a campaign can be judged before joining |
| Add new campaign | A form that appends a campaign to the shared list |
| Community chat | Campaign discussion attached to the same record |

## How it is built

There is no build step and no bundler: `index.html` is the application, deployed as-is by GitHub Pages.

- **Hosting** — GitHub Pages on the `main` branch, custom domain `spotctr.online` (see `CNAME`).
- **Data** — Firebase Realtime Database (compat SDK 9.23), so campaign rows and chat are shared between visitors.
- **Prices** — CoinGecko public API for the values used by the reward board and the cost calculator.
- **Caching** — `localStorage` keeps the last known campaign set, so a slow or failed fetch does not empty the page.
- **Entry point** — `index.html`; every style and script for the app is inlined in that file.

## Local preview

```bash
git clone https://github.com/ibial0/ibial0.github.io.git
cd ibial0.github.io
python -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` straight from disk also works, but a local server is closer to the deployed origin.

## Deployment

Push to `main`. GitHub Pages publishes the new commit within a minute or two; the `CNAME` file keeps the
custom domain attached, so no DNS change is needed for a normal update.

## Disclaimer

Spot CTR is an independent tracker. Campaign terms, deadlines and reward rules are set by Binance and can
change without notice — always confirm the current terms on Binance before committing trading volume.
