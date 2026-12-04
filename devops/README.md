# DevOps

This folder holds everything needed to **build, run, secure, monitor, and recover** Sportium. The application code lives in the other top-level folders (`frontend/`, `backend/`, `AI/`, `block-chain/`, `owner-platform/`). This folder is what turns them into one running system.

Everything is started from the repository root with `make up`, which runs the Compose file in this folder.

## Table of contents

- [Responsibilities](#responsibilities)
- [Folder structure](#folder-structure)
- [Services](#services)
- [Networks](#networks)
- [Configuration](#configuration)
- [Common tasks](#common-tasks)
  - [Access](#access)
- [Database roles](#database-roles)
- [Monitoring and alerting](#monitoring-and-alerting)
  - [Monitoring versus the status page](#monitoring-versus-the-status-page)
- [Backups and recovery](#backups-and-recovery)
- [Security practices](#security-practices)
- [Documentation](#documentation)
- [Troubleshooting](#troubleshooting)

## Responsibilities

| Area | What it does |
|---|---|
| **Orchestration** | `docker-compose.yml` defines every service, its networks, health checks, start order, and volumes. |
| **Entry point and TLS** | nginx is the only public entry point. It terminates HTTPS and routes requests to the right service. |
| **Network isolation** | Five Docker networks keep each service limited to what it needs to reach. |
| **Database setup** | One-shot containers run migrations and seed data, then apply least-privilege database roles. |
| **Monitoring and alerting** | Prometheus, exporters, Grafana, and Alertmanager collect metrics, show dashboards, and send alerts to Discord. |
| **Status page** | Gatus checks every service and shows a public status page. |
| **Backups and recovery** | A dedicated container takes scheduled `pg_dump` backups and restores them on demand. |
| **Configuration** | `.env.example` is the single source of truth for shared settings and secrets. |

## Folder structure

```
devops/
├── backup/             # Scheduled backups (cron) and the restore script
├── backups/            # Backup files (not committed)
├── monitoring/
│   ├── alertmanager/   # Alert routing to Discord
│   ├── gatus/          # Status page and service checks
│   ├── grafana/        # Provisioned datasource and dashboards
│   └── prometheus/     # Scrape config and alert rules
├── nginx/              # Reverse proxy and TLS
│   ├── conf.d/
│   └── nginx.conf
├── postgres/           # Database roles
│   ├── roles/          # SQL scripts, one per role
│   └── apply-roles.sh  # Applies the role scripts after migrations
├── redis/              # Redis configuration
├── .env.example        # Shared settings and secrets
└── docker-compose.yml
```

## Services

| Group | Services | Purpose |
|---|---|---|
| **Entry** | `nginx`, `cert-generator` | Reverse proxy and TLS. The self-signed certificate is generated automatically (it covers `localhost` and `status.localhost`). |
| **Application** | `frontend`, `owner-portal`, `backend`, `ai`, `blockchain` | The Sportium applications. |
| **Data** | `db` (PostgreSQL), `redis` | Persistent data and a cache for data that is read often. |
| **Setup jobs** | `cert-generator`, `db-roles` | Run once at startup: generate self-signed certificates, create the database roles. |
| **Backups** | `backup` | Scheduled `pg_dump` and restore. |
| **Monitoring** | `prometheus`, `alertmanager`, `grafana`, `node-exporter`, `nginx-exporter`, `postgres-exporter`, `redis-exporter` | Metrics, dashboards, and alerts. |
| **Status** | `gatus` | Health checks and the status page. |

## Networks

The stack uses five networks, one per responsibility. Two are `internal`, which means containers on them cannot reach the internet.

| Network | Purpose | Internet |
|---|---|---|
| `proxy` | nginx and the services it exposes | Yes |
| `app` | Application tier: frontends, backend, AI, blockchain | Yes |
| `data` | PostgreSQL and Redis | **No** |
| `backup` | Private link between `db` and `backup` | **No** |
| `monitoring` | Prometheus, Alertmanager, Grafana, exporters | Yes |

Gatus is on every network except `backup`, so it can check services directly. The full explanation, membership table, and diagram are in [`docs/network-architecture.md`](../docs/network-architecture.md).

## Configuration

Settings and secrets live in `devops/.env`, created from `.env.example` by the `./setup-env` script at the repository root. The script fills secrets with random values, never overwrites an existing value, and tells you about required values you still need to provide.

| Variable | Description |
|---|---|
| `HTTP_PORT`, `HTTPS_PORT` | Host ports published by nginx (they map to 80 and 443 in the container) |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | The database and its administrative user |
| `AI_DB_USER`, `AI_DB_USER_PASSWORD` | Read-only role used by the AI service |
| `REWARDS_DB_USER`, `REWARDS_DB_PASSWORD` | Role that can create and update `membership_rewards` but cannot delete |
| `REDIS_PASSWORD` | Redis password |
| `GRAFANA_*` | Grafana admin credentials and public URL |
| `DISCORD_WEBHOOK_URL` | **Required.** Where Alertmanager and Gatus send alerts |
| `BACKUP_SCHEDULE` | Cron expression for backups (default: `0 2 * * *`, every day at 02:00) |
| `NEXT_PUBLIC_GYMTOKEN_ADDRESS`, `NEXT_PUBLIC_FORWARDER_ADDRESS` | **Required.** Deployed smart contract addresses |

Values shared between services are defined once here, and the connection URLs (for example `DATABASE_URL`) are built from them in `docker-compose.yml`, so they cannot drift apart.

> `.env` files are never committed. Only `.env.example` is tracked.

## Common tasks

Run commands from the repository root. `make` with no arguments lists every available command.

```bash
# build and start the whole stack
make up

# stop the whole stack
make down

# show logs of each service
make logs

# follow the logs of one service
docker compose -p ft_transcendence -f devops/docker-compose.yml logs -f backend

# stop the whole stack and remove all persistent data
make clean

# check that everything is healthy
make ps
```

### Access

| Service | URL |
|---|---|
| Application | `https://localhost:<HTTPS_PORT>` |
| Owner platform | `https://localhost:<HTTPS_PORT>/owner-portal` |
| Grafana | `https://localhost:<HTTPS_PORT>/grafana` |
| Status page | `https://status.localhost:<HTTPS_PORT>` |

The certificate is self-signed, so the browser shows a warning the first time. Grafana is reachable only through nginx and has no anonymous access and no sign-ups.

## Database roles

Database access follows least privilege. Each role is a SQL script in `postgres/roles/`, applied by `postgres/apply-roles.sh` after the migrations. Names and passwords come from environment variables, so nothing is hardcoded.

| Role | Access |
|---|---|
| Application user (`POSTGRES_USER`) | Full access, used by the backend |
| AI read-only role | `SELECT` on only the tables and columns the AI service needs |
| Rewards writer role | `SELECT`, `INSERT`, `UPDATE` on `membership_rewards`; no `DELETE` |

## Monitoring and alerting

- **Prometheus** scrapes metrics from the host, nginx, PostgreSQL, and Redis through exporters, and evaluates the alert rules.
- **Alertmanager** routes alerts to Discord.
- **Grafana** is provisioned automatically with its datasource and dashboards from `monitoring/grafana/`, so a fresh start needs no manual setup.
- Alert rules check each exporter's own metric (`pg_up`, `redis_up`, `nginx_up`) as well as the scrape's `up`. A service can fail while its exporter keeps running, and `up` alone would not catch it.

### Monitoring versus the status page

The two answer different questions.

| | Prometheus, Grafana, Alertmanager | Gatus |
|---|---|---|
| Question | *Why* is it slow or failing? Trends over time | *Is it up* right now? |
| Audience | Engineers | Anyone who needs to know the current state |
| Data | Detailed metrics and history | Pass or fail for each service |

## Backups and recovery

- The `backup` container runs `pg_dump` in custom format (`-Fc`) on the `BACKUP_SCHEDULE` and writes dated files to `backups/`.
- It sits on the isolated `backup` network, with no internet access, so a backup cannot be sent out.
- The restore script uses `pg_restore` to rebuild the database from a chosen dump.
- Always check a backup before trusting it: `pg_restore -l <file>` should list `TABLE` entries, and the file should not be suspiciously small.

The recovery procedure and a full test (add data, destroy it, restore, verify) are in [`docs/db-disaster-simulation.md`](../docs/db-disaster-simulation.md).

## Security practices

- nginx is the only service reachable from outside, and it is the only one on the `proxy` network alone.
- The database and Redis are on an internal network with no route to the internet.
- Secrets are generated randomly, kept in `.env`, and never committed.
- Services use least-privilege database roles.
- Images are built as multi-stage builds that run as a non-root user.
- Redis requires a password and runs with protected mode on.
- Grafana has local credentials only, no anonymous access, and no sign-ups.

## Documentation

| Document | Content |
|---|---|
| [`docs/network-architecture.md`](../docs/network-architecture.md) | Network design, membership, and traffic rules |
| [`docs/db-disaster-simulation.md`](../docs/db-disaster-simulation.md) | Backup, restore, and the disaster recovery test |
| [`docs/monitoring-stack.md`](../docs/monitoring-stack.md) | Monitoring stack design, metrics, alerting, status page system |

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| A container exits right after `make up` | Run `docker compose ... logs <service>`. A missing required value in `.env` is the most common cause. Run `./setup-env` again. |
| Ports already in use | Change `HTTP_PORT` and `HTTPS_PORT` in `devops/.env`, then `make up` again. |
| Browser certificate warning | The certificate is self-signed. Accept it. |
| `status.localhost` does not open | Add `127.0.0.1 status.localhost` to `/etc/hosts`. |
| No alerts in Discord | Check `DISCORD_WEBHOOK_URL` in `devops/.env`. |
| A restore leaves the database empty | The dump contains no tables. Check `pg_restore -l <file>` and that the backup service uses the same `POSTGRES_DB` as the backend. |
