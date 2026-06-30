# Phase 1 Sprint Plan — Build the Data Fabric

**Phase duration:** 6 months (26 weeks)
**Sprint count:** Sprint 0 (1 week) + Sprints 1–12 (2 weeks each)
**Phase goal:** Working data platform on public data. EOD prices for 7 exchanges, REST API live, developer portal open, Python SDK published.

---

## Sprint 0 — Foundation Setup (Week 1)

**Sprint goal:** Every engineer can run the full local development environment. CI/CD is live. AWS accounts are provisioned.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S00-01 | Create AWS organization, accounts (dev/staging/prod), IAM roles and billing alerts | Platform | 3 | `infra` |
| S00-02 | Bootstrap Terraform project: state backend (S3 + DynamoDB lock), provider config, module structure | Platform | 3 | `infra` |
| S00-03 | GitHub Actions CI pipeline: lint (ruff for Python, eslint for TS), test runner, schema validation on PR | Platform | 3 | `infra` |
| S00-04 | Docker Compose local dev environment: PostgreSQL + TimescaleDB, Redis, Kafka (single-node), Airflow | Platform | 3 | `infra` |
| S00-05 | Python project scaffold: monorepo layout, pyproject.toml, shared `aedp-core` library (models, schema validators) | Data | 2 | `pipe` |
| S00-06 | FastAPI project scaffold: project structure, health endpoint, env config, logging setup | API | 2 | `api` |
| S00-07 | ADR-001: Document tech stack decisions in `docs/decisions/` | Tech Lead | 1 | `docs` |

**Total: 17 points**
**Exit criteria:** `docker compose up` brings up full local stack. CI runs on every PR. AWS dev account accessible by all engineers.

---

## Sprint 1 — Core Infrastructure (Weeks 1–2)

**Sprint goal:** Cloud infrastructure deployed to dev environment. Databases, Kafka, and API Gateway are running.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S01-01 | Terraform: VPC, public/private subnets, NAT gateway, security groups | Platform | 5 | `infra` |
| S01-02 | Terraform: RDS PostgreSQL (dev), TimescaleDB extension enabled, initial DB migrations | Platform | 3 | `infra` |
| S01-03 | Terraform: S3 buckets (raw, normalized, archive) with versioning and lifecycle policies | Platform | 2 | `infra` |
| S01-04 | Terraform: ElastiCache Redis cluster | Platform | 2 | `infra` |
| S01-05 | Confluent Cloud Kafka: workspace, cluster, initial topic structure (`aedp.*` naming convention) | Platform | 3 | `infra` |
| S01-06 | Database schema v1: instruments, issuers, market_data, corporate_actions, fx_rates tables + indexes | Data | 5 | `fabric` |
| S01-07 | Alembic migration framework setup and first migration | Data | 2 | `fabric` |

**Total: 22 points**
**Exit criteria:** `terraform apply` provisions full dev environment. All services reachable from within VPC. DB migrations run cleanly.

---

## Sprint 2 — Auth, Gateway & Airflow (Weeks 3–4)

**Sprint goal:** API Gateway is routing requests. Auth0 API keys work end-to-end. Airflow can schedule and run a DAG.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S02-01 | Auth0 tenant setup: API resource server, machine-to-machine app, free/starter/professional scopes | API | 3 | `api` |
| S02-02 | Kong Gateway deployment (Terraform): routes, rate-limit plugin, key-auth plugin | Platform | 5 | `infra` |
| S02-03 | API key issuance flow: POST /auth/keys endpoint, store key hash in PostgreSQL, Kong validation | API | 3 | `api` |
| S02-04 | Amazon MWAA (Airflow) deployment OR self-hosted Airflow on EKS — decide and deploy | Platform | 5 | `infra` |
| S02-05 | Airflow DAG template: standard pattern for exchange EOD ingestion (with retry, alerting on failure) | Data | 3 | `pipe` |
| S02-06 | JSON Schema validation library: wrapper around `jsonschema` that validates records against AEDP v1 schemas before Kafka emit | Data | 2 | `fabric` |
| S02-07 | CloudWatch alarms: RDS CPU, storage, Kafka consumer lag, Redis memory | Platform | 2 | `monitoring` |

**Total: 23 points**
**Exit criteria:** `curl -H "X-API-Key: {key}" https://api-dev.aedp.io/v1/health` returns 200. Airflow UI accessible. Test DAG runs successfully.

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

## Sprint 8 — Auth, Gateway & Rate Limiting (Weeks 15–16)

**Sprint goal:** API is secured and rate-limited by tier. Self-serve API key signup works end-to-end.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S08-01 | Kong: per-endpoint rate limits by tier (free: 100/min, starter: 1000/min, professional: 5000/min) | Platform | 3 | `infra` |
| S08-02 | `POST /v1/auth/signup` — self-serve key registration (name, email, tier selection) | API | 3 | `api` |
| S08-03 | `GET /v1/auth/keys` — list my API keys (authenticated) | API | 2 | `api` |
| S08-04 | `DELETE /v1/auth/keys/{key_id}` — revoke a key | API | 1 | `api` |
| S08-05 | Rate limit response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` | Platform | 2 | `api` |
| S08-06 | Request logging pipeline: every API call logged (key, endpoint, status, latency) → CloudWatch → OpenSearch | Platform | 3 | `monitoring` |
| S08-07 | API analytics dashboard (internal): calls per key, endpoint breakdown, error rates, top consumers | Platform | 3 | `monitoring` |
| S08-08 | Security review: OWASP API top 10 checklist against all endpoints | Tech Lead | 3 | `api` |

**Total: 20 points**
**Exit criteria:** Free tier key cannot exceed 100 req/min. Rate limit headers present on all responses. Security checklist 100% reviewed.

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

## Sprint 10 — Developer Portal (Weeks 19–20)

**Sprint goal:** Developer portal is live and publicly accessible. A developer can sign up, get an API key, and make their first API call in under 10 minutes.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S10-01 | Docusaurus project setup: repo structure, GitHub Pages or Vercel deployment, custom domain | API | 3 | `devportal` |
| S10-02 | Quickstart guide: "Get your first price in 5 minutes" — covers signup, API key, first call, Python example | API/PO | 3 | `devportal` |
| S10-03 | Redoc API reference integration: embedded in portal, auto-updated from OpenAPI spec on merge | API | 2 | `devportal` |
| S10-04 | Endpoint guides: one page per major endpoint group (instruments, prices, corporate actions, FX) with examples | PO | 5 | `devportal` |
| S10-05 | Code examples repository: Python, cURL, and JavaScript examples for each endpoint | API | 3 | `devportal` |
| S10-06 | Sandbox environment: dedicated API namespace with synthetic data (no quota consumption for sandbox keys) | Platform | 3 | `devportal` |
| S10-07 | Status page: Statuspage.io setup with components per exchange data feed | Platform | 2 | `monitoring` |
| S10-08 | Developer signup flow polish: email confirmation, welcome email with quickstart link | API | 2 | `devportal` |

**Total: 23 points**
**Exit criteria:** Portal live at public URL. New team member (not involved in building it) completes quickstart in ≤ 10 minutes. Sandbox returns data for all 7 exchanges.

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

## Sprint 12 — Hardening, Monitoring & Phase 1 Launch (Weeks 23–24)

**Sprint goal:** Platform is production-ready. Monitoring is comprehensive. Public launch of developer portal and free tier.

| # | Issue | Owner | Points | Label |
|---|---|---|---|---|
| S12-01 | Prometheus + Grafana deployment: metrics scraping from all services | Platform | 3 | `monitoring` |
| S12-02 | Grafana dashboards: pipe health, data freshness, API latency (p50/p95/p99), error rate, active API keys | Platform | 5 | `monitoring` |
| S12-03 | PagerDuty integration: critical alerts (data freshness, API error rate > 1%, Kafka consumer lag) | Platform | 2 | `monitoring` |
| S12-04 | Load test: k6 load test against all API endpoints at 2× expected free-tier volume. Fix any bottlenecks. | Platform | 3 | `infra` |
| S12-05 | Staging environment: replicate full stack in `staging` AWS account, deploy and smoke test | Platform | 3 | `infra` |
| S12-06 | Production environment: deploy to `prod` AWS account from staging-validated config | Platform | 3 | `infra` |
| S12-07 | Production data backfill: load 1 year of historical EOD prices for all 7 exchanges | Data | 3 | `pipe` |
| S12-08 | Public launch: announce developer portal and free tier to target communities | PO | 2 | `docs` |
| S12-09 | Phase 1 retrospective: document what was built, what was skipped, lessons learned | Tech Lead | 1 | `docs` |

**Total: 25 points**
**Exit criteria:** Production deployed. 1 year of historical data loaded. Developer portal publicly announced. ≥ 10 external developer API keys issued within 1 week of launch.

---

## Phase 1 Summary

| Sprint | Theme | Key Deliverables | Points |
|---|---|---|---|
| S0 | Foundation | Dev environment, CI/CD, AWS | 17 |
| S1 | Core infra | VPC, RDS, S3, Kafka, Redis | 22 |
| S2 | Auth & Gateway | Kong, Auth0, Airflow | 23 |
| S3 | Instrument Pipe (JSE/NGX) | 2 exchange security masters | 20 |
| S4 | Instrument Pipe (5 exchanges) + FX | Full instrument master + FX rates | 23 |
| S5 | Market Data Pipe | EOD prices all 7 exchanges | 24 |
| S6 | Corporate Actions Pipe | Dividends, splits, adjusted prices | 27 |
| S7 | REST API v0.1 | All core endpoints live | 22 |
| S8 | Auth & Rate Limiting | Tiered access, self-serve keys | 20 |
| S9 | Identity Resolution | Issuer master, cross-market links | 24 |
| S10 | Developer Portal | Public portal, sandbox, quickstart | 23 |
| S11 | Python SDK | `pip install aedp` works | 24 |
| S12 | Launch | Production deploy, monitoring | 25 |
| **Total** | | | **294 points** |
