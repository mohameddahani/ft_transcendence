# Network architecture

The stack is split into **five Docker networks**, one per responsibility, so a compromised or misbehaving container can only reach what its job requires. Two of the networks are `internal: true`, which means containers on them have **no route to the internet**.

## Overview

```mermaid
flowchart LR
  user([Browser])
  ext([Discord / Sepolia RPC / LLM APIs])

  subgraph proxy["proxy (entry point)"]
    nginx["nginx<br/>8080 / 8443"]
  end

  subgraph app["app (business logic)"]
    fe["frontend<br/>owner-portal"]
    be["backend"]
    ai["ai"]
    bc["blockchain"]
  end

  subgraph data["data (internal, no egress)"]
    db[("PostgreSQL")]
    redis[("Redis")]
    jobs["migrate / db-roles<br/>(one-shot)"]
  end

  subgraph backup["backup (internal, no egress)"]
    bk["backup<br/>pg_dump + cron"]
  end

  subgraph monitoring["monitoring"]
    prom["Prometheus"]
    am["Alertmanager"]
    graf["Grafana"]
    gatus["Gatus"]
    exp["exporters<br/>node, nginx, postgres, redis"]
  end

  user -->|HTTPS| nginx
  nginx --> fe
  nginx --> graf
  nginx --> gatus
  fe --> be
  be --> db
  be --> redis
  be --> ai
  be --> bc
  ai --> db
  bc --> db
  bk --> db
  jobs --> db
  prom --> exp
  prom --> am
  graf --> prom
  exp -.-> db
  exp -.-> redis
  gatus -.->|health checks| be
  gatus -.-> db
  gatus -.-> redis
  am --> ext
  gatus --> ext
  bc --> ext
  ai --> ext
```

Dotted arrows are read-only observation (metrics scraping or health checks). Solid arrows are application traffic.

## Who is on which network

| Service | proxy | app | data | backup | monitoring |
|---|:-:|:-:|:-:|:-:|:-:|
| nginx | ✓ | | | | |
| frontend, owner-portal | ✓ | ✓ | | | |
| backend | | ✓ | ✓ | | |
| ai | | ✓ | ✓ | | |
| blockchain | | ✓ | ✓ | | |
| db (PostgreSQL) | | | ✓ | ✓ | |
| redis | | | ✓ | | |
| db-roles | | | ✓ | | |
| backup | | | | ✓ | |
| prometheus, alertmanager, node-exporter | | | | | ✓ |
| grafana | ✓ | | | | ✓ |
| nginx-exporter | ✓ | | | | ✓ |
| postgres-exporter, redis-exporter | | | ✓ | | ✓ |
| **gatus** | ✓ | ✓ | ✓ | | ✓ |
| cert-generator | `network_mode: none` (no network at all) | | | | |

## What each network is for

| Network | Purpose | Internet access |
|---|---|---|
| `proxy` | The only network nginx is on. Carries browser traffic to the services nginx exposes (frontend, owner-portal, Grafana, Gatus). | Yes |
| `app` | Application tier: web apps talk to the backend, and the backend talks to the AI and blockchain services. | Yes (the blockchain service needs the Sepolia RPC, the AI service needs its LLM provider) |
| `data` | Database and cache. Only the services that read or write data are attached. | **No** (`internal: true`) |
| `backup` | A private link between `db` and the `backup` container. Nothing else can reach it. | **No** (`internal: true`) |
| `monitoring` | Metrics and alerting. Prometheus scrapes exporters here, Grafana queries Prometheus, Alertmanager sends alerts. | Yes (Alertmanager and Gatus must reach Discord) |

## Why it is built this way

- **nginx is the only door in.** It sits alone on `proxy`. It can reach the frontends, Grafana, and Gatus, but it has no route to the database, Redis, or the backend.
- **The database cannot leak out.** `data` is internal, so even a fully compromised Postgres or Redis container cannot open a connection to the internet.
- **Browser-facing containers cannot touch the data tier.** The frontend is on `proxy` and `app`, but not `data`. Reaching the database means going through the backend.
- **Backups use a dedicated, isolated link.** `db` is the only other member of `backup`, and the backup container has no internet access, so dumps cannot be sent out. They are written only to the backup volume.
- **Monitoring is separated from the application.** Exporters are the bridge: each is on `monitoring` (where Prometheus lives) and on `data` (where the thing it measures lives). Prometheus itself never joins `data`.
- **The certificate generator has no network.** It only writes files to a volume.

## Gatus: the one deliberate exception

Gatus is on every network **except `backup`**. This is on purpose, and it is the widest access in the stack, so the reasoning is written down here.

- **Why it needs the access:** a status page that only trusts exporters hides real failures. Being on `app` and `data` lets Gatus test each service directly (HTTP on the backend, TCP on `db:5432` and `redis:6379`) instead of reading a metric from an exporter that may itself be healthy while the service is not.
- **Why not `backup`:** the backup container is not checked over the network. Its health is verified through the backup files and the restore procedure (`devops/docs/db-disaster-simulation.md`), so no network path is needed.
- **Why it stays safe:**
  - Gatus only makes outbound checks. Nothing listens on its network interfaces except its own status page on port 8080.
  - Its port is not published to the host. nginx proxies it on `status.localhost` only.
  - It holds no database credentials. TCP checks open a connection and close it.
  - Its internet access (needed for Discord alerts) comes from `proxy` and `monitoring`, which are not internal. Being attached to the internal `data` network does not change that.

> **Trade-off:** if Gatus is compromised, the attacker is on the `data` network and can reach Postgres and Redis (still needing their credentials). The mitigations above reduce that risk but do not remove it. A stricter alternative is to keep Gatus off `data` and read database health only through the exporters.

## How the checks work in practice

| Check | How | Path |
|---|---|---|
| Frontend, backend, blockchain, AI | HTTP request to the service's health endpoint | `app` |
| PostgreSQL | TCP connection to `db:5432` | `data` |
| Redis | TCP connection to `redis:6379` (Redis requires a password, so a TCP check only proves the port is open) | `data` |
| Prometheus, Grafana, Alertmanager | HTTP request to the health endpoint | `monitoring` |
| nginx | HTTPS request through the public entry point | `proxy` |
| Backups | not checked on the network | n/a |

## Traffic that is blocked by design

- Browser to backend, database, Redis, Prometheus, or any exporter.
- Frontend to database or Redis.
- Database, Redis, or the backup container to the internet.
- Anything to the backup container, apart from the database's connection to it.
- Prometheus, Alertmanager, and the exporters to the application tier.

## How to verify it

```bash
# data network is internal: this must fail
docker compose -p ft_transcendence -f devops/docker-compose.yml exec redis \
  sh -c 'wget -T 3 -qO- https://example.com || echo "blocked (expected)"'

# frontend must not resolve the database
docker compose -p ft_transcendence -f devops/docker-compose.yml exec frontend \
  sh -c 'getent hosts db || echo "no route to db (expected)"'

# list who is attached to a network
docker network inspect ft_transcendence_data \
  --format '{{range .Containers}}{{.Name}} {{end}}'
```
