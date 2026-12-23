# Filter reference

Every pool is evaluated against the controls below. Thresholds are yours to set — the screener does not ship a single "recommended" preset, because the right floor depends on position size and how actively you manage.

Source of truth: the `FILTERS`, `BOOLS` and `CHECK_TIPS` definitions in the running build.

---

## 1. Thresholds (15)

| Control | Unit | What it checks |
|---|---|---|
| Min TVL | $ | Minimum pool liquidity. In small pools price is easy to manipulate, your share becomes too large, and a rug is simpler. |
| Min MCap | $ | Minimum market cap of the base token. Filters out micro caps where one wallet can move price. |
| Min holders | count | Low holder count means concentration and dump risk. |
| Min pool age | hours | Most rugs happen in the first hours to days. Note: pool age, not token age. |
| Fee/TVL 24h min | % | Lower bound of daily yield (24h fees / TVL). Below it, fees do not cover IL and risk. |
| Fee/TVL 24h max | % | Ceiling. Absurd values usually mean dust TVL, wash trading, or a pool just before a rug. |
| Vol/TVL min | × | No volume, no fees. |
| Vol/TVL max | × | Turnover many times liquidity often means wash trading by bots. |
| Bin step min | bp | DLMM: small step is more precise, but price leaves the range more often. |
| Bin step max | bp | 100+ suits very volatile tokens: wider coverage, less precision. |
| DAMM lock LP min | 0–1 | Share of TVL locked permanently in DAMM v2. `0.3` = 30%. `0` disables the check. |
| Trend 4h/24h min | ratio | `(Fee/TVL 4h × 6) / Fee/TVL 24h`. Below 0.5 activity is fading, above 1.5 it is heating up. `0` disables. |
| Spike min | × | `1h volume × 24 / 24h volume`. `3` = the last hour was three times the average. `0` disables. |
| Min Safety | 0–100 | Composed safety score: verification, freeze, holders, MCap, age, launchpad, wash, locked LP. |
| Pages ×1000 | count | How many pages of 1000 pools (by volume) to fetch per pool type. |

## 2. Toggles (3)

| Control | Behaviour |
|---|---|
| Verified only | Requires a verified token (Meteora / Jupiter data). |
| Freeze for RWA | Allows an active freeze authority **only** for recognized RWA issuers — tokenized equities carry it as a compliance requirement. Everything else with an active freeze authority is always rejected. |
| Block anti-sniper fee | DAMM v2: drops pools with an active fee scheduler. While the schedule runs, displayed fees and APR are temporarily inflated. |

## 3. Hard checks (always on)

These are not configurable, and each produces its own rejection reason code.

| Code | Rule |
|---|---|
| `blacklist` | Official Meteora blacklist (scams, exploits, clones). |
| `quote` | The pair must contain SOL, USDC, USDT, PYUSD or an LST. Token-to-token pairs are a common manipulation surface. |
| `tvlmcap` | Pool TVL above 80% of the token's market cap — structurally odd, often a sign of an inflated price. |
| `freeze` | Active freeze authority outside recognized RWA: the issuer can freeze tokens inside your position. |
| `verified` | Unverified token — clone risk, including ticker and "xStock"-style naming. |
| `rwa` | RWA recognition by issuer rules (address / name). |
| `rug` | RugCheck score ≤ 40 with no danger-level risks. |
| `feesched` | Active fee scheduler (DAMM v2) inflating fees and APR. |

---

**Total: 18 configurable controls + 8 hard checks.** Any public claim about the filter set should match this page, not marketing copy.
