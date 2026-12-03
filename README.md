# lab14-observability

Practice 14: a small Flask app with RED metrics and JSON logs, monitored by Prometheus,
Alertmanager, Grafana, Loki and Grafana Alloy. **Track B: Docker Compose.**

## Start

```bash
echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env    # .env is in .gitignore
docker compose up -d --build
docker compose ps                                           # 7 services, all Up
```

| UI | URL |
| --- | --- |
| App | http://localhost:8000/api/orders |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana (user `admin`, password from `.env`) | http://localhost:3000 |
| Loki API | http://localhost:3100 |

## What is where

| Path | What |
| --- | --- |
| `app/` | The app, its requirements and Dockerfile |
| `monitoring/prometheus.yml`, `rules.yml` | Scrape config, recording rules and alerts (incl. my `HighLatencyP95`) |
| `monitoring/alertmanager.yml` | Routing to the webhook, inhibition of symptoms while `AppDown` fires |
| `monitoring/loki.yml`, `config.alloy` | Log storage (7 days) and the log shipper |
| `monitoring/grafana/provisioning/` | Data sources and the dashboard provider |
| `dashboards/lab14.json` | The RED dashboard, as code (incl. my panel "p95 by route") |
| `runbooks/` | What to do when an alert fires |

## Stop

```bash
docker compose down -v
```
