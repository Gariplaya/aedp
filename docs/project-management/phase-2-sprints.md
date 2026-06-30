# Phase 2 Sprint Plan — Partner & Integrate

**Phase duration:** Months 7–18 (12 months, 24 sprints)
**Phase goal:** Real-time feeds, paying customers, exchange data agreements, cross-market interoperability proven.

This plan is intentionally less detailed than Phase 1 — sprint-level detail should be refined at the start of each Phase 2 sprint based on what was learned in Phase 1.

---

## Phase 2 Epic Breakdown

### Epic 2.1: Exchange Data Agreements (Months 7–9)
Target: signed data agreements with ≥ 2 exchanges (JSE and NGX first).

| Sprint | Focus |
|---|---|
| S13 | JSE DataLink commercial negotiation; prepare data integration proposal for NGX |
| S14 | JSE real-time feed integration (connector, normalizer, Kafka topic) |
| S15 | NGX data agreement; NGX real-time feed integration |
| S16 | End-to-end real-time data validation: compare AEDP streaming price vs exchange source |

**Exit criteria:** Real-time prices flowing for JSE and NGX with < 500ms latency from exchange publication.

---

### Epic 2.2: WebSocket Streaming API (Months 8–10)

| Sprint | Focus |
|---|---|
| S15 | WebSocket server: `wss://stream.aedp.io/v1/prices` subscription endpoint |
| S16 | Subscription management: subscribe/unsubscribe per instrument, fan-out to consumers |
| S17 | WebSocket auth: API key validation on connection handshake |
| S17 | WebSocket SDK support: add streaming to `aedp-python` SDK |

**Exit criteria:** Developer can stream live JSE prices via WebSocket in Python with < 5 lines of code.

---

### Epic 2.3: News Pipe & Regulatory Pipe (Months 7–9)

| Sprint | Focus |
|---|---|
| S13 | News Pipe: RSS/feed connectors for major African financial news sources |
| S14 | NLP enrichment: spaCy NER to link news to AEDP entity IDs; sentiment classification |
| S15 | Regulatory Pipe: announcement portals for JSE (SENS), NGX, NSE |
| S16 | `GET /v1/news` and `GET /v1/filings` API endpoints |

---

### Epic 2.4: ESG Pipe (Months 9–11)

| Sprint | Focus |
|---|---|
| S17 | ESG Pipe: World Bank and AfDB public ESG data ingestion |
| S18 | ESG Pipe: company sustainability report parsing (PDF extraction) for top 50 JSE/NGX issuers |
| S19 | ESG score computation: AEDP-derived ESG score model v1 |
| S20 | `GET /v1/esg` API endpoint |

---

### Epic 2.5: GraphQL API (Months 9–11)

| Sprint | Focus |
|---|---|
| S17 | Strawberry GraphQL setup, schema generation from existing data models |
| S18 | Cross-entity queries: instruments + issuer + prices in a single query |
| S19 | GraphQL documentation in developer portal |

---

### Epic 2.6: Paid API Tiers Live (Months 10–11)

| Sprint | Focus |
|---|---|
| S19 | Stripe integration: subscription billing, webhook for tier upgrades/downgrades |
| S20 | Starter tier live: 1,000 req/min, 3yr history, 3 exchanges |
| S20 | Professional tier live: 5,000 req/min, full history, all exchanges |
| S21 | Usage dashboard for API consumers (your calls this month, limit remaining) |

**Exit criteria:** First paying customer on Starter or Professional tier.

---

### Epic 2.7: JavaScript SDK (Months 11–12)

| Sprint | Focus |
|---|---|
| S21 | `@aedp/sdk` npm package: same coverage as Python SDK |
| S22 | WebSocket support in JS SDK |
| S22 | TypeScript types for all response models |
| S22 | npm publish and JS quickstart in developer portal |

---

### Epic 2.8: Identity Resolution v2 (Months 12–14)

| Sprint | Focus |
|---|---|
| S23 | ML-assisted entity matching: replace rule-based fuzzy matching with a trained similarity model |
| S24 | Identity resolution coverage target: ≥ 90% of all listed instruments linked to an issuer |

---

### Epic 2.9: ASEA Partnership (Month 9–12)

| Sprint | Focus |
|---|---|
| S17 | Prepare ASEA partnership proposal (product deck + data access ask) |
| S18 | First ASEA outreach meeting |
| S20–24 | Negotiation, MOU drafting, agreement signing |

---

## Phase 2 Success Criteria

| Metric | Target |
|---|---|
| Paying API customers | ≥ 10 |
| Monthly Recurring Revenue | ≥ $5,000 |
| Exchanges with real-time data | ≥ 2 |
| Exchange data agreements signed | ≥ 2 |
| Data latency (real-time exchanges) | < 500ms |
| Developer portal active keys | ≥ 200 |
| WebSocket API live | Yes |
| ASEA partnership | MOU signed |
