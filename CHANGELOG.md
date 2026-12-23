# Changelog

Notable changes to the hosted screener. Dates are deployment dates.

## 4.0.0 — current

Initial public build: DLMM + DAMM v2 screening, rejection reasons, RWA earnings calendar, Telegram alerts, built-in Jupiter swap, EN/UK interface.

### 2026-12-23
- Telegram links are now language-aware: `perihelion_ua` for the Ukrainian interface, `perihelion_lp` for English.
- Footer and hero Telegram CTAs emit `tg_click` analytics events with channel and placement.
- Copy fix: removed the "works 24/7 with the tab closed" promise from the Telegram CTA. Alerts are a product feature; the CTA now says so without overclaiming.

### 2026-12-22
- Social preview rebuilt: `og:image` 1200×630 served as PNG with width/height/alt, full `twitter:*` set, canonical and `hreflang` for en/uk.
- Removed machine-translated Spanish and Russian UI bundles (`es.js`, `ru.js`) — the interface is EN/UK only.
- Analytics: Umami with custom events; swap and token-check events named consistently (`swap_success`, `token_check`), queued until page load.
- Campaign attribution: all four UTM parameters captured and forwarded with events; first-touch value kept separately.
- `robots.txt` and `sitemap.xml` added; cache headers set to immutable for versioned assets.
- Hero converted to a semantic intro block; unverified "99%" claim removed from metadata.
