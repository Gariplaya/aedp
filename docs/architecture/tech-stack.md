# Technology Stack

## Decision Framework

Every technology choice is evaluated against three criteria:
1. **Fit for financial data** — does it handle time-series, high throughput, data quality needs?
2. **Operational maturity** — is there a managed cloud service? Strong community? Long-term viability?
3. **Lean startup overhead** — can a small team operate it without specialised ops knowledge?

A fourth criterion applies from the start: **every component must be swappable via environment variables alone**. No code changes should be required when moving between infrastructure stages.

See [infrastructure-stages.md](infrastructure-stages.md) for the full four-stage migration plan.

---

## Infrastructure Stages Summary

| Stage | When | Infrastructure | Cost |
|---|---|---|---|
| **1 — Local** | Phase 1 (now) | Docker Compose on developer machines | $0/month |
| **2 — VPS** | Sprint 10 (portal launch) | Hetzner CX32 + Caddy | ~$10/month |
| **3 — Cloud** | Phase 2 (first paying customer) | AWS managed services + ECS Fargate | ~$300–500/month |
| **4 — Scale** | Phase 3+ (>$10K MRR) | EKS + RDS Multi-AZ + MSK | $800+/month |

---

## Local Development Stack (Stage 1)

The full platform runs on a developer's machine via Docker Compose. This is the primary environment for all of Phase 1.

```yaml
# services in docker-compose.yml

postgres:          # PostgreSQL 16 + TimescaleDB extension
                   # → Stage 3: AWS RDS (same connection string format)

redis:             # Redis 7
                   # → Stage 3: AWS ElastiCache (same REDIS_URL)

redpanda:          # Kafka-compatible message bus (single container, no Zookeeper)
                   # → Stage 3: Confluent Cloud (same kafka-python client, new bootstrap servers)

redpanda-console:  # Browser UI for inspecting Kafka topics (localhost:8080)
                   # → Stage 3: Confluent Control Center (or drop — not needed in prod)

minio:             # S3-compatible object storage
                   # → Stage 3: AWS S3 (remove S3_ENDPOINT_URL env var — zero code change)

minio-console:     # MinIO browser UI (localhost:9001)
                   # → Stage 3: AWS S3 Console (drop)

airflow-webserver: # Airflow UI (localhost:8090)
airflow-scheduler: # Airflow scheduler
                   # → Stage 3: ECS Fargate tasks (same DAG code, new execution environment)

api:               # FastAPI, hot-reload enabled in dev
                   # → Stage 2: same container behind Caddy
                   # → Stage 3: ECS Fargate behind AWS ALB
```

### Why Redpanda (not Confluent Platform locally)

Confluent Platform requires 8+ containers and ~6GB RAM. Redpanda is a single container that starts in 3 seconds, speaks the Kafka protocol natively, and has no Zookeeper dependency. The `confluent-kafka` Python client connects to Redpanda identically to real Kafka — only the `bootstrap.servers` value changes.

### Why MinIO (not local files)

All pipe code writes to "S3" via `boto3` from Sprint 3 onwards. MinIO provides the S3 API locally — same bucket names, same paths, same boto3 calls. Migrating to real S3 at Stage 3 requires removing one environment variable (`S3_ENDPOINT_URL`). No code changes.

---

## Data Layer

### Storage by Data Type

| Data Type | Stage 1–2 | Stage 3+ | Migration effort |
|---|---|---|---|
| **Time-series market data** | PostgreSQL 16 + TimescaleDB (Docker) | AWS RDS + TimescaleDB extension | `pg_dump` → restore, update `DATABASE_URL` |
| **Reference & relational data** | Same PostgreSQL instance | Same RDS instance | Same migration |
| **Raw archive / data lake** | MinIO (local S3) | AWS S3 | `aws s3 sync`, remove `S3_ENDPOINT_URL` |
| **Search & full-text** | PostgreSQL full-text search (built-in) | Amazon OpenSearch | Code change required — add abstraction layer in Sprint 7 |
| **Hot cache** | Redis (Docker) | AWS ElastiCache | Update `REDIS_URL` |

### TimescaleDB Configuration

TimescaleDB runs as a PostgreSQL extension — same SQL interface, same `psycopg2` driver. Hypertable creation and compression policies are applied via SQL migrations (Alembic) that run identically in all stages:

```sql
-- Applied once via Alembic migration — works in Docker and RDS
SELECT create_hypertable('market_data', 'timestamp');
SELECT add_compression_policy('market_data', INTERVAL '7 days');
```

---

## Message Bus

| Stage | Technology | Bootstrap servers env var |
|---|---|---|
| 1–2 (local/VPS) | Redpanda (Docker) | `KAFKA_BOOTSTRAP_SERVERS=localhost:9092` |
| 3 (cloud entry) | Confluent Cloud Essentials (~$15/month) | `KAFKA_BOOTSTRAP_SERVERS=xxx.confluent.cloud:9092` |
| 4 (scale) | Confluent Cloud Standard or Amazon MSK | Same variable |

All producers and consumers use `confluent-kafka-python`. SASL authentication config is injected via environment variables at Stage 3 — absent locally.

### Topic Naming Convention

```
aedp.{exchange_code}.{pipe_name}.{stage}

aedp.jse.instrument.normalized
aedp.ngx.marketdata.normalized
aedp.reference.issuer.normalized
aedp.fx.rate.normalized
aedp.news.article.enriched
```

Topic names are stable across all infrastructure stages.

---

## Pipeline Orchestration

| Stage | Technology | Where DAGs run |
|---|---|---|
| 1–2 | Airflow 2.x in Docker Compose | Developer machine / VPS |
| 3 | Airflow on ECS Fargate (self-hosted, ~$50/month) | AWS |
| 4 | Amazon MWAA or Astronomer (managed) | AWS |

DAG Python files live in `data/airflow/dags/`. They run identically in all stages — only the execution environment changes. DAGs reference environment variables for all connections; never hardcode hosts.

**dbt** handles SQL transformations (derived fields, aggregations). dbt profiles point at the same PostgreSQL via `DATABASE_URL` in all stages.

---

## API Layer

| Component | Stage 1–2 | Stage 3+ |
|---|---|---|
| **Framework** | FastAPI (Python) | Same |
| **Reverse proxy** | None (Stage 1) / Caddy (Stage 2) | AWS ALB |
| **Rate limiting** | `slowapi` in-process (Stage 1) | Kong on ECS (Stage 3) |
| **SSL** | Not needed (Stage 1) / Let's Encrypt via Caddy (Stage 2) | ACM via ALB |
| **API versioning** | URL prefix: `/v1/`, `/v2/` | Same |

**Why `slowapi` at Stage 1:** It's a FastAPI middleware — zero infrastructure, purely in-process. Swapped for Kong at Stage 3 when per-tenant rate limiting and plugin ecosystem become necessary.

**Caddy at Stage 2** (the entire reverse proxy + SSL config):
```
api.aedp.io {
    reverse_proxy api:8000
}
```
Caddy auto-provisions Let's Encrypt certificates. No manual certificate management.

---

## Identity & Auth

| Component | Stage 1 | Stage 2+ |
|---|---|---|
| **API keys** | Simple HMAC-signed keys, validated in FastAPI middleware | Auth0 (free tier: 7,500 active users) |
| **Developer signup** | POST /auth/signup stores key in PostgreSQL | Same endpoint, keys issued via Auth0 |
| **Scopes / tiers** | Stored in PostgreSQL alongside key | Auth0 claims |

Auth0 is cloud-from-day-one and free up to 7,500 MAUs. It is not run locally. Stage 1 uses a lightweight in-process key validator that is replaced by Auth0 at Stage 2 when the developer portal goes public.

---

## SDKs

| Language | Priority | Published to |
|---|---|---|
| **Python** | Sprint 11 (Phase 1) | PyPI (`aedp`) |
| **JavaScript/TypeScript** | Phase 2 | npm (`@aedp/sdk`) |
| **Java** | Phase 2 | Maven Central |
| **Go** | Phase 3 | `pkg.go.dev` |
| **.NET** | Phase 3 | NuGet |

All SDKs are open-source (Apache 2.0). SDKs are the acquisition engine; revenue comes from the data.

---

## AI / Intelligence Layer (Phase 2+)

| Component | Technology |
|---|---|
| **LLM** | Anthropic Claude API (`claude-sonnet-4-6` / `claude-opus-4-8`) |
| **RAG** | LlamaIndex |
| **Vector store** | `pgvector` extension on existing PostgreSQL (Stage 1–3) → Pinecone (Stage 4) |
| **NLP (news/filings)** | spaCy + HuggingFace models |

`pgvector` runs as a PostgreSQL extension — same Docker container, same RDS instance at Stage 3. No new infrastructure until Stage 4.

---

## Observability

| Component | Stage 1–2 | Stage 3+ |
|---|---|---|
| **Metrics** | Prometheus + Grafana (Docker) | Amazon Managed Grafana |
| **Logs** | `stdout` → Docker log driver | CloudWatch Logs |
| **Tracing** | Not needed yet | AWS X-Ray |
| **Alerting** | Grafana alerts → email | PagerDuty |
| **Uptime** | Not needed yet | Better Uptime |
| **Data quality** | Custom quality score logged to PostgreSQL | Same + Great Expectations |

Prometheus and Grafana run in Docker Compose from Sprint 12. The dashboards (pipe health, data freshness, API latency) transfer to Managed Grafana at Stage 3 with no changes to the dashboard JSON.

---

## CI/CD

| Stage | Pipeline | Deploys to |
|---|---|---|
| 1 | GitHub Actions: lint + test on every PR | Nothing — local only |
| 2 | GitHub Actions: lint + test + `docker compose pull && up -d` via SSH to VPS | Hetzner VPS |
| 3 | GitHub Actions: lint + test + push image to ECR + ECS task update | AWS ECS Fargate |
| 4 | GitHub Actions + ArgoCD | EKS |

The same GitHub Actions workflow gains deployment steps as stages progress. No workflow rewrite — only additions.

---

## Repository Structure

```
aedp/
├── .github/
│   ├── CODEOWNERS              # @Gariplaya required on all PRs
│   ├── pull_request_template.md
│   └── workflows/
│       └── ci.yml              # lint + test (Stage 1); + deploy (Stage 2+)
├── docker-compose.yml          # THE development environment (Stage 1–2)
├── docker-compose.prod.yml     # Overrides for VPS production (Stage 2)
├── Caddyfile                   # Reverse proxy config (Stage 2)
├── .env.example                # All env vars documented with per-stage values
├── schemas/v1/                 # Open data schemas
├── services/
│   ├── pipes/
│   │   ├── instrument/         # Python — one package per pipe
│   │   ├── marketdata/
│   │   ├── corpactions/
│   │   ├── fx/
│   │   └── news/
│   ├── fabric/
│   │   ├── normalizer/
│   │   ├── identity/
│   │   └── quality/
│   └── api/                    # FastAPI REST API
├── sdks/
│   └── python/                 # aedp-python → PyPI
├── data/
│   ├── airflow/dags/           # Airflow DAG definitions
│   └── dbt/                    # dbt transformation models
├── infrastructure/             # Terraform (written at Stage 3, not before)
└── docs/
    ├── architecture/
    ├── strategy/
    ├── roadmap/
    ├── risks/
    └── project-management/
```

**Note on `infrastructure/`:** Terraform is written when Stage 3 is imminent — not before. Speculative Terraform written 6 months before cloud deployment will be outdated by the time it's used.
