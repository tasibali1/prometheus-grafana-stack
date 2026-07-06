# prometheus-grafana-stack

Docker Compose monitoring stack: Prometheus for metrics and alerting rules, Grafana for dashboards, Alertmanager for routing alerts to Slack, plus node-exporter, cAdvisor, and blackbox-exporter for host, container, and HTTP endpoint metrics. Built for a single VM or small on-prem box, not a cluster.

## Quick start

```bash
cp .env.example .env
# edit .env and set a real GRAFANA_ADMIN_PASSWORD

docker compose up -d
```

Give it 20-30 seconds for Grafana to provision the datasource and dashboard on first boot. Then:

- Grafana: http://localhost:3000 (login with the user/password from `.env`)
- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093

The `Node Overview` dashboard is provisioned automatically and should show data as soon as node-exporter is scraped.

## Ports

| Service | Port | Purpose |
|---|---|---|
| prometheus | 9090 | Web UI, API, scrape target for itself |
| grafana | 3000 | Dashboards |
| alertmanager | 9093 | Alert UI, silences |
| node-exporter | 9100 | Host metrics (CPU/mem/disk/load) |
| cadvisor | 8080 | Per-container resource metrics |
| blackbox-exporter | 9115 | HTTP/TCP/ICMP probe results |

Only Prometheus, Grafana, and Alertmanager ports need to be reachable from outside the host in most setups - the exporters just need to be reachable by Prometheus over the `monitoring` network.

## Adding a scrape target

Static host/service targets: add a `static_configs` block under `scrape_configs` in `prometheus/prometheus.yml`, then reload:

```bash
curl -X POST http://localhost:9090/-/reload
```

(This works because Prometheus runs with `--web.enable-lifecycle`. No container restart needed.)

## Adding a blackbox HTTP target

Add an entry to `prometheus/targets/blackbox-http.yml`:

```yaml
- targets:
    - https://example.com/status
  labels:
    service: my-service
    env: prod
```

This file is picked up via `file_sd_configs` with a 30s refresh, so no reload is needed - just save the file.

## Alerting

Rules live in `prometheus/rules/node.yml` (instance down, CPU, memory, disk-will-fill) and `prometheus/rules/blackbox.yml` (probe failures, cert expiry). Alertmanager routes everything to a single Slack channel by default - see `alertmanager/alertmanager.yml`. Set the real webhook URL there before relying on this for anything (see Caveats).

## Grafana credentials

Default admin credentials come from `.env` (`GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`). There is no fallback baked into the compose file - if `GRAFANA_ADMIN_PASSWORD` isn't set, `docker compose up` will fail with a missing-variable error instead of silently starting with a default password. Change it in `.env`, not in the Grafana UI, or it'll revert on container recreation.

## Notes / Caveats

- Single-node Prometheus, local TSDB only. No `remote_write`, no long-term storage backend (Thanos/Mimir/Cortex). Retention is set to 15 days in `docker-compose.yml` - fine for a small box, not a substitute for real long-term storage if you need more history.
- Alertmanager silences and config are not backed up anywhere. If the `alertmanager-data` volume is lost, any active silences go with it. Same is technically true for Grafana's SQLite state (dashboards you edit in the UI but don't check into `grafana/dashboards/` won't survive a volume wipe).
- cAdvisor runs with `privileged: true` because that's the path of least resistance for reading full container/cgroup stats on most distros. If that's not acceptable in your environment, look at cAdvisor's docs for the specific device/capability list instead of blanket privileged mode - it's more setup work but avoids handing the container root-equivalent access to the host.
- node-exporter's rootfs is mounted at `/host/root` read-only with `--path.rootfs` set accordingly. Some filesystem collectors still don't play perfectly with all container runtimes/mount namespaces - if you see weird or duplicate filesystem entries in the disk panels, check `node_filesystem_*` labels before assuming the underlying host is actually the problem.
- Only one Slack receiver is configured. No PagerDuty/Opsgenie escalation path, no on-call rotation logic. Fine for a small team watching one channel, not enough for anything with a real on-call requirement.
- The `Node Overview` dashboard is intentionally small (5 panels). It's not trying to be a general-purpose node-exporter dashboard - if you need per-core CPU breakdowns, network panels, or per-mountpoint disk detail, extend it or import the full community node-exporter dashboard from grafana.com instead.
- Grafana's own `/metrics` endpoint is scraped by Prometheus but nothing alerts on it yet - there's a scrape job, no rules.
- No TLS anywhere in this compose file. Every service listens on plain HTTP. If this ever needs to be exposed beyond localhost/a private network, put a reverse proxy in front of it rather than trying to bolt TLS onto each container individually.
