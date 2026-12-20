# Blameless Postmortems — Stan's Robot Shop (AKS)

## Incident 1: `catalogue` Availability Drill (`RobotShopServiceDown`)

- **Date:** 2026-12-20
- **Severity:** SEV-2 (planned fault-injection drill)
- **Duration:** ~2 min (exact scale-down command timestamp not separately recorded; both `[FIRING]` and `[RESOLVED]` posted at 22:40 UTC / 23:40 WAT)
- **Alert(s) Fired:** `RobotShopServiceDown` (`severity=critical`, `namespace=robot-shop`)
- **Notification Channel:** Slack `#all-olabest` (`Robot Shop Alerts`)
- **SLO Impact:** ~2 min used out of 432 min/30 days (99.0% availability SLO) = **0.46%** of the monthly error budget (~430 min remaining)

### Summary
`catalogue` was scaled down to `0` replicas to test Prometheus alert evaluation, Alertmanager routing, and Slack delivery end to end. Prometheus detected the unavailable deployment, Alertmanager fired and resolved the alert in Slack with a runbook link, and the pod rolled back up cleanly.

### Timeline (UTC / WAT)
- **21:55 UTC (22:55 WAT)** — Slack Incoming Webhook app (`Robot Shop Alerts`) connected to `#all-olabest`.
- **22:08 UTC (23:08 WAT)** — Alertmanager finished loading the Slack config with `slack-webhook-secret` mounted.
- **22:33 UTC (23:33 WAT)** — Direct Alertmanager smoke test (`RobotShopSlackTest`) posted `[FIRING]` to `#all-olabest`.
- **22:34 UTC (23:34 WAT)** — Prometheus API confirmed `RobotShopServiceDown` was `inactive`/`ok` and `kube_deployment_status_replicas_available{deployment="catalogue"}` equaled `1`.
- **~22:38 UTC (~23:38 WAT)** — Scaled `catalogue` deployment to `0` replicas to trigger `RobotShopServiceDown` (`for: 1m`).
- **22:40 UTC (23:40 WAT)** — `[FIRING] RobotShopServiceDown` posted to `#all-olabest` with summary `Robot Shop service catalogue is down` and runbook link. Also auto-resolved `RobotShopSlackTest`.
- **22:40 UTC (23:40 WAT)** — Scaled `catalogue` back to `1` replica; `[RESOLVED] RobotShopServiceDown` posted after rollout recovery.

### Root Cause
Intentional fault injection (`kubectl scale deploy catalogue -n robot-shop --replicas=0`) for observability verification.

### Evidence
- **Metrics / Alerting:** Prometheus loaded `robot-shop-alerts` (`RobotShopServiceDown`, `RobotShopTargetDown`, `RobotShopPodRestarting`), read `kube_deployment_status_replicas_available`, and forwarded firing/resolved states to Alertmanager.
- **Notifications:** Slack screenshot in `#all-olabest` captures `[FIRING]` and `[RESOLVED]` messages for both `RobotShopSlackTest` and `RobotShopServiceDown`, including the link to `docs/runbook.md#alert-robotshopservicedown`.
- **Recovery:** `kubectl get pods -n robot-shop` confirmed `catalogue` returned to `1/1 Running` with `0` restarts alongside the other 11 app pods and `load-gen`.

### Action Items
- [x] Verify end-to-end Alertmanager-to-Slack delivery (`slack-webhook-secret` excluded from Git).
- [x] Align `docs/runbook.md` headings (`## Alert: RobotShop...`) with the `#alert-robotshopservicedown` anchor in alert annotations.
- [ ] Add a dedicated `payment` SLO breach rule if a tighter per-service threshold (e.g., 99.9%) is needed later.

---

## Incident 2: `load-gen` `OOMKilled` Restarts

- **Date:** Discovered and fixed prior to 2026-12-20 (exact first-crash UTC timestamp not archived)
- **Severity:** SEV-3 (synthetic load generator only; core storefront stayed available)
- **Impact / Frequency:** 6 container restarts (exit code `137`) prior to the memory limit increase; `0` restarts over the following 21h+ run
- **Alert(s) Fired:** None (occurred before Slack alerting was connected)
- **SLO Impact:** **0 min (0%)** — `load-gen` is outside the 4-service SLO scope (`web`, `catalogue`, `cart`, `payment`)

### Summary
The `load-gen` pod repeatedly hit its memory limit and was killed by the kernel OOM killer while querying large shipping city responses. Increasing its memory limit eliminated the crashes.

### Root Cause
Responses from `/api/shipping/cities/*` (such as `/api/shipping/cities/in`, ~4.78 MB) exceeded the pod's original `256Mi` memory limit during load generation, triggering exit code `137` (`OOMKilled`).

### Evidence
- **Pod Status:** 6 restarts with exit code `137` before the fix; after raising the limit, `load-gen-f9ccbc574-lzsvt` stayed `1/1 Running` with `0` restarts for `21h`.
- **Related Observability Note:** `payment` logs and Jaeger traces (`POST /pay/anonymous-410`) also showed external `403` responses from `https://paypal.com/` when called from Azure; those external `403`s are tracked separately from internal availability failures.

### Action Items
- [x] Raise `load-gen` memory limit from `256Mi` to `512Mi`.
- [x] Document the `512Mi` requirement and external PayPal `403` behavior in `README.md` and `docs/slo-error-budget.md`.
- [x] Add `RobotShopPodRestarting` alert rule to catch repeated restarts earlier.
- [ ] Consider paginating or capping `/api/shipping/cities/*` payload size in the application if moving beyond demo use.
