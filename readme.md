# CrowdSec Enterprise Docker Stack — Full Professional Setup

> A complete, modular, production-ready Docker Compose stack to run CrowdSec with: NGINX, Firewall bouncer, CrowdSec Console (self-hosted), Elastic SIEM (Elasticsearch + Kibana), Loki + Grafana, Prometheus + Alertmanager, and logging/metrics pipelines. Carefully documented so anyone can clone and deploy — and learn how to configure CrowdSec like an expert.

---

## Table of Contents

1. Overview & Goals
2. Repository layout (what you'll clone)
3. Design principles & best practices
4. Service configs (CrowdSec, Bouncers, NGINX, Filebeat/Vector/Promtail, ELK, Loki/Grafana, Prometheus, Alertmanager)
5. How to deploy (step-by-step)
6. Post-deploy checklist & verification commands
7. Advanced tuning & production hardening
8. README (copyable to repo root)
9. Appendix: useful commands & troubleshooting

---

## 1 - Overview & Goals

This project gives you an opinionated but modular Docker Compose configuration that:

- Runs CrowdSec agent to analyze logs and produce decisions.
- Self-hosts a CrowdSec Console (for centralized decision visibility & management).
- Exposes bouncers to apply decisions to your firewall (iptables/nft), NGINX, or other targets.
- Collects logs and events into Elastic (Elasticsearch + Kibana) as SIEM, and into Loki + Grafana for log exploration.
- Scrapes CrowdSec and system metrics with Prometheus; visualizes in Grafana.
- Sends actionable alerts with Prometheus Alertmanager (Slack + Email).
- Uses modular configuration: each piece lives in `./config/<service>` and can be replaced/extended.

---

# CrowdSec Enterprise Docker Stack

This repository contains a production-oriented, modular Docker Compose stack to deploy CrowdSec with SIEM, logging, monitoring and alerting.

## Quickstart

1. Copy `.env.example` to `.env` and edit secrets.
2. Edit `config/*` files to match your paths and endpoints.
3. `docker compose up -d`
4. Visit Grafana, Kibana, Prometheus and CrowdSec Console (ports in `.env`).

## Components included

- CrowdSec (agent)
- CrowdSec Console (self-hosted)
- Firewall Bouncer
- NGINX (reverse proxy)
- ElasticSearch + Kibana (SIEM)
- Loki + Grafana (logs & dashboards)
- Prometheus + Alertmanager (metrics & alerts)
- Filebeat/Promtail (log shipping)

## Structure

See repository layout in the docs.

## Contributing

Add your own custom scenarios under `config/crowdsec/scenarios/` and parsers in `parsers/`.

## Notes

- This project is a template. Review security and pin image versions before production.
- For multi-node ES, use dedicated volumes and resources.

## Appendix: Useful commands & troubleshooting

### Check containers

```bash
docker compose ps
```

### Verify CrowdSec is running

```bash
docker compose exec crowdsec cscli hub update
docker compose exec crowdsec cscli scenarios list
docker compose exec crowdsec curl -s http://localhost:6060/metrics | head
```

### Check Prometheus targets

Open `http://<host>:${PROMETHEUS_PORT}` -> Status -> Targets. You should see `crowdsec:6060`, `firewall-bouncer`, etc.

### Check Kibana

`http://<host>:${KIBANA_PORT}` -> create index patterns `filebeat-*` if using Filebeat

### Check Grafana

`http://<host>:${GRAFANA_PORT}` -> login with admin and password from `.env`

- Update cscli hub

  ```bash
  docker compose exec crowdsec cscli hub update
  ```

- List active decisions

  ```bash
  docker compose exec crowdsec cscli decisions list
  ```

- Import custom scenario

  ```bash
  docker cp config/crowdsec/scenarios/my-scenario.yaml crowdsec:/etc/crowdsec/scenarios/
  docker compose exec crowdsec cscli decisions load
  ```
