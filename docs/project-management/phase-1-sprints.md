# Phase 1 Sprint Plan — Build the Data Fabric

**Phase duration:** 6 months (26 weeks)
**Sprint count:** Sprint 0 (1 week) + Sprints 1–12 (2 weeks each)
**Phase goal:** Working data platform on public data. EOD prices for 7 exchanges, REST API live, developer portal open, Python SDK published.

**Infrastructure approach:** 100% local Docker Compose through Sprint 9. Stage 2 (Hetzner VPS) deployed at Sprint 10 when the developer portal goes public. Stage 3 (AWS) deferred to Phase 2. See [infrastructure-stages.md](../architecture/infrastructure-stages.md) for the full migration plan.

**Cost through Sprint 9:** $0. **Cost from Sprint 10:** ~$10/month (Hetzner VPS + domain).

---

## Sprint 0 — Foundation Setup (Week 1)

**Sprint goal:** Both developers can `git clone` + `docker compose up` and have the full platform running locally in under 15 minutes. CI/CD is live. The `.env.example` file documents the migration path for every variable.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S00-01 | `docker-compose.yml`: PostgreSQL 16 + TimescaleDB, Redis 7, Redpanda (Kafka), Redpanda Console, MinIO, MinIO Console, Airflow (webserver + scheduler), FastAPI | Gari | 5 | `infra` |
| S00-02 | `.env.example`: all environment variables with Stage 1 defaults and Stage 3 cloud values documented inline as comments | Gari | 2 | `infra` |
| S00-03 | GitHub Actions CI: `ruff check` + `pytest` on every PR; JSON Schema validation for all files under `schemas/`; blocks merge on failure | Gari | 3 | `infra` |
| S00-04 | Python monorepo scaffold: `services/` workspace, `pyproject.toml`, shared `aedp-core` library with Pydantic v2 models for all 7 AEDP v1 schemas | Dev | 3 | `pipe` |
| S00-05 | FastAPI scaffold in `services/api/`: `/health` endpoint, structured JSON logging, config via Pydantic Settings, Dockerfile with hot-reload | Dev | 2 | `api` |
| S00-06 | MinIO bucket bootstrap script: creates `aedp-raw`, `aedp-normalized`, `aedp-archive` buckets on `docker compose up` | Gari | 1 | `infra` |
| S00-07 | ADR-001 in `docs/decisions/`: document Docker Compose + Redpanda + MinIO local-first decision and four-stage migration rationale | Gari | 1 | `docs` |

**Total: 17 points**

**Exit criteria:**
- `docker compose up` starts all 9 services with zero errors
- `curl http://localhost:8000/health` returns `{"status": "ok"}`
- Redpanda Console visible at `http://localhost:8080`
- MinIO Console visible at `http://localhost:9001`
- Airflow UI visible at `http://localhost:8090`
- CI pipeline runs on a test PR and passes
- Any developer can reproduce this from a fresh `git clone` in under 15 minutes

---

## Sprint 1 — Local Stack Hardening (Weeks 1–2)

**Sprint goal:** The database schema is fully migrated. All services communicate correctly. A message flows end-to-end: Python script → Redpanda topic → consumer → PostgreSQL. MinIO stores and retrieves a file. The stack is the build platform for the next 18 weeks.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S01-01 | Alembic setup + migration v001: `instruments`, `issuers`, `market_data`, `corporate_actions`, `fx_rates` tables with all indexes and constraints | Dev | 5 | `fabric` |
| S01-02 | TimescaleDB hypertable + compression: convert `market_data` and `fx_rates` to hypertables; compression policy after 7 days | Dev | 3 | `fabric` |
| S01-03 | Kafka topic creation script: creates all `aedp.*` topics on Redpanda at startup with correct partition and retention config | Gari | 2 | `infra` |
| S01-04 | S3 client wrapper in `aedp-core`: `boto3` client configured from `S3_ENDPOINT_URL` env var — MinIO locally, real S3 at Stage 3, zero code change | Dev | 2 | `fabric` |
| S01-05 | Kafka client wrapper in `aedp-core`: `confluent-kafka` producer/consumer configured from `KAFKA_BOOTSTRAP_SERVERS`; SASL config injected from env when present (Stage 3) | Dev | 2 | `fabric` |
| S01-06 | End-to-end smoke test: Python script produces a test instrument record → Redpanda → consumer → PostgreSQL `instruments` table → verified via `psql` | Gari | 3 | `fabric` |
| S01-07 | `docker-compose.prod.yml` scaffold (Stage 2 override file): maps to VPS-appropriate resource limits, removes hot-reload, adds Caddy service — not deployed yet, just scaffolded for Sprint 10 | Gari | 2 | `infra` |
| S01-08 | `Caddyfile` scaffold: reverse proxy config for `api.aedp.io` with Let's Encrypt auto-SSL — not deployed yet, ready for Sprint 10 | Gari | 1 | `infra` |

**Total: 20 points**

**Exit criteria:**
- `alembic upgrade head` runs cleanly from scratch
- `SELECT * FROM timescaledb_information.hypertables` shows `market_data` and `fx_rates`
- Test instrument record produced to Redpanda and confirmed in PostgreSQL
- Test file uploaded to MinIO `aedp-raw` bucket via boto3 and retrieved successfully
- `docker-compose.prod.yml` and `Caddyfile` exist (not deployed — scaffolded only)

---

## Sprint 2 — API Keys, Rate Limiting & Airflow (Weeks 3–4)

**Sprint goal:** The API has working authentication and in-process rate limiting. Airflow runs a DAG successfully end-to-end. Schema validation is enforced on all Kafka emits.

> **Infrastructure note:** No Kong, no MWAA, no cloud infrastructure. Auth0 is the only cloud service used (free tier — 7,500 MAUs). Rate limiting is handled in-process via `slowapi` (a FastAPI middleware backed by Redis). This is replaced by Kong at Stage 3, but the API key model and rate limit headers are identical — zero consumer-facing change at migration.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S02-01 | Auth0 free-tier setup: tenant, API resource server, three scopes (`free`, `starter`, `professional`) | Gari | 2 | `api` |
| S02-02 | API key model: `POST /v1/auth/signup` issues HMAC-signed keys stored (hashed) in PostgreSQL; no Auth0 dependency for key validation in Stage 1 | Dev | 3 | `api` |
| S02-03 | `GET /v1/auth/keys` and `DELETE /v1/auth/keys/{id}` — list and revoke own keys | Dev | 2 | `api` |
| S02-04 | `slowapi` rate limiting middleware: per-API-key limits from PostgreSQL tier field; `X-RateLimit-*` headers on every response; Redis as the counter backend | Dev | 3 | `api` |
| S02-05 | Airflow DAG template: base class for exchange EOD ingestion DAGs — standardised retry (3×, exponential), failure alerting via email, task-level logging to MinIO | Dev | 3 | `pipe` |
| S02-06 | Schema validation in `aedp-core`: `validate_and_emit(record, schema_name)` — validates against AEDP JSON Schema v1 before producing to Kafka; raises `ValidationError` with field-level detail on failure | Dev | 3 | `fabric` |
| S02-07 | Local monitoring bootstrap: Prometheus + Grafana containers added to `docker-compose.yml`; scrape configs for FastAPI metrics and PostgreSQL exporter | Gari | 3 | `monitoring` |

**Total: 19 points**

**Exit criteria:**
- `POST /v1/auth/signup` returns an API key; subsequent requests without it return 401
- Free-tier key is rate-limited at 100 req/min; 429 returned with `Retry-After` header
- Airflow DAG template runs a stub task without error; failure sends an alert email
- `validate_and_emit()` rejects a record missing a required field with a clear error
- Prometheus scraping FastAPI metrics; Grafana accessible at `http://localhost:3000`

---

## Sprint 3 — Instrument Pipe: JSE & NGX (Weeks 5–6)

**Sprint goal:** AEDP has a complete securities master for JSE and NGX. Every listed instrument is in the database, validated against the instrument schema.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S03-01 | Instrument Pipe: JSE connector — download and parse JSE securities register (CSV/web) | Data | 3 | `pipe` `exchange:jse` |
| S03-02 | Instrument Pipe: JSE normalizer — map JSE fields to AEDP instrument schema, compute quality score | Data | 3 | `pipe` `exchange:jse` |
| S03-03 | Instrument Pipe: NGX connector — download and parse NGX securities list | Data | 3 | `pipe` `exchange:ngx` |
| S03-04 | Instrument Pipe: NGX normalizer — map NGX fields to AEDP instrument schema | Data | 2 | `pipe` `exchange:ngx` |
| S03-05 | Kafka producer: emit normalized instrument records to `aedp.{exchange}.instrument.normalized` | Data | 2 | `pipe` |
| S03-06 | Kafka consumer: consume from instrument topics, upsert into `instruments` table in PostgreSQL | Data | 3 | `fabric` |
| S03-07 | Airflow DAGs: daily schedule for JSE and NGX instrument refresh | Data | 2 | `pipe` |
| S03-08 | Data quality report: instrument completeness per exchange (ISIN coverage %, sector coverage %, etc.) | Data | 2 | `monitoring` |

**Total: 20 points**
**Exit criteria:** `SELECT COUNT(*) FROM instruments WHERE exchange_code = 'JSE'` returns ≥ 350 records. Quality score ≥ 0.85 average. Daily Airflow DAG runs without failure.

---

## Sprint 4 — Instrument Pipe: Remaining Exchanges + FX Pipe (Weeks 7–8)

**Sprint goal:** Instrument master covers all 7 Phase 1 exchanges (~2,000 instruments). FX rates ingested daily for all market currencies.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S04-01 | Instrument Pipe: EGX connector and normalizer | Data | 3 | `pipe` `exchange:egx` |
| S04-02 | Instrument Pipe: NSE connector and normalizer | Data | 3 | `pipe` `exchange:nse` |
| S04-03 | Instrument Pipe: BRVM connector and normalizer | Data | 3 | `pipe` `exchange:brvm` |
| S04-04 | Instrument Pipe: BVC (Casablanca) connector and normalizer | Data | 2 | `pipe` |
| S04-05 | Instrument Pipe: DSE (Tanzania) connector and normalizer | Data | 2 | `pipe` |
| S04-06 | FX Pipe: SARB (ZAR/USD) daily rate connector | Data | 2 | `pipe` `exchange:jse` |
| S04-07 | FX Pipe: CBN (NGN/USD) daily rate connector | Data | 2 | `pipe` `exchange:ngx` |
| S04-08 | FX Pipe: CBK (KES/USD), CBE (EGP/USD), BCEAO (XOF/USD) connectors | Data | 3 | `pipe` |
| S04-09 | FX Pipe: OpenExchangeRates fallback for remaining currencies (MAD, TZS) | Data | 1 | `pipe` |
| S04-10 | FX Pipe: Kafka producer + consumer + PostgreSQL fx_rates table upsert | Data | 2 | `pipe` |

**Total: 23 points**
**Exit criteria:** All 7 exchanges have instruments in DB. Daily FX rates present for ZAR, NGN, EGP, KES, XOF, MAD, TZS vs USD. Zero failed Airflow DAGs for 3 consecutive days.

---

## Sprint 5 — Market Data Pipe: EOD Prices (Weeks 9–10)

**Sprint goal:** End-of-day prices ingested daily for all 7 exchanges and queryable from the database.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S05-01 | Market Data Pipe: JSE EOD connector (download daily close file) and normalizer | Data | 3 | `pipe` `exchange:jse` |
| S05-02 | Market Data Pipe: NGX EOD connector and normalizer | Data | 3 | `pipe` `exchange:ngx` |
| S05-03 | Market Data Pipe: EGX EOD connector and normalizer | Data | 2 | `pipe` `exchange:egx` |
| S05-04 | Market Data Pipe: NSE EOD connector and normalizer | Data | 2 | `pipe` `exchange:nse` |
| S05-05 | Market Data Pipe: BRVM EOD connector and normalizer | Data | 2 | `pipe` `exchange:brvm` |
| S05-06 | Market Data Pipe: BVC and DSE EOD connectors | Data | 2 | `pipe` |
| S05-07 | TimescaleDB hypertable for market_data: time partitioning by timestamp, compression policy for data > 7 days | Data | 3 | `fabric` |
| S05-08 | Derived fields computation: USD close (using FX pipe), change, change_pct, market_cap | Data | 2 | `fabric` |
| S05-09 | Airflow DAGs: daily EOD ingestion for all 7 exchanges, scheduled after market close per timezone | Data | 3 | `pipe` |
| S05-10 | Data freshness alert: PagerDuty/CloudWatch alert if EOD data for any exchange is >26 hours stale | Platform | 2 | `monitoring` |

**Total: 24 points**
**Exit criteria:** 30 consecutive days of EOD data loaded for all 7 exchanges. TimescaleDB compression verified. Freshness alert fires correctly in a test scenario.

---

## Sprint 6 — Corporate Actions Pipe (Weeks 11–12)

**Sprint goal:** Dividends, splits, and delistings tracked for all 7 exchanges. Adjusted price series computed.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S06-01 | Corporate Actions Pipe: JSE SENS announcement connector — parse regulatory announcements for dividend, split, name change, delisting signals | Data | 5 | `pipe` `exchange:jse` |
| S06-02 | Corporate Actions Pipe: NGX company announcements connector | Data | 3 | `pipe` `exchange:ngx` |
| S06-03 | Corporate Actions Pipe: EGX and NSE announcement connectors | Data | 3 | `pipe` |
| S06-04 | Corporate Actions Pipe: BRVM, BVC, DSE announcement connectors | Data | 3 | `pipe` |
| S06-05 | Corporate action classifier: rule-based detection of action type from announcement text | Data | 5 | `fabric` |
| S06-06 | Adjustment factor computation: calculate price adjustment factor for splits and bonus issues | Data | 3 | `fabric` |
| S06-07 | Adjusted close backfill: apply adjustment factors to historical market_data records | Data | 3 | `fabric` |
| S06-08 | Corporate actions quality review: manual review of top 20 issuers per exchange for accuracy | Data/PO | 2 | `fabric` |

**Total: 27 points**
**Exit criteria:** ≥ 80% of known dividends in the past 12 months captured for JSE and NGX. Adjusted close series verified against a reference source for 5 test instruments.

---

## Sprint 7 — REST API v0.1 (Weeks 13–14)

**Sprint goal:** All core data types are queryable via a versioned, documented REST API.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S07-01 | `GET /v1/instruments` — list instruments with filters (exchange, type, sector, is_tradeable) + pagination | API | 3 | `api` |
| S07-02 | `GET /v1/instruments/{aedp_instrument_id}` — single instrument detail | API | 2 | `api` |
| S07-03 | `GET /v1/prices` — EOD prices with filters (instrument, exchange, date range) + pagination | API | 3 | `api` |
| S07-04 | `GET /v1/prices/{aedp_instrument_id}` — price history for a single instrument | API | 2 | `api` |
| S07-05 | `GET /v1/corporate-actions` — list actions with filters (instrument, type, date range, status) | API | 3 | `api` |
| S07-06 | `GET /v1/fx-rates` — FX rates with filters (base, quote, date range, rate_type) | API | 2 | `api` |
| S07-07 | `GET /v1/issuers` and `GET /v1/issuers/{aedp_entity_id}` — issuer endpoints | API | 2 | `api` |
| S07-08 | `GET /v1/exchanges` — exchange reference data | API | 1 | `api` |
| S07-09 | Standardised error responses (RFC 7807 Problem Details format) | API | 2 | `api` |
| S07-10 | OpenAPI spec auto-generation verified: all endpoints documented with examples | API | 2 | `api` |

**Total: 22 points**
**Exit criteria:** All endpoints return correct data with valid schema. OpenAPI spec valid and complete. All endpoints return ≤ 200ms p95 on the dev environment.

---

## Sprint 8 — Auth Polish, API Security & Internal Analytics (Weeks 15–16)

**Sprint goal:** Auth and rate limiting are hardened and ready for public use. Internal API analytics dashboard is live. Security reviewed before portal launch.

> **Infrastructure note:** Rate limiting is already live via `slowapi` (Sprint 2). This sprint hardens it, adds tier enforcement, and builds the internal analytics layer using local PostgreSQL + Grafana — no CloudWatch, no external services.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S08-01 | Tier enforcement: rate limits per tier read from PostgreSQL (free: 100/min, starter: 1,000/min, professional: 5,000/min); tier field on API key record | Dev | 3 | `api` |
| S08-02 | Tier upgrade endpoint: `PATCH /v1/auth/keys/{id}/tier` — sets tier (manual for now, Stripe-automated in Phase 2) | Dev | 2 | `api` |
| S08-03 | Request log table: FastAPI middleware writes `(key_id, endpoint, method, status_code, latency_ms, timestamp)` to PostgreSQL on every request | Dev | 3 | `monitoring` |
| S08-04 | API analytics Grafana dashboard: calls per key per day, endpoint breakdown, error rate, p95 latency, top-10 consumers — sourced from request log table | Gari | 3 | `monitoring` |
| S08-05 | Data freshness dashboard in Grafana: last successful ingest timestamp per exchange per pipe; red/amber/green status | Gari | 2 | `monitoring` |
| S08-06 | Security review: OWASP API Security Top 10 checklist against all endpoints; fix any findings before public launch | Gari | 3 | `api` |
| S08-07 | Stage 3 auth migration note: document in `docs/decisions/` how `slowapi` → Kong swap works at Stage 3 (same rate limit headers, same key model, different enforcement layer) | Gari | 1 | `docs` |

**Total: 17 points**

**Exit criteria:**
- Free-tier key hard-capped at 100 req/min; professional at 5,000/min; verified with `locust` or `k6`
- Grafana shows per-key call volume for the last 7 days
- Data freshness dashboard shows green for all 7 exchanges
- OWASP checklist 100% reviewed; all High findings resolved

---

## Sprint 9 — Data Normalization & Identity Resolution (Weeks 17–18)

**Sprint goal:** Cross-market entity resolution v1 live. Top 500 securities matched across exchanges. Issuer master populated.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S09-01 | Issuer entity builder: create AEDP entity records from instrument data (one issuer per unique company) | Data | 3 | `fabric` |
| S09-02 | ISIN-based cross-market matching: instruments sharing an ISIN → same issuer entity | Data | 3 | `fabric` |
| S09-03 | GLEIF LEI lookup: enrich issuers with LEI from GLEIF public API | Data | 3 | `fabric` |
| S09-04 | Fuzzy name matching: fallback for issuers without shared ISIN — Levenshtein + manual review queue | Data | 5 | `fabric` |
| S09-05 | Manual review UI (internal, simple): list of candidate identity matches for human confirmation | API | 3 | `fabric` |
| S09-06 | `aedp_issuer_id` backfill: link all instruments to their resolved issuer entity | Data | 2 | `fabric` |
| S09-07 | Cross-market listing summary: surface `cross_listings` on instrument API response | API | 2 | `api` |
| S09-08 | Sector taxonomy assignment: assign `sector_code` to all instruments using exchange sector data + GLEIF industry codes | Data | 3 | `fabric` |

**Total: 24 points**
**Exit criteria:** ≥ 80% of instruments linked to an issuer. ≥ 90% of JSE and NGX instruments have sector codes. At least 10 cross-market linked entities identified and verified.

---

## Sprint 10 — Developer Portal + Stage 2 VPS Deploy (Weeks 19–20)

**Sprint goal:** Developer portal is live at a public URL. This is the Stage 1 → Stage 2 infrastructure migration: the Docker Compose stack is deployed to a Hetzner VPS for the first time. Cost goes from $0 to ~$10/month.

> **Infrastructure milestone:** This sprint triggers the Stage 2 migration. The `docker-compose.prod.yml` and `Caddyfile` scaffolded in Sprint 1 are now deployed. Total setup on VPS: under 2 hours.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S10-01 | Hetzner CX32 VPS provisioned: Ubuntu 24.04, Docker + Compose installed, SSH keys for both devs, UFW firewall (ports 80, 443, 22 only) | Gari | 2 | `infra` |
| S10-02 | Domain registered + DNS configured: `aedp.io` (or chosen domain); A records for `api.aedp.io` and `docs.aedp.io` pointing to VPS | Gari | 1 | `infra` |
| S10-03 | Stage 2 deployment: `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d` on VPS; Caddy auto-provisions SSL; smoke test all endpoints | Gari | 3 | `infra` |
| S10-04 | Historical data backfill on VPS: trigger Airflow DAGs to load 1 year of EOD data for all 7 exchanges; verify data in production PostgreSQL | Dev | 3 | `pipe` |
| S10-05 | GitHub Actions CD pipeline: on merge to `main`, SSH to VPS, `git pull`, `docker compose up -d --build`; zero-downtime via Compose rolling update | Gari | 3 | `infra` |
| S10-06 | Docusaurus portal: project setup, deployed to `docs.aedp.io` (GitHub Pages or Docusaurus static build served by Caddy on VPS) | Dev | 3 | `devportal` |
| S10-07 | Quickstart guide: "Get your first African market price in 5 minutes" — signup → API key → first call, Python + cURL examples | Dev | 3 | `devportal` |
| S10-08 | Redoc API reference: embedded in portal, auto-updated from OpenAPI spec on every `main` merge | Dev | 2 | `devportal` |
| S10-09 | Endpoint guides: one page per endpoint group (instruments, prices, corporate actions, FX, issuers) | Dev | 3 | `devportal` |
| S10-10 | Sandbox API keys: dedicated `sandbox` tier with synthetic data, no quota consumption, clearly labelled in docs | Dev | 2 | `devportal` |
| S10-11 | VPS backup: daily `pg_dump` to MinIO on VPS + weekly sync to Backblaze B2 (`$0.006/GB`) via `rclone` cron | Gari | 2 | `infra` |

**Total: 27 points**

**Exit criteria:**
- `https://api.aedp.io/health` returns 200 with valid SSL certificate
- `https://docs.aedp.io` loads the developer portal
- A developer not on the team completes the quickstart in ≤ 10 minutes
- 1 year of historical EOD data confirmed in production PostgreSQL
- Daily backup runs and a test restore succeeds
- CD pipeline deploys a dummy commit to VPS without manual steps

---

## Sprint 11 — Python SDK v0.1 (Weeks 21–22)

**Sprint goal:** `aedp-python` SDK published to PyPI. Covers all v0.1 API endpoints. Usable in one `pip install`.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S11-01 | SDK project structure: `aedp/` package, `pyproject.toml`, `hatch` or `poetry` build, GitHub Actions publish workflow | API | 2 | `sdk` |
| S11-02 | Authentication client: API key config, auto-injection into requests, env var support (`AEDP_API_KEY`) | API | 2 | `sdk` |
| S11-03 | HTTP client: `httpx`-based, auto-retry (3x with exponential backoff), timeout config, rate limit handling (auto-backoff on 429) | API | 3 | `sdk` |
| S11-04 | `instruments` resource: `client.instruments.list()`, `client.instruments.get(id)` with typed response models | API | 3 | `sdk` |
| S11-05 | `prices` resource: `client.prices.list()`, `client.prices.history(instrument_id, start, end)` | API | 3 | `sdk` |
| S11-06 | `corporate_actions` resource: `client.corporate_actions.list()` with filters | API | 2 | `sdk` |
| S11-07 | `fx_rates` resource: `client.fx_rates.get(base, quote, date)` | API | 2 | `sdk` |
| S11-08 | Pagination helper: `client.instruments.list()` returns an iterator that auto-fetches next pages | API | 2 | `sdk` |
| S11-09 | SDK test suite: mock HTTP responses, test all resources, test retry logic | API | 3 | `sdk` |
| S11-10 | PyPI publish: TestPyPI first, then PyPI. Version 0.1.0. | API | 1 | `sdk` |
| S11-11 | SDK quickstart in developer portal: `pip install aedp` → first call | API | 1 | `devportal` `sdk` |

**Total: 24 points**
**Exit criteria:** `pip install aedp` works. `from aedp import Client; c = Client(api_key="..."); c.instruments.list(exchange="JSE")` returns data. PyPI page live.

---

## Sprint 12 — Hardening, Launch & Stage 3 Migration Prep (Weeks 23–24)

**Sprint goal:** VPS is hardened and production-stable. Public launch announced. Stage 3 (AWS) Terraform is written and validated locally — ready to apply when the first paying customer arrives, not before.

> **Infrastructure milestone:** This sprint prepares the Stage 2 → Stage 3 migration without executing it. Terraform is written now while everything is fresh. When the trigger event fires (first paying customer or SLA commitment), Stage 3 deploys in one engineering day.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S12-01 | Grafana production dashboards on VPS: pipe health, data freshness per exchange, API latency (p50/p95/p99), error rate, active keys, Redpanda consumer lag | Gari | 5 | `monitoring` |
| S12-02 | Alerting via Grafana → email: data freshness >26h, API error rate >1%, Redpanda consumer lag >1000, VPS disk >80% | Gari | 2 | `monitoring` |
| S12-03 | Load test on VPS: `k6` at 2× expected free-tier concurrent load; identify and fix any bottlenecks (query optimisation, Redis caching, connection pooling) | Gari | 3 | `infra` |
| S12-04 | VPS hardening: `fail2ban`, unattended security upgrades, Docker log rotation, swap space configured, resource limits on all containers | Gari | 2 | `infra` |
| S12-05 | Stage 3 Terraform (write, do not apply): AWS VPC, RDS PostgreSQL, ElastiCache, S3, ECS Fargate for API + Airflow, ALB — in `infrastructure/` directory; validated with `terraform plan` pointing at a sandbox AWS account | Gari | 5 | `infra` |
| S12-06 | Stage 3 migration runbook: step-by-step doc in `docs/decisions/` for the VPS → AWS migration (pg_dump, S3 sync, env var changes, ECS deploy, DNS cutover, rollback plan) | Gari | 2 | `docs` |
| S12-07 | Public launch: announce developer portal and free tier to African fintech communities (Twitter/X, LinkedIn, relevant Slack groups, African fintech newsletters) | Dev | 2 | `docs` |
| S12-08 | Phase 1 retrospective: what was built vs planned, velocity actual vs target, what to change for Phase 2 | Gari | 1 | `docs` |

**Total: 22 points**

**Exit criteria:**
- All Grafana dashboards green for 5 consecutive days
- `k6` load test passes at 2× free-tier load with p99 latency < 500ms
- `terraform plan` runs without errors (not applied)
- Stage 3 runbook reviewed by both developers
- Public launch announcement posted
- ≥ 10 external developer API keys issued within 1 week of launch announcement

---

## Phase 1 Summary

| Sprint | Theme | Infrastructure Stage | Key Deliverables | Points |
|---|---|---|---|---|
| S0 | Foundation | Local ($0) | Docker Compose, CI/CD, `.env.example` | 17 |
| S1 | Local stack hardening | Local ($0) | DB schema, migrations, Kafka topics, MinIO, end-to-end smoke test | 20 |
| S2 | Auth, rate limiting & Airflow | Local ($0) | API keys, `slowapi`, Airflow DAG template, schema validation | 19 |
| S3 | Instrument Pipe (JSE/NGX) | Local ($0) | 2 exchange security masters | 20 |
| S4 | Instrument Pipe (5 exchanges) + FX | Local ($0) | Full instrument master + FX rates | 23 |
| S5 | Market Data Pipe | Local ($0) | EOD prices all 7 exchanges | 24 |
| S6 | Corporate Actions Pipe | Local ($0) | Dividends, splits, adjusted prices | 27 |
| S7 | REST API v0.1 | Local ($0) | All core endpoints live | 22 |
| S8 | Auth polish & analytics | Local ($0) | Tier enforcement, internal dashboards, security review | 17 |
| S9 | Identity Resolution | Local ($0) | Issuer master, cross-market links | 24 |
| S10 | Developer Portal + **Stage 2 deploy** | **VPS (~$10/mo)** | Hetzner VPS live, Caddy + SSL, portal public, CD pipeline | 27 |
| S11 | Python SDK | VPS (~$10/mo) | `pip install aedp` on PyPI | 24 |
| S12 | Hardening, launch & **Stage 3 prep** | VPS + Terraform ready | Monitoring hardened, public launch, AWS Terraform written | 22 |
| **Total** | | | | **286 points** |

### Infrastructure Cost Profile

```
Sprints 0–9  (weeks 1–18):  $0/month        ← 100% local Docker Compose
Sprint 10    (week 19):      ~$10/month      ← Hetzner CX32 VPS + domain
Sprints 11+  (Phase 2):      ~$10/month      ← VPS until first paying customer
Phase 2 trigger event:       ~$300-500/month ← AWS (Terraform already written in S12)
```

### Stage 3 Migration Readiness Checklist (completed by end of Sprint 12)

- [ ] `infrastructure/` Terraform written and `terraform plan` validated
- [ ] Stage 3 migration runbook documented
- [ ] All connection strings in `.env.example` show Stage 3 values
- [ ] No hardcoded localhost references in any service code
- [ ] All services pass health checks (required by ECS Fargate)
- [ ] `pg_dump` backup tested and restore verified
- [ ] MinIO → S3 sync tested with `aws s3 sync` against a real S3 bucket

When a paying customer arrives, Stage 3 deployment is **one engineering day**, not a sprint.
