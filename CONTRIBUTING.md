# Contributing

This repository is the public reference and feedback channel for the Perihelion screener. The application source is not published here, so code pull requests are not applicable.

## The most useful contribution: filter feedback

Thresholds are calibrated by disagreement, not by consensus. If a filter rejects a pool you would actually take, that is a real signal.

Open an issue with **Filter feedback** and include:

1. **Which control** — the exact label from [`docs/FILTERS.md`](docs/FILTERS.md), e.g. `Vol/TVL max (wash)`.
2. **Direction** — too strict (rejects good pools) or too loose (lets bad ones through).
3. **A concrete pool address** and, if you can, the value the screener showed for it.
4. **Why** — what makes that pool acceptable in your view: holder distribution, locked liquidity, issuer reputation, your position size and range.

A report that names a pool, a control and a reason can be acted on. "Filters are too strict" cannot.

## Bug reports

Use **Bug report** for: a pool rendered with wrong data, a rejection reason that contradicts the shown values, broken layout, or a link that 404s. Include the URL (with UTM parameters if the bug is about attribution).

## Out of scope

- Requests to hide or downgrade a hard check (`blacklist`, `quote`, `rug`) — these are product decisions, not settings.
- Requests for trading signals, price predictions, or "which pool will pump".
- Anything that requires sharing a private key or seed phrase. We will never ask for one.

## Language

English or Ukrainian. Issues in either are fine.
