# Runbook: HighLatencyP95

**Severity:** ticket (look at it in working hours). **Fires when:** the p95 latency of `lab14-app`
(`job:http_request_duration_seconds:p95_1m`) is above 0.5 s for 1 minute.

## What it means

The slowest 5 % of the requests take longer than half a second. The app works, but users wait.

## What to check, in this order

1. Which route is slow (dashboard panel "p95 by route"):
   ```promql
   histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))
   ```
2. The slow requests in the logs:
   ```logql
   {service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"
   ```
3. Did something change (a release, a setting, `slow_ms` in the chaos switch)?

## How to fix

Roll back the change; in this lab `curl -s -X POST "localhost:8000/chaos?slow_ms=0"`. Check the dependency (database) if the app itself did not change.
