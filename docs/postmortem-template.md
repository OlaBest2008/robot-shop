# Blameless Postmortem — <Incident Title>

- **Date:** YYYY-MM-DD
- **Severity:** SEV-1 / SEV-2 / SEV-3
- **Duration:** HH:MM UTC – HH:MM UTC (XX min)
- **Alert(s) Fired:** `RobotShopServiceDown` / other
- **SLO Impact:** XX min used of 432 min/month (99.0% error budget)

## Summary
One or two sentences on what failed, impact, and how service was restored.

## Timeline (UTC)
- **HH:MM** — Failure introduced / alert fired / triage / mitigation / resolved.

## Root Cause
Technical reason for the failure (systems and config, not blame).

## Evidence
- **Metrics:** Grafana/Prometheus changes.
- **Logs:** Loki query and key lines.
- **Traces:** Jaeger Trace ID / failing span.

## Action Items
- [ ] Action 1 (Owner / Target date)
