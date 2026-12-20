# Incident Runbook — Stan's Robot Shop

## First 2 Minutes
1. Acknowledge the Slack alert and log the start time (UTC).
2. Run `kubectl get pods -n robot-shop` and `kubectl get events -n robot-shop --sort-by='.lastTimestamp' | tail -n 20`.
3. Open `Robot Shop - RED & Service Health` in Grafana.

## Alert: RobotShopServiceDown
1. Inspect: `kubectl describe deploy <service> -n robot-shop`
2. Restore if scaled to 0: `kubectl scale deploy <service> -n robot-shop --replicas=1`
3. Check logs: `kubectl logs -n robot-shop deploy/<service> --tail=50` (and `--previous` if crashing).
4. Roll back bad changes: `kubectl rollout undo deploy/<service> -n robot-shop`

## Alert: RobotShopTargetDown
1. Check endpoints: `kubectl get endpoints cart payment -n robot-shop`
2. Test `/metrics`: `kubectl exec -n robot-shop deploy/<service> -- sh -c 'curl -sI http://localhost:8080/metrics || wget -qSO- http://localhost:8080/metrics' | head -n 10`
3. Check labels: `kubectl get servicemonitors -n monitoring`

## Alert: RobotShopPodRestarting
1. Check exit reason: `kubectl describe pod -n robot-shop -l service=<service> | grep -E "State:|Reason:|Exit Code:|OOM"`
2. Query Loki: `{namespace="robot-shop", service="<service>", level=~"error|warn"}`
3. Check Jaeger traces in Grafana Explore for failing `payment` spans.
