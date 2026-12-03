# Runbook: HighErrorRate

**Severity:** page. **Fires when:** more than 2 % of the requests of `lab14-app` end with 5xx for 1 minute,
and the app gets more than 0.5 requests per second (so one error on a quiet app does not page anybody).

## What it means

Users get errors right now. On `/api/orders` a 503 means "database timeout".

## Impact

Every failed request is a user who did not get the list of orders. At 10 % errors, one request in ten fails.

## What to check, in this order

1. **How bad, since when.** Grafana, dashboard "lab14 — RED", panel "Errors — 5xx ratio". In Prometheus:
   ```promql
   job:http_errors:ratio_rate1m{job="lab14-app"}
   sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))
   ```
2. **Which route and which status.** The second query above: today it was `/api/orders`, `503`.
3. **What the failing requests say.** Grafana, Explore, Loki:
   ```logql
   {service="lab14-app"} | json | status >= 500
   {service="lab14-app"} | json | level="ERROR" | msg != "request"
   sum by (status) (count_over_time({service="lab14-app"} | json [5m]))
   ```
   Take one `request_id` and search it: `{service="lab14-app"} |= "<request_id>"` shows the whole story of that request.
4. **Did something change?** A new version or a new setting just before the errors started:
   ```bash
   docker compose ps                                 # restarted recently?
   docker compose logs --since 10m lab14-app | grep chaos
   curl -s localhost:8000/version
   ```

## How to fix

- A bad release or config: roll it back. In this lab: `curl -s -X POST "localhost:8000/chaos?error_rate=0"`.
- The database (or another dependency) is slow: check it, then restart the app if it does not recover.
- Wait for `[RESOLVED] HighErrorRate` in the webhook output (1 to 2 minutes after the fix).

## Escalate to

The owner of the app (me, Arman). If the database is the cause: the database owner.
