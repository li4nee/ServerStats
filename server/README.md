<div align="center">

# ServerStats

### Know what your API is doing before your customers tell you.

An asynchronous, multi-tenant backend for collecting API events, exploring performance, and routing alerts.

[![Node.js 24](https://img.shields.io/badge/Node.js-24-339933?logo=node.js&logoColor=white)](#technology)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](#technology)
[![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](#technology)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](#quick-start)

<img src="docs/assets/serverstats-site-screenshot.png" alt="ServerStats homepage showing the monitoring dashboard preview" width="900" />

<sub>Live preview: [serverstats.space](https://www.serverstats.space)</sub>

[Quick start](#quick-start) · [How it works](#how-it-works) · [API overview](#api-overview) · [Configuration](#configuration)

</div>

---

## Monitoring, end to end

| ⚡ **Collect** | 📊 **Understand** | 🔔 **Respond** |
|---|---|---|
| Validate and queue API events quickly, without waiting for database writes. | Explore hourly trends, top endpoints, errors, latency, and raw request logs. | Route threshold alerts to Slack, Discord, email, or a webhook, with an incident feed. |

ServerStats serves multiple client applications from one deployment. Each tenant has its own users, API keys, alert rules, and retention policy.

## How it works

![ServerStats architecture: API events flow through RabbitMQ to background processing, storage, analytics, and alerts](docs/architecture.svg)

1. **Ingest:** `POST /api/v1/ingest` validates a write-enabled API key and event, applies per-key rate limiting, then publishes to RabbitMQ.
2. **Process:** A separate consumer deduplicates events, stores raw hits in MongoDB, and updates hourly endpoint metrics in PostgreSQL.
3. **Explore:** Analytics endpoints combine PostgreSQL aggregates with MongoDB logs for trends, endpoint drilldowns, and CSV exports.
4. **Alert:** A worker checks rules against recent metrics and sends notifications when a threshold fires outside its cooldown.

Retries use backoff; exhausted or poison messages go to a dead-letter queue. Circuit breakers help prevent repeated calls to struggling dependencies.

## Quick start

**You’ll need** Docker Compose and `make`. Create a local `.env` first with the Postgres, MongoDB, Redis, RabbitMQ, and pgAdmin settings used by the containers. The file is git-ignored.

```bash
make up
```

Check that the API is healthy:

```bash
curl http://localhost:5000/health
```

Stop the stack with `make down`. For hot reload during development, use `make up-dev` and `make down-dev`.

| Local service | Address |
|---|---|
| ServerStats API | `http://localhost:5000` |
| Health check | `http://localhost:5000/health` |
| RabbitMQ management | `http://localhost:15673` |
| pgAdmin | `http://localhost:8081` |

### Send a test event

Use a write-enabled API key created for your client:

```bash
curl -X POST http://localhost:5000/api/v1/ingest \
  -H 'content-type: application/json' \
  -H 'x-api-key: YOUR_API_KEY' \
  -d '{
    "serviceName": "payments",
    "endpoint": "/v1/charge",
    "method": "POST",
    "statusCode": 200,
    "latencyMs": 84
  }'
```

## API overview

| Route | Purpose |
|---|---|
| `/api/v1/ingest` | Receive API hit events (API key) |
| `/api/v1/analytics` | Overview, endpoint metrics, logs, and exports |
| `/api/v1/alerting` | Manage alert rules and view incidents |
| `/api/v1/auth` | Dashboard user authentication |
| `/api/v1/admin/clients` | Tenant, user, and API key administration |
| `/api/v1/audit-logs` | Review administrative activity |

Dashboard sessions use JWTs in httpOnly cookies. Ingest keys are tenant-scoped and carry separate read/write permissions. Client users can also be assigned granular dashboard permissions.

## Technology

| Role | Tools |
|---|---|
| API | Node.js 24 · TypeScript · Express 5 · Zod |
| Queue and workers | RabbitMQ · separate event consumer and alerting worker |
| Storage | MongoDB for raw events and tenant data · PostgreSQL for hourly metrics |
| Coordination | Redis for rate limits, caching, and idempotency |
| Runtime | Docker Compose · multi-stage, non-root production containers |

## Configuration

Environment variables are validated when the app starts. In production, set real values for `JWT_SECRET`, `POSTGRES_PASSWORD`, and `API_KEY_HMAC_SECRET`; there are no development fallbacks for these secrets. The full schema and defaults are in [`global.config.ts`](src/shared/config/global.config.ts), and Compose also needs the database, RabbitMQ, and pgAdmin credentials referenced in [`docker-compose.yml`](docker-compose.yml).

The health check returns `503` if MongoDB, PostgreSQL, or RabbitMQ is unavailable. Redis is reported in non-production responses but is non-fatal because rate limiting is designed to fail open.

<details>
<summary><strong>Developer commands</strong></summary>

| Command | Purpose |
|---|---|
| `npm run dev` | Run the API with hot reload |
| `npm run dev:consumer` | Run the event consumer with hot reload |
| `npm run dev:alerting` / `npm run dev:dlq` | Run the alerting or dead-letter worker locally |
| `npm run build` | Compile TypeScript into `dist/` |
| `npm run lint` / `npm run typecheck` | Check style and TypeScript types |
| `npm run migrate` / `npm run migrate:down` | Apply or revert PostgreSQL migrations |
| `npm run sync-indexes` | Sync MongoDB indexes with model definitions |

</details>

<details>
<summary><strong>Project structure</strong></summary>

```text
src/modules/      auth, clients, ingest, processor, analytics, alerting, audit
src/shared/       config, middleware, database and queue connections, resilience
docs/             architecture source and rendered diagrams
scripts/          migrations, deployment, index sync, and load-test utilities
```

Modules follow `routes → controllers → services → repos`, wired through small dependency containers.

</details>
