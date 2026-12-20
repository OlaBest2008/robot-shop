# SLO & Error Budget Policy — Stan's Robot Shop

## Scope
Covers `web`, `catalogue`, `cart`, and `payment` in `robot-shop` on AKS.

## SLIs
- **Availability (primary):** Share of minutes over 30 days where all 4 deployments have >= 1 ready replica and `cart`/`payment` respond on `/metrics`.
- **Latency (supporting):** Nginx `$request_time` p95/p99 from `web` logs in Loki (target: p95 < 1.5s, excluding `/api/shipping/cities/*`).
- Note: `payment` calls `https://paypal.com/` by default, returning `403` to `load-gen` from Azure; those external `403`s are excluded from availability errors.

## SLO & Error Budget
- **Target:** **99.0%** availability over 30 days (43,200 min).
- **Error budget:** **1.0%** = **432 min (7.2 hours)** per 30 days.

## Policy
- **> 50% left (> 216 min):** Normal deploys continue.
- **25%–50% left (108–216 min):** Pause non-critical changes; review trends.
- **< 25% left (< 108 min):** Freeze features; prioritize stability fixes.
- **0% left:** Halt non-emergency releases until corrective actions are done.
