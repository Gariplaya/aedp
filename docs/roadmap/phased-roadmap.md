# Phased Roadmap

## Overview

AEDP is built in four phases. Each phase has a clear theme, deliverables, and success criteria. Phases are sequential in intent but can have parallel workstreams within them.

```
Phase 1 (0–6 months):    BUILD THE DATA FABRIC
Phase 2 (6–18 months):   PARTNER & INTEGRATE
Phase 3 (18–30 months):  COMMERCIALIZE
Phase 4 (30–48 months):  SCALE & INNOVATE
```

---

## Phase 1: Build the Data Fabric (Months 0–6)

**Theme:** Build a working product on public data. Prove data quality. Establish developer community. Zero commercial agreements needed to start.

### Deliverables

| # | Deliverable | Description |
|---|---|---|
| 1.1 | Legal & IP | Entity incorporated, IP assignment completed, brand registered |
| 1.2 | Cloud infrastructure | AWS environment provisioned via Terraform: VPC, EKS, RDS (PostgreSQL + TimescaleDB), S3, Kafka (Confluent Cloud), Redis |
| 1.3 | Open data schemas | AEDP canonical schemas published on GitHub: Instrument, MarketData, CorporateAction, FX, Issuer. Version 1.0. |
| 1.4 | Instrument Pipe | Security master ingested for all 7 Phase 1 exchanges (~2,000 instruments) |
| 1.5 | Reference Data Pipe | Issuer master, exchange master, cross-reference data built and published |
| 1.6 | Market Data Pipe | EOD prices ingested daily for all 7 exchanges, stored in TimescaleDB |
| 1.7 | Corporate Actions Pipe | Dividends, splits, delistings tracked for all 7 exchanges; adjusted price series computed |
| 1.8 | FX Pipe | Daily FX rates for all 7 market currencies vs USD |
| 1.9 | Data normalization | All data normalized to AEDP canonical format; cross-market identity resolution for top 500 securities |
| 1.10 | REST API v0.1 | Endpoints: /instruments, /prices, /corporate-actions, /fx, /issuers. Read-only. Paginated. |
| 1.11 | API Gateway | Kong deployed; rate limiting active; API key issuance live |
| 1.12 | Auth (API keys) | Auth0 integration; self-serve API key signup at developer portal |
| 1.13 | Developer portal v1 | Documentation site live: API reference, quickstart guides, code examples |
| 1.14 | Python SDK v0.1 | `aedp-python` published to PyPI; covers all v0.1 API endpoints |
| 1.15 | Sandbox environment | Synthetic data environment available for development and testing |
| 1.16 | Monitoring | Prometheus + Grafana dashboards live: pipe health, data freshness, API latency |

### Success Criteria

- EOD prices available for all 7 exchanges within 24 hours of market close
- Instrument master covers ≥95% of listed securities per exchange
- Data quality score ≥90% on all ingested market data records
- Developer portal live with interactive API documentation
- First 25 developer API keys issued (friends, network, early community)
- Zero commercial agreements required to operate

### Parallel Workstreams

While building, initiate (but don't depend on):
- JSE DataLink and NGX Data Services commercial conversations
- First outreach to ASEA about AEDP's role in the ecosystem
- Domain registration, branding, social media presence

---

## Phase 2: Partner & Integrate (Months 6–18)

**Theme:** Move from public data to real-time feeds. Onboard paying customers. Prove cross-market interoperability. Secure at least 2 exchange data agreements.

### Deliverables

| # | Deliverable | Description |
|---|---|---|
| 2.1 | Exchange data agreements | Signed data licensing agreements with ≥2 exchanges (target: JSE + NGX first) |
| 2.2 | Real-time market data | Intraday price streaming for licensed exchanges via WebSocket API |
| 2.3 | Order Book Pipe | Level 2 market depth streaming for exchanges with real-time feed |
| 2.4 | WebSocket API | `wss://stream.aedp.io/v1/prices/{exchange}/{symbol}` — live subscription |
| 2.5 | News Pipe | News ingestion live; NLP enrichment (entity linking, sentiment) operational |
| 2.6 | Regulatory Pipe | Regulatory filings and exchange announcements ingested and searchable |
| 2.7 | ESG Pipe | ESG data live for major issuers (public sources + licensed where available) |
| 2.8 | GraphQL API | Flexible querying layer live; supports complex cross-market queries |
| 2.9 | JavaScript SDK | `@aedp/sdk` published to npm |
| 2.10 | Identity resolution | Cross-market entity matching coverage ≥80% of all listed securities |
| 2.11 | Paid API tiers | Starter and Professional tiers live with billing (Stripe integration) |
| 2.12 | ASEA partnership | Formal agreement with ASEA positioning AEDP as ecosystem data layer |
| 2.13 | Broker data partnerships | ≥2 broker firms providing data access in exchange for analytics |
| 2.14 | Analytics dashboards v1 | Liquidity analytics, market overview, cross-market heatmaps |
| 2.15 | Developer community | Discord live; ≥200 active developers; community-contributed integrations |

### Success Criteria

- Real-time data streaming live for ≥2 exchanges
- ≥10 paying API customers (Starter or Professional tier)
- ≥2 signed exchange data agreements
- Cross-market data consistency verified: same security's price reported identically across AEDP and source exchange
- ASEA relationship active (MOU or partnership agreement signed)
- Monthly Recurring Revenue (MRR) ≥ $5,000

---

## Phase 3: Commercialize (Months 18–30)

**Theme:** Launch SaaS products. Grow enterprise sales. Expand exchange coverage. Establish AEDP as the reference data platform for African capital markets.

### Deliverables

| # | Deliverable | Description |
|---|---|---|
| 3.1 | SaaS: Compliance Dashboard | Regulatory reporting dashboard for brokers and asset managers |
| 3.2 | SaaS: Market Surveillance | Trade pattern anomaly detection; used by exchange compliance and regulators |
| 3.3 | SaaS: Portfolio Analytics | Multi-exchange portfolio attribution and performance reporting |
| 3.4 | White-label portal | Configurable investor analytics portal for brokers to deploy under their brand |
| 3.5 | Enterprise data feed | Dedicated enterprise-grade data feed with SLA, FIX/FAST delivery option |
| 3.6 | Java SDK | `aedp-java` published to Maven Central |
| 3.7 | Exchange coverage expansion | Coverage expanded to Phase 2 AELP exchanges: BSE (Botswana), GSE (Ghana) |
| 3.8 | Historical data products | Deep history datasets (5+ years) available for purchase per exchange |
| 3.9 | Corporate actions history | Complete corporate actions history database (IPOs, mergers, dividends) |
| 3.10 | Data quality SLA | 99.5% uptime SLA for Enterprise tier; data freshness SLA defined per exchange |
| 3.11 | Enterprise sales pipeline | Active pipeline of asset managers, banks, and institutional clients |
| 3.12 | Exchange services offering | At least 1 exchange using AEDP to manage and distribute their data commercially |

### Success Criteria

- ≥3 SaaS products live with paying customers
- ≥5 enterprise contracts signed
- Data coverage: ≥10 exchanges
- MRR ≥ $50,000 ($600K ARR)
- ≥1 exchange or regulator using AEDP as their data distribution infrastructure

---

## Phase 4: Scale & Innovate (Months 30–48)

**Theme:** AI layer live. Expand to 15+ exchanges. Open the developer marketplace. Become mission-critical infrastructure for African capital markets.

### Deliverables

| # | Deliverable | Description |
|---|---|---|
| 4.1 | AI Market Assistant | Production RAG-based natural language interface to African market data |
| 4.2 | AI-as-a-Service API | Expose AI capabilities via API: market assistant, smart screening, sentiment |
| 4.3 | Developer Marketplace | Third-party apps, datasets, and models sold on AEDP marketplace |
| 4.4 | Exchange coverage: 15+ | Expand to all major African exchanges; align with AELP Phase 2 rollout |
| 4.5 | RegTech products | AML pattern detection, trade surveillance, regulatory reporting automation |
| 4.6 | Go SDK | `github.com/aedp/aedp-go` published |
| 4.7 | .NET SDK | `AEDP.SDK` published to NuGet |
| 4.8 | Smart Order Routing Insights | Analytics layer on top of AELP trade flow — execution quality analysis |
| 4.9 | Cross-market ESG scoring | Proprietary AEDP Africa ESG score, based on normalized data across all markets |
| 4.10 | Data partnership network | ≥10 third-party data providers contributing to the AEDP marketplace |
| 4.11 | Series A / growth capital | Fundraise to fuel expansion (if not self-sustaining) |

### Success Criteria

- AI Market Assistant serving active enterprise customers
- ≥15 exchanges covered
- Developer marketplace live with ≥20 third-party data products
- ARR ≥ $5M
- AEDP recognized as the reference data infrastructure for African capital markets by ASEA and AfDB

---

## Roadmap Timeline Summary

```
Month:  1    2    3    4    5    6    9    12   18   24   30   36   48
        │────────── Phase 1 ──────────│
                                      │───────── Phase 2 ──────────│
                                                              │── Phase 3 ──│
                                                                        │── Phase 4 ──│
```

---

## Immediate Next Steps (This Month)

| Priority | Action | Owner |
|---|---|---|
| 1 | Publish AEDP open data schemas on GitHub | Engineering |
| 2 | Provision AWS infrastructure (Terraform) | Engineering |
| 3 | Build Instrument Pipe for JSE (first exchange) | Engineering |
| 4 | Register domain + brand | Founders |
| 5 | Draft ASEA partnership outreach letter | Founders |
| 6 | Initiate JSE DataLink commercial conversation | Business Development |
| 7 | Define data quality standards and scoring rubric | Data/Engineering |
