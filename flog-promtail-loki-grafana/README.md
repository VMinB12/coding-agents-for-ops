# Flog + Promtail + Loki + Grafana Demo

This directory starts a complete local observability demo with one command.

- `flog` continuously generates synthetic JSON access logs.
- `promtail` tails those log files and forwards them to Loki.
- `loki` stores the logs locally.
- `grafana` comes up pre-provisioned with the Loki data source and a starter dashboard.

## Start

From this directory, run:

```bash
docker compose up
```

Then open:

- Grafana: http://localhost:3000
- Loki API: http://localhost:3100/ready
- Promtail metrics: http://localhost:9081/metrics

Grafana allows anonymous read-only access for the demo. If you want to edit dashboards, sign in with:

- Username: `admin`
- Password: `admin`

## What You Should See

Grafana auto-loads a dashboard named `Flog Traffic Overview` in the `Demo` folder. It includes:

- A live log stream from Loki.

If you want to explore manually in Grafana Explore, use this query:

```logql
{job="flog"}
```

## Stop And Reset

Stop the stack with:

```bash
docker compose down
```

Remove Grafana and Loki persisted data and start clean with:

```bash
docker compose down -v
```

## Customization


Consider adding the following panels to the Grafana dashboard for more insights:
- Request volume over time by HTTP status code.
- Current log throughput.
- Traffic mix by HTTP method.
