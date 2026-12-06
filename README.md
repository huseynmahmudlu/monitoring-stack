# monitoring-stack

Prometheus, Alertmanager and Grafana in Docker Compose for watching a Linux server and a few
HTTP endpoints. Grafana comes up with the datasource and a dashboard already provisioned, so
there is nothing to click through after `docker compose up`.

```
node-exporter, blackbox -> prometheus -> alertmanager -> telegram / email
                              |
                              +-> grafana
```

## Run it

```bash
cp .env.example .env      # set the grafana password
docker compose up -d --wait
```

| Service | URL |
|---|---|
| Grafana | http://localhost:3000 (admin / password from `.env`) |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |

Ports are bound to 127.0.0.1. On a real server put Grafana behind nginx with TLS and keep
Prometheus and Alertmanager closed.

## What is monitored

- the host through node-exporter: CPU, memory, disk, network, uptime
- URLs through blackbox-exporter: up or down, response time, days left on the certificate
- Prometheus and Alertmanager themselves

To watch more URLs add them under the `blackbox` job in `prometheus/prometheus.yml` and reload:

```bash
curl -X POST localhost:9090/-/reload
```

## Alerts

| Alert | When | Severity |
|---|---|---|
| InstanceDown | a target is not scraped for 2m | critical |
| DiskAlmostFull | under 15% free for 10m | warning |
| DiskFull | under 5% free for 5m | critical |
| HighMemoryUsage | over 90% for 10m | warning |
| HighCpuUsage | over 90% for 15m | warning |
| EndpointDown | probe fails for 2m | critical |
| CertExpiresSoon | under 14 days left | warning |

Alertmanager sends critical alerts to the `oncall` receiver and repeats them every hour,
everything else goes to `default` every 4 hours. When a host is down its warnings are muted,
you only get the InstanceDown.

The receivers are empty so no tokens end up in git. There is a Telegram example in
`alertmanager/alertmanager.yml`, the bot token goes in a file next to it and is not committed.

## CI

The `check` job runs `promtool check config`, the alert rule unit tests in
`prometheus/tests/alerts_test.yml`, `amtool check-config` with two routing tests, and validates
the dashboard JSON.

The `stack` job starts everything with compose and checks that all targets are up, both rule
groups are loaded, every probe succeeds, and Grafana has the datasource and the dashboard.

Run the rule tests locally:

```bash
docker run --rm -v "$PWD/prometheus:/p:ro" -w /p/tests --entrypoint promtool \
  prom/prometheus:v3.5.0 test rules alerts_test.yml
```

## TODO

- Loki for logs
- scrape node-exporter on other servers over a private network
