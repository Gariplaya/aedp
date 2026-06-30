# Architecture Overview

## Design Philosophy

AEDP is built as a layered architecture where each layer has a single, clear responsibility. Lower layers are more stable and change less frequently; upper layers evolve with product and market needs. No layer should be coupled to the internals of another.

```
┌─────────────────────────────────────────────────────────────────────┐
│           LAYER 5: INTELLIGENCE & APPLICATIONS                      │
│   AI Assistant · Analytics · Surveillance · ESG · Screening         │
├─────────────────────────────────────────────────────────────────────┤
│              LAYER 4: ACCESS LAYER                                   │
│   REST API · GraphQL · WebSocket · FIX/FAST · SDKs · Portal         │
├─────────────────────────────────────────────────────────────────────┤
│           LAYER 3: PLATFORM SERVICES                                 │
│   Kafka · API Gateway · IAM · Event Engine · Storage · Cache        │
├─────────────────────────────────────────────────────────────────────┤
│           LAYER 2: DATA FABRIC SERVICES                              │
│   Normalization · Identity Resolution · Taxonomy · Quality          │
├─────────────────────────────────────────────────────────────────────┤
│           LAYER 1: DATA INGESTION (11 PIPES)                        │
│ Instrument · Market · Order Book · Trade · Corp Actions · Settlement│
│ Reference · FX · ESG · Regulatory · News                            │
├─────────────────────────────────────────────────────────────────────┤
│              LAYER 0: DATA SOURCES                                   │
│ Exchanges · Regulators · News · ESG Vendors · Macro · Market Feeds  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow

```
Data Sources
    │
    ▼ (standardized ingestion: APIs, files, streams, web)
Layer 1: Ingestion Pipes
    │ raw validated events
    ▼
Layer 2: Data Fabric (normalize, resolve identity, map taxonomy)
    │ clean, canonical, cross-market events
    ▼
Layer 3: Platform Services (store, stream, govern, secure)
    │ stored + streaming clean data
    ▼
Layer 4: Access APIs (REST, GraphQL, WebSocket, SDKs)
    │
    ▼
Layer 5: Intelligence (analytics, AI, dashboards)
    │
    ▼
Consumers (brokers, fintechs, institutions, regulators)
```

---

## Layer 0: Data Sources

Everything starts here. No data fabrication — every record traces to a source.

| Category | Sources |
|---|---|
| Exchanges (real-time) | Direct exchange feeds (when licensed), AELP Link (when partnered) |
| Exchanges (EOD) | Exchange websites (public download), FTP/SFTP feeds |
| Issuers & Companies | Exchange listed company registers, company regulatory filings |
| Regulators | CMA Kenya, SEC Nigeria, FSCA South Africa, etc. regulatory portals |
| News & Media | Reuters, Bloomberg (licensed), exchange news portals, RSS |
| ESG & Sustainability | AfDB, World Bank, MSCI ESG, proprietary scoring |
| Economic & Macro | IMF, World Bank, national statistics bureaux |
| FX & Rates | Central bank feeds, OpenExchangeRates, XE |
| Global Market Feeds | Reference data for cross-listed securities |

**Ingestion methods:** REST API polling, file download (CSV/XML/JSON), FTP/SFTP, WebSocket subscriptions, email parsing (for certain corporate action formats), web scraping (where no structured feed exists — with appropriate licensing)

---

## Layer 1: Data Ingestion — The 11 Pipes

Each pipe is an independent service responsible for one data domain. Pipes are stateless — they ingest, validate, and emit events to the data fabric layer.

| Pipe | Responsibility |
|---|---|
| **Instrument Pipe** | Security master: all listed instruments, ISINs, tickers, asset class, currency |
| **Market Data Pipe** | Prices: OHLCV, bid/ask, last trade, trading volumes |
| **Order Book Pipe** | Real-time order book depth (Level 2 market data) — requires live feed agreements |
| **Trade Pipe** | Executed trades, trade reports, crossing trades |
| **Corporate Actions Pipe** | Dividends, splits, rights issues, mergers, delistings, name changes |
| **Settlement Pipe** | Settlement status, failed trades, settlement cycles per market |
| **Reference Data Pipe** | Issuers, legal entities, exchange-to-exchange cross-references, sector classifications |
| **FX Pipe** | Currency rates for all market currencies (ZAR, NGN, EGP, KES, XOF, USD, EUR) |
| **ESG Pipe** | Environmental, social, governance data and scores per issuer |
| **Regulatory Pipe** | Regulatory filings, announcements, enforcement actions |
| **News Pipe** | Market-moving news, company announcements, economic releases |

**Design rules for all pipes:**
- Each pipe owns its own schema (no shared tables between pipes at ingestion)
- Every record has: source, exchange, timestamp (exchange time), ingestion timestamp, quality score
- Pipes emit to Kafka topics — they do not write directly to the read store
- Failure in one pipe never affects other pipes (bulkhead isolation)

---

## Layer 2: Data Fabric Services

This is AEDP's core differentiator — the cross-market normalization and intelligence layer.

| Service | Responsibility |
|---|---|
| **Data Normalization** | Convert raw exchange-specific formats into AEDP canonical format |
| **Identity Resolution** | Map the same security or issuer across multiple exchanges to a single canonical entity |
| **Cross-Market Mapping & Taxonomies** | Unified sector classification (GICS-Africa adaptation), currency normalization, country mapping |
| **Time Synchronization & Quality** | Align all timestamps to UTC; flag stale, missing, or anomalous data |
| **Metadata Management** | Schema registry; track field definitions, units, and versions across all data products |
| **Data Governance & Lineage** | Every data point traceable to its source; change history for all reference data |

### Identity Resolution — The Hardest Problem

The same company may be listed on JSE (under one ticker/ISIN), cross-listed on NSE under a different one, and referenced in news under its legal name, a trade name, and abbreviations. Identity resolution produces an **AEDP Entity ID** — a canonical identifier for each issuer and security across all markets.

Approach: start with ISIN matching (where available), then LEI matching, then fuzzy name matching with human review for edge cases. Build and publish the AEDP cross-market security master as an open dataset.

---

## Layer 3: Platform Services

Infrastructure services that all higher layers depend on.

| Service | Technology | Purpose |
|---|---|---|
| **Streaming Bus** | Apache Kafka (Confluent Cloud) | Decouple pipes from consumers; event-driven architecture |
| **API Gateway** | Kong Gateway | Rate limiting, auth, versioning, routing, analytics |
| **Security & Identity (IAM)** | Auth0 → Keycloak (at scale) | API keys, OAuth 2.0, role-based access, tenant isolation |
| **Event Processing & Rules Engine** | Kafka Streams + custom rules DSL | Corporate action processing, alert triggers, surveillance rules |
| **Storage Layer** | TimescaleDB (TSDB) + PostgreSQL (relational) + S3/Parquet (lake) | Time-series market data + reference data + raw archive |
| **Caching & Performance** | Redis | Hot data (current prices, recent order books), API response caching |

---

## Layer 4: Access Layer

How consumers interact with AEDP data.

| Protocol | Use Case |
|---|---|
| **REST API** | Standard CRUD data access — instruments, prices, corporate actions, reference data |
| **GraphQL API** | Flexible querying — developers who need custom field selection and relationship traversal |
| **WebSocket Streams** | Real-time market data subscription — prices, order book updates, trades |
| **FIX/FAST Gateways** | Institutional-grade high-throughput market data delivery |
| **SDKs** | Python (first), JavaScript/Node, Java, Go, .NET |
| **Developer Portal** | API documentation, interactive console (Swagger UI), onboarding guides |
| **Sandbox Environment** | Synthetic data environment — develop and test without consuming real data quota |

---

## Layer 5: Intelligence & Applications

Value-added services built on top of clean, normalized data.

| Application | Description |
|---|---|
| **AI Market Assistant** | Natural language interface to African market data. Powered by RAG over AEDP data. |
| **Smart Order Routing Insights** | Analytics on optimal routing and execution quality across AELP-connected exchanges |
| **Liquidity Analytics** | Bid-ask spread analysis, market depth trends, liquidity scoring per security |
| **Risk & Compliance Analytics** | Position-level and portfolio-level risk; compliance reporting dashboards |
| **Market Surveillance Dashboards** | Trade pattern anomaly detection; tools for exchange and regulatory use |
| **Cross-Market Screening** | Find securities across all exchanges matching defined criteria |
| **Portfolio & Performance Analytics** | Multi-exchange portfolio attribution, benchmarking, return analysis |
| **ESG & Sustainability Analytics** | ESG scoring and reporting per issuer, sector, country |
| **Data Products & Reports** | Packaged research-grade data exports and scheduled report delivery |

---

## Key Architectural Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Cloud | AWS | Best African region coverage (Cape Town, Bahrain); strongest data ecosystem |
| Streaming | Kafka | Industry standard; exchange ecosystem uses Kafka; strong ecosystem |
| Time-series | TimescaleDB | PostgreSQL-native; SQL interface; strong for financial time series |
| Data lake format | Apache Parquet on S3 | Industry standard; columnar; excellent for analytics workloads |
| API gateway | Kong | Open-source core; strong plugin ecosystem; self-hostable |
| IAM | Auth0 | Fastest to production; migrate to Keycloak when at scale |
| Languages | Python + TypeScript + Go | Python for data pipelines, TypeScript for API layer, Go for high-throughput streaming |
| Orchestration | Apache Airflow | Standard for data pipeline scheduling; large community |
| Containers | Docker + Kubernetes (EKS) | Horizontal scaling; independent pipe deployment |
