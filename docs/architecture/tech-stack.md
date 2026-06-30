# Technology Stack

## Decision Framework

Every technology choice is evaluated against three criteria:
1. **Fit for financial data** — does it handle time-series, high throughput, data quality needs?
2. **Operational maturity** — is there a managed cloud service? Strong community? Long-term viability?
3. **Lean startup overhead** — can a small team operate it? Avoid prematurely complex choices.

---

## Cloud Infrastructure

| Decision | Choice | Rationale |
|---|---|---|
| **Primary cloud** | AWS | Cape Town (af-south-1) + Bahrain (me-south-1) regions closest to target markets. Best managed service ecosystem. Strong data and analytics tools. |
| **Secondary region** | eu-west-1 (Ireland) | Fallback for European customers; EU data residency if needed |
| **Infrastructure as Code** | Terraform | Cloud-agnostic, declarative, widely understood |
| **Container orchestration** | Amazon EKS (Kubernetes) | Each pipe runs as an independent deployment; independent scaling and deployment |
| **CI/CD** | GitHub Actions | Tight integration with source control; free for small teams |
| **Secrets management** | AWS Secrets Manager | Managed; integrates with EKS via IAM |
| **DNS + CDN** | AWS Route 53 + CloudFront | Global edge caching for API responses where applicable |

---

## Data Layer

### Storage by Data Type

| Data Type | Technology | Why |
|---|---|---|
| **Time-series market data** (prices, trades, order book) | TimescaleDB | PostgreSQL-native; SQL interface; automatic time partitioning; compression for historical data; strong for financial use cases |
| **Reference & relational data** (instruments, issuers, corporate actions) | PostgreSQL | ACID compliance; relational integrity; mature; runs on Amazon RDS |
| **Raw archive / data lake** | Amazon S3 + Apache Parquet | Durable, cheap, columnar format ideal for batch analytics; queryable via Athena |
| **Search & full-text** (regulatory filings, news articles, instrument lookup) | Amazon OpenSearch (Elasticsearch) | Full-text search; faceted filtering; NLP enrichment indexing |
| **Hot cache** (current prices, session data, API rate limits) | Redis (Amazon ElastiCache) | Sub-millisecond reads; standard for API caching |

### Data Warehouse (Phase 2+)
- **Amazon Redshift** or **Databricks** for analytical workloads once data volume justifies it
- Phase 1: Athena queries on S3 Parquet are sufficient for analytics

---

## Data Pipeline & Streaming

| Component | Technology | Why |
|---|---|---|
| **Streaming bus** | Apache Kafka (Confluent Cloud managed) | Industry standard for financial data; exchange ecosystem compatible; strong guarantees; exactly-once semantics |
| **Stream processing** | Kafka Streams (JVM) or Apache Flink | Real-time enrichment, joining, and aggregation on streaming data |
| **Batch pipeline orchestration** | Apache Airflow (Amazon MWAA managed) | DAG-based scheduling; strong monitoring; large community; standard in data engineering |
| **Data transformation (batch)** | dbt (data build tool) | SQL-based transformation; testing built in; lineage tracking; documentation generation |
| **Pipeline language** | Python 3.11+ | Dominant data engineering language; strong libraries (pandas, polars, pyarrow) |

### Kafka Topic Naming Convention
```
aedp.{exchange_code}.{pipe_name}.{stage}

Examples:
  aedp.jse.marketdata.raw
  aedp.jse.marketdata.normalized
  aedp.ngx.corpaction.normalized
  aedp.reference.instrument.normalized
  aedp.fx.rate.normalized
  aedp.news.article.enriched
```

---

## API Layer

| Component | Technology | Why |
|---|---|---|
| **API Gateway** | Kong Gateway (self-hosted on EKS) | Open-source core; plugin ecosystem for rate limiting, auth, analytics; avoids AWS vendor lock-in for the gateway |
| **REST API framework** | FastAPI (Python) | High performance; automatic OpenAPI docs; async support; Pythonic |
| **GraphQL** | Strawberry (Python) + Apollo Federation | Type-safe; async resolvers; federation for composing multiple schemas |
| **WebSocket** | FastAPI WebSocket + Kafka consumer | Push streaming data to clients; fan-out via Kafka consumer groups |
| **API documentation** | Redoc + Swagger UI (auto-generated from FastAPI) | Auto-generated from code; interactive console |
| **API versioning** | URL prefix versioning: `/v1/`, `/v2/` | Simple; cache-friendly; easy to maintain multiple versions |
| **Rate limiting** | Kong rate-limit plugin + Redis | Per-API-key; per-endpoint; configurable per tier |

---

## Identity & Security

| Component | Technology | Why |
|---|---|---|
| **IAM / Authentication** | Auth0 (Phase 1) → Keycloak (Phase 3+) | Auth0: fastest to production, managed, excellent SDKs. Migrate to self-hosted Keycloak when tenant count and cost justify it |
| **API key management** | Custom service backed by Auth0 + PostgreSQL | API keys are AEDP-issued tokens; validated at Kong before hitting services |
| **Encryption in transit** | TLS 1.3 everywhere | No exceptions — all internal and external traffic encrypted |
| **Encryption at rest** | AWS KMS (default encryption on all S3, RDS, ElastiCache) | Managed key rotation |
| **Network isolation** | AWS VPC with private subnets | All database and streaming infrastructure in private subnets; only API Gateway public |
| **Vulnerability scanning** | Snyk (dependency) + AWS Inspector (infrastructure) | Automated; integrates with CI/CD |

---

## SDKs

| Language | Priority | Library/Toolchain |
|---|---|---|
| **Python** | Phase 1 (launch) | `aedp-python` — published to PyPI |
| **JavaScript / TypeScript** | Phase 1 | `@aedp/sdk` — published to npm |
| **Java** | Phase 2 | `aedp-java` — published to Maven Central |
| **Go** | Phase 2 | `github.com/aedp/aedp-go` |
| **.NET** | Phase 3 | `AEDP.SDK` — published to NuGet |

All SDKs are open-source (MIT license). This is a deliberate choice — open SDKs drive adoption; revenue comes from the data and intelligence, not the SDK.

SDK features (all languages):
- Authentication + API key management
- Auto-retry with exponential backoff
- Rate limit handling (automatic backoff on 429)
- WebSocket subscription management
- Data models with type safety
- Pagination helpers

---

## AI / Intelligence Layer

| Component | Technology | Why |
|---|---|---|
| **LLM provider** | Anthropic Claude API (claude-sonnet-4-6 / claude-opus-4-8) | Best reasoning quality; strong tool use for structured data queries; African market context |
| **RAG framework** | LlamaIndex or LangChain | Document indexing, retrieval, and augmented generation pipelines |
| **Vector database** | pgvector (on PostgreSQL) → Pinecone at scale | pgvector: zero extra infrastructure; Pinecone: higher scale and ANN search performance |
| **NLP for news/filings** | spaCy + HuggingFace models | Named entity recognition; sentiment; topic classification |
| **Model serving** | AWS SageMaker (for custom models) | Managed inference; auto-scaling |

---

## Observability

| Component | Technology |
|---|---|
| **Metrics** | Prometheus + Grafana (via Amazon Managed Grafana) |
| **Logs** | Structured JSON logs → Amazon CloudWatch Logs → OpenSearch |
| **Tracing** | AWS X-Ray (distributed tracing across microservices) |
| **Alerting** | PagerDuty + Grafana alerts |
| **Data quality monitoring** | Custom quality scoring service + Great Expectations |
| **Uptime monitoring** | AWS Route 53 health checks + external (Better Uptime) |

**Key dashboards to build from day 1:**
- Pipe health (records ingested per pipe per exchange per hour)
- Data freshness (how stale is the latest price per exchange)
- API latency (p50, p95, p99 per endpoint)
- Data quality score (% records passing validation per pipe)
- API error rate per endpoint and consumer tier

---

## Developer Portal

| Component | Technology |
|---|---|
| **Documentation site** | Docusaurus (React-based static site) |
| **API reference** | Auto-generated OpenAPI spec → Redoc |
| **Interactive console** | Swagger UI embedded in docs |
| **Code examples** | Per-SDK, per-endpoint, copy-paste ready |
| **Sandbox environment** | Dedicated namespace in API with synthetic data (no quota consumption) |
| **Status page** | Statuspage.io |
| **Developer community** | GitHub Discussions + Discord |

---

## Repository Structure (Recommended)

```
aedp/
├── infrastructure/          # Terraform — AWS resources, EKS, networking
├── services/
│   ├── pipes/
│   │   ├── instrument/      # Instrument Pipe (Python)
│   │   ├── marketdata/      # Market Data Pipe (Python)
│   │   ├── corpactions/     # Corporate Actions Pipe (Python)
│   │   ├── fx/              # FX Pipe (Python)
│   │   ├── news/            # News Pipe (Python + NLP)
│   │   └── ...              # Other pipes
│   ├── fabric/
│   │   ├── normalizer/      # Data Normalization Service (Python)
│   │   ├── identity/        # Identity Resolution Service (Python)
│   │   └── quality/         # Data Quality Service (Python)
│   ├── api/
│   │   ├── rest/            # FastAPI REST API (Python)
│   │   ├── graphql/         # GraphQL API (Python/Strawberry)
│   │   └── websocket/       # WebSocket streaming (Python)
│   └── intelligence/
│       ├── ai-assistant/    # LLM + RAG service
│       ├── analytics/       # Analytics computation services
│       └── surveillance/    # Market surveillance rules engine
├── sdks/
│   ├── python/              # aedp-python
│   ├── javascript/          # @aedp/sdk
│   └── java/                # aedp-java
├── schemas/                 # AEDP open data schemas (published as standard)
│   ├── instrument.json
│   ├── marketdata.json
│   ├── corpaction.json
│   └── ...
├── docs/                    # Developer portal content
└── data/
    ├── dbt/                 # dbt transformation models
    └── airflow/             # Airflow DAG definitions
```
