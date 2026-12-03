# Runbook: AppDown

**Severity:** page. **Fires when:** Prometheus cannot scrape `lab14-app` for 30 seconds
(`up == 0`), or there is no target at all (`absent(up{job="lab14-app"})`).

## What it means

The app does not answer at all. Every user gets an error. While it fires, Alertmanager **inhibits**
`HighErrorRate` and `HighLatencyP95`: they are only symptoms of the same problem.

## Impact

100 % of requests fail. This is the most urgent alert of the app.

## What to check, in this order

1. **Is the container running?**
   ```bash
   docker compose ps lab14-app
   docker compose logs --tail 50 lab14-app      # a crash, a Python traceback?
   ```
2. **What Prometheus sees.** http://localhost:9090, Status, Target health: is `lab14-app` DOWN, and what is the error?
   ```promql
   up{job="lab14-app"}
   ```
3. **Can I reach it myself?**
   ```bash
   curl -s localhost:8000/healthz
   ```
4. **Last logs before it stopped:**
   ```logql
   {service="lab14-app"}
   ```

## How to fix

- Stopped: `docker compose start lab14-app`.
- Crashes on start: read the logs, roll back the last change, `docker compose up -d --build lab14-app`.
- Check that `up{job="lab14-app"}` is 1 again and wait for `[RESOLVED] AppDown`.

## Escalate to

The owner of the app (me, Arman). If the whole machine or Docker is down: whoever runs the host.
