# Perihelion — Meteora LP screener

A free screener for **Meteora DLMM** and **DAMM v2** pools on Solana.

Most LP screeners show you what passes.
Perihelion shows **why the others were rejected** — every rejected pool keeps its reason instead of collapsing into a yes/no.

**Live:** https://perihelion.tradescout.trade/?utm_source=github&utm_medium=directory&utm_campaign=readme

---

## What it does

- Screens DLMM and DAMM v2 pools against **18 configurable controls** (thresholds and toggles) plus **8 hard checks**.
- Keeps a **rejection reason** per pool: blacklist, quote asset, TVL/MCap anomaly, freeze authority, unverified clone, RugCheck score, active fee scheduler, wash volume.
- **RWA earnings calendar** — distributions move price and can push an LP position out of range.
- **Telegram alerts** — volume spikes, price leaving your range, TVL drain, a new top pool, RWA earnings reminders.
- Built-in **Jupiter swap**, so checking a pool and acting on it are one flow.
- No wallet needed to look. EN / UK interface.

Full filter reference: [`docs/FILTERS.md`](docs/FILTERS.md).

## Why rejections are the interesting data

Two pools can both pass a TVL filter and be completely different risks. One is a verified token with thousands of holders trading against SOL; the other is an unverified clone with a freeze authority, rotating volume between two wallets to fake yield.

A single green checkmark hides that difference. A rejection reason does not — and it also tells you what you traded away when you lowered a threshold.

## Links

| | |
|---|---|
| Screener | https://perihelion.tradescout.trade/?utm_source=github&utm_medium=directory&utm_campaign=readme |
| Guides (DLMM, DAMM v2) | https://meteora.tradescout.trade/?utm_source=github&utm_medium=directory&utm_campaign=guides |
| Telegram (EN) | https://t.me/perihelion_lp |
| Telegram (UA) | https://t.me/perihelion_ua |

## What this repository is

Documentation, filter reference, changelog and the **feedback channel** for the screener.

It does **not** contain the application source. The screener is a hosted single-page app; this repo is the public reference for what it does and how to report problems with it.

## Feedback

The most useful thing you can report: **a filter that rejects pools you would actually take, and why.** That is how thresholds get calibrated.

- Open an issue → *Filter feedback*.
- Or write in the Telegram channel.

## Disclaimer

Not financial advice. An LP position in a passing pool can still lose money to impermanent loss, and no filter set removes risk. Data comes from the Meteora DLMM / DAMM v2 Data API, RugCheck, Finnhub and the Telegram Bot API.

---

© 2025–2026 TradeScout. Perihelion is proprietary software. This repository contains documentation only; the screener source code is not open-source. Documentation may be quoted with attribution and a link.

