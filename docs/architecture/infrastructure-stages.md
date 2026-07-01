# Infrastructure Stages — Migration Scaling Plan

AEDP infrastructure evolves in four discrete stages, each triggered by a specific business event. The key design principle: **every component is swappable via environment variables alone**. No code changes are required to migrate between stages — only configuration changes.

---

## The Four Stages

```
Stage 1: Local          Stage 2: VPS             Stage 3: Cloud (Managed)    Stage 4: Cloud (Scale)
────────────────         ────────────────          ──────────────────────      ────────────────────
Docker Compose           Same compose on           AWS managed services        EKS + multi-AZ
Developer machine        Hetzner CX32              ECS Fargate                 Full HA
$0/month                 ~$10/month                ~$300–500/month             $800+/month

TRIGGER: dev start       TRIGGER: public           TRIGGER: first paying       TRIGGER: >$10K MRR
                         portal launch             customer or SLA needed      or >50 API consumers
```

---

## Component-by-Component Migration Map

### PostgreSQL + TimescaleDB

| Stage | Where | How |
|---|---|---|
| 1 — Local | Docker container (`postgres:16` + TimescaleDB) | `DATABASE_URL=postgresql://aedp:aedp@localhost:5432/aedp` |
| 2 — VPS | Same Docker container on Hetzner, with daily `pg_dump` to Backblaze B2 | Same env var, different host IP |
| 3 — Cloud | AWS RDS PostgreSQL 16 + TimescaleDB extension, `db.t3.small`, single-AZ | `DATABASE_URL=postgresql://...rds.amazonaws.com/aedp` |
| 4 — Scale | AWS RDS Multi-AZ, read replicas for API queries, `db.t3.medium`+ | Connection pooling via PgBouncer |

**Migration effort Stage 1→2:** Run `pg_dump`, restore on VPS. 30 minutes.
**Migration effort Stage 2→3:** `pg_dump` → restore on RDS. Update one env var. 2 hours including validation.

---

### Object Storage (Files, Raw Archive, Parquet)

| Stage | Where | How |
|---|---|---|
| 1 — Local | MinIO container (S3-compatible API) | `S3_ENDPOINT_URL=http://localhost:9000` `S3_BUCKET=aedp-raw` |
| 2 — VPS | MinIO on VPS **or** Backblaze B2 (S3-compatible, $0.006/GB) | `S3_ENDPOINT_URL=https://s3.us-west-004.backblazeb2.com` |
| 3 — Cloud | AWS S3 | Remove `S3_ENDPOINT_URL` entirely (boto3 defaults to S3) |
| 4 — Scale | AWS S3 + S3 Intelligent-Tiering for cost optimisation | Same |

**Why MinIO locally:** boto3 uses `S3_ENDPOINT_URL` when set. All pipe code writes to "S3" from day one — the URL just points at MinIO locally. **Zero code changes** when migrating to real S3.

---

### Message Bus (Kafka)

| Stage | Where | How |
|---|---|---|
| 1 — Local | Redpanda container (Kafka-compatible, single binary) | `KAFKA_BOOTSTRAP_SERVERS=localhost:9092` |
| 2 — VPS | Redpanda on VPS | Same env var, VPS IP |
| 3 — Cloud | Confluent Cloud (Basic cluster, $0 free tier → $15/month Essentials) | `KAFKA_BOOTSTRAP_SERVERS=xxx.confluent.cloud:9092` + SASL credentials |
| 4 — Scale | Confluent Cloud (Standard) or Amazon MSK | Same API, different bootstrap servers |

**Why Redpanda:** 100% Kafka-compatible producer/consumer API. No Zookeeper. Starts in 3 seconds. The same `kafka-python` or `confluent-kafka` client code runs against Redpanda locally and Confluent Cloud in production — same API, same topic names.

---

### Redis (Cache)

| Stage | Where | How |
|---|---|---|
| 1 — Local | Redis container | `REDIS_URL=redis://localhost:6379` |
| 2 — VPS | Redis on VPS | Same env var, VPS IP |
| 3 — Cloud | AWS ElastiCache `cache.t3.micro` | `REDIS_URL=rediss://xxx.cache.amazonaws.com:6379` |
| 4 — Scale | ElastiCache cluster mode | Same |

---

### Pipeline Orchestration (Airflow)

| Stage | Where | How |
|---|---|---|
| 1 — Local | Airflow in Docker Compose (webserver + scheduler + worker) | `AIRFLOW__DATABASE__SQL_ALCHEMY_CONN=postgresql://...` |
| 2 — VPS | Same Airflow containers on VPS | Same, pointing at VPS postgres |
| 3 — Cloud | Amazon MWAA **or** self-hosted Airflow on ECS Fargate (cheaper) | DAG files synced from S3 |
| 4 — Scale | MWAA or Astronomer (managed Airflow) | |

**Stage 3 choice:** Self-hosted Airflow on ECS Fargate (~$50/month) vs MWAA (~$150/month minimum). Fargate is cheaper until very high DAG volume. DAG code doesn't change between stages — only where Airflow runs.

---

### API (FastAPI)

| Stage | Where | How |
|---|---|---|
| 1 — Local | FastAPI container in Docker Compose, hot-reload | `http://localhost:8000` |
| 2 — VPS | Same FastAPI container behind Caddy (reverse proxy + SSL) | `https://api.aedp.io` |
| 3 — Cloud | ECS Fargate service behind AWS ALB | Same URL, different infrastructure |
| 4 — Scale | ECS Fargate with auto-scaling, multiple tasks | Same |

**Skip EKS until Stage 4.** ECS Fargate provides container orchestration without the Kubernetes operational overhead. EKS makes sense when you have multiple teams deploying independent services — not a 2-person team.

---

### API Gateway + Auth

| Stage | Where | How |
|---|---|---|
| 1 — Local | **No gateway** — FastAPI handles rate limiting directly (slowapi library) | In-process |
| 2 — VPS | Caddy as reverse proxy + rate limiting | `CADDY_RATE_LIMIT=100r/m` |
| 3 — Cloud | Kong on ECS Fargate **or** AWS API Gateway | Full plugin ecosystem |
| 4 — Scale | Kong Gateway cluster | |

**Auth0** is cloud-from-day-one (free tier: 7,500 active users). No local equivalent needed — the API in Stage 1 uses simple API key validation without Auth0 for developer convenience, then adds Auth0 at Stage 2.

---

### Reverse Proxy + SSL

| Stage | Where | How |
|---|---|---|
| 1 — Local | Not needed | Direct port access |
| 2 — VPS | **Caddy** — single binary, auto-SSL via Let's Encrypt, zero config | `Caddyfile` with 3 lines |
| 3+ — Cloud | AWS ALB + ACM certificates | Terraform-managed |

**Why Caddy at Stage 2:** It automatically provisions and renews Let's Encrypt certificates. One `Caddyfile`:
```
api.aedp.io {
    reverse_proxy api:8000
}
```
That's the entire SSL + reverse proxy config.

---

## Migration-Safe Design Principles

These principles are enforced from Sprint 0. They are what makes stage migrations cheap:

### 1. Environment Variables for Everything

Every connection string, credential, and endpoint is an environment variable. No hardcoded hosts.

```python
# Good — swappable
DATABASE_URL = os.environ["DATABASE_URL"]
S3_ENDPOINT = os.environ.get("S3_ENDPOINT_URL")  # None in production = real S3

# Bad — breaks migration
db = connect("postgresql://localhost:5432/aedp")
```

### 2. S3-Compatible from Day One

All file I/O uses `boto3` with optional endpoint override:

```python
import boto3, os

s3 = boto3.client(
    "s3",
    endpoint_url=os.environ.get("S3_ENDPOINT_URL"),  # MinIO locally, None on AWS
    aws_access_key_id=os.environ["AWS_ACCESS_KEY_ID"],
    aws_secret_access_key=os.environ["AWS_SECRET_ACCESS_KEY"],
)
```
MinIO locally uses the same access key / secret key pattern as real AWS credentials.

### 3. Kafka-Compatible from Day One

Use the standard `confluent-kafka` client. Never use Redpanda-specific APIs.

```python
from confluent_kafka import Producer

producer = Producer({
    "bootstrap.servers": os.environ["KAFKA_BOOTSTRAP_SERVERS"],
    # SASL config added at Stage 3 — absent locally
    **sasl_config_if_present()
})
```

### 4. Health Checks on Every Service

Required for cloud orchestration at Stage 3. Build them in Stage 1:

```python
# FastAPI
@app.get("/health")
def health():
    return {"status": "ok", "db": check_db(), "kafka": check_kafka()}
```

```yaml
# docker-compose.yml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
  interval: 30s
  retries: 3
```

### 5. Stateless Services

No service stores state in-process. State lives in PostgreSQL, Redis, S3, or Kafka. Any service container can be killed and restarted without data loss. This is what makes ECS Fargate and eventually EKS work without code changes.

### 6. `.env.example` is the Migration Checklist

Every environment variable is documented in `.env.example` with comments showing its Stage 1 vs Stage 3 value:

```bash
# Stage 1 (local): postgresql://aedp:aedp@localhost:5432/aedp
# Stage 3 (AWS):   postgresql://aedp:xxx@xxx.rds.amazonaws.com:5432/aedp
DATABASE_URL=postgresql://aedp:aedp@localhost:5432/aedp

# Stage 1 (local): http://localhost:9000
# Stage 3 (AWS):   leave unset (boto3 uses real S3 automatically)
S3_ENDPOINT_URL=http://localhost:9000

# Stage 1 (local): localhost:9092
# Stage 3 (cloud): xxx.confluent.cloud:9092
KAFKA_BOOTSTRAP_SERVERS=localhost:9092
```

---

## Migration Triggers

| Trigger | Action |
|---|---|
| Developer portal goes public (Sprint 10) | Move to Stage 2 (Hetzner VPS) |
| First paying customer OR data loss incident on VPS | Move to Stage 3 (AWS managed) |
| MRR > $10K OR > 50 active API consumers OR SLA commitments | Move to Stage 4 (AWS at scale) |

Never migrate stages speculatively. Each migration is triggered by a real business event, not a calendar date.

---

## Stage 2 Deployment Checklist (Sprint 10)

When it's time to go live on the VPS, the deployment is:

```bash
# On Hetzner CX32 (Ubuntu 24.04)
apt install docker.io docker-compose-v2 caddy

git clone https://github.com/Gariplaya/aedp
cd aedp
cp .env.example .env      # edit with VPS-appropriate values
docker compose up -d

# Backfill historical data
docker compose exec airflow airflow dags trigger backfill_all_exchanges
```

Total setup time: under 2 hours.

---

## Stage 3 Migration Checklist (Phase 2)

When moving to AWS:

1. `pg_dump` from VPS PostgreSQL → restore to RDS
2. Sync MinIO buckets → S3 (`aws s3 sync`)
3. Update `KAFKA_BOOTSTRAP_SERVERS` to Confluent Cloud
4. Update `DATABASE_URL` to RDS endpoint
5. Remove `S3_ENDPOINT_URL` (or set to empty string)
6. Update `REDIS_URL` to ElastiCache endpoint
7. Deploy FastAPI to ECS Fargate (same Docker image)
8. Deploy Airflow to ECS Fargate
9. Point DNS to ALB

Estimated migration time: **1 engineering day** (not a sprint).
