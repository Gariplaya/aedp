# Data Pipelines — The 11 Pipes

## Pipe Design Principles

Every pipe follows the same pattern:

```
Source → Connector → Validator → Normalizer → Enricher → Kafka Topic
```

1. **Connector:** Handles the source-specific transport (HTTP polling, FTP, WebSocket, file download)
2. **Validator:** Enforces schema, rejects malformed records, flags missing mandatory fields
3. **Normalizer:** Maps source-specific fields to AEDP canonical schema
4. **Enricher:** Adds derived fields (e.g., mid-price from bid/ask, market cap from price × shares)
5. **Kafka Topic:** Every pipe emits to a dedicated topic: `aedp.{exchange}.{pipe}.raw` and `aedp.{exchange}.{pipe}.normalized`

All pipes are stateless. State lives in the data fabric layer downstream.

---

## Pipe 1: Instrument Pipe

**Purpose:** Maintain the security master — every listed instrument across all exchanges.

**Data points per instrument:**
- AEDP Instrument ID (canonical, internal)
- ISIN (when available)
- Exchange ticker / symbol
- Exchange code
- Instrument type (equity, bond, ETF, derivative, REITs, etc.)
- Issuer AEDP Entity ID
- Listed currency
- Listing date, delisting date (when applicable)
- Market segment (main board, AltX, SME board, etc.)
- Lot size, tick size
- Tradeable flag, suspended flag

**Update frequency:** Daily (listings change infrequently, but suspensions and delistings can be intraday)

**Phase 1 source:** Exchange websites (public securities register). Most exchanges publish a CSV or Excel download of all listed instruments.

**Phase 2+ source:** Direct exchange data feed or reference data API

**Kafka topic:** `aedp.{exchange}.instrument.normalized`

---

## Pipe 2: Market Data Pipe

**Purpose:** Prices — end-of-day and (when feeds are licensed) intraday/real-time.

**Data points per record:**
- AEDP Instrument ID
- Exchange
- Date / timestamp (exchange local time + UTC)
- Open, High, Low, Close (OHLC)
- Volume (shares traded)
- Value (notional traded value in local currency)
- Number of trades
- VWAP (Volume Weighted Average Price)
- Adjusted close (corporate action adjusted, maintained by the corporate actions pipe)

**Update frequency:**
- Phase 1: Daily (EOD batch, available next morning for most exchanges)
- Phase 2+: Intraday (per-tick or per-minute bars, requires real-time feed agreement)

**Phase 1 sources:**
- JSE: JSE website EOD download
- NGX: NGX website EOD data
- EGX: EGX website EOD download
- NSE: NSE historical data portal
- BRVM: BRVM website EOD publication

**Kafka topic:** `aedp.{exchange}.marketdata.normalized`

---

## Pipe 3: Order Book Pipe

**Purpose:** Real-time Level 2 market data — bid and ask queues, market depth.

**Data points per record:**
- Instrument ID
- Timestamp (microsecond precision)
- Bid prices (up to 10 levels) and bid sizes
- Ask prices (up to 10 levels) and ask sizes
- Spread (derived)
- Best bid, best ask (top of book)

**Update frequency:** Tick-by-tick (real-time only — this pipe is dormant in Phase 1)

**Phase 2+ sources:** Direct exchange matching engine feeds or AELP Link (if partnership secured)

**Note:** This pipe is the only one that requires a real-time exchange agreement to be useful. Phase 1 will implement the pipe schema and infrastructure, but populate it with synthetic/delayed data for sandbox purposes only.

**Kafka topic:** `aedp.{exchange}.orderbook.raw`

---

## Pipe 4: Trade Pipe

**Purpose:** Record of executed trades — the tape.

**Data points per record:**
- Trade ID
- Instrument ID
- Exchange
- Trade timestamp
- Price
- Volume
- Trade type (on-exchange, off-market, block trade, cross)
- Buy broker / sell broker (where available)
- Settlement date

**Update frequency:** Real-time (tick-by-tick) for Phase 2+; EOD trade summary for Phase 1

**Kafka topic:** `aedp.{exchange}.trade.normalized`

---

## Pipe 5: Corporate Actions Pipe

**Purpose:** All events that affect the economic terms of a security.

**Corporate action types covered:**
| Type | Description |
|---|---|
| Cash dividend | Regular and special dividends; DPS, ex-date, record date, payment date |
| Stock dividend | Scrip dividends, bonus issues |
| Stock split / consolidation | Split ratio, effective date |
| Rights issue | Subscription price, ratio, dates |
| Merger & acquisition | Offer terms, timeline, completion |
| Spin-off / demerger | New entity details, ratio |
| Delisting | Voluntary / involuntary, effective date |
| Name / ticker change | Old vs new identifier, effective date |
| Suspension | Exchange suspension, reason, date |
| Capital reduction | Terms and effective date |

**Update frequency:** Daily scan + real-time for exchange announcements (exchange news feeds)

**Phase 1 source:** Exchange regulatory notice portals (public announcements), company SENS/regulatory filings

**Critical function:** The corporate actions pipe feeds price adjustment factors back to the Market Data Pipe for adjusted price series calculation.

**Kafka topic:** `aedp.{exchange}.corpaction.normalized`

---

## Pipe 6: Settlement Pipe

**Purpose:** Settlement status and cycle information per market.

**Data points:**
- Trade ID reference
- Settlement status (pending, settled, failed, partial)
- Settlement date (T+n per market: JSE T+3, NSE T+3, NGX T+3, EGX T+2)
- Settlement currency and amount
- CSD reference (Central Securities Depository)

**Phase 1 priority:** Low — settlement data requires direct broker/CSD integration. Implement schema and infrastructure; populate later.

**Kafka topic:** `aedp.{exchange}.settlement.normalized`

---

## Pipe 7: Reference Data Pipe

**Purpose:** The master record for all entities that appear in other pipes.

**Entities managed:**
- **Issuers:** Legal name, registered country, incorporation details, LEI (Legal Entity Identifier), sector, industry, sub-industry
- **Exchange identifiers:** All exchange codes, MIC codes, operating hours, holidays, settlement cycles
- **Security cross-references:** ISIN, CUSIP, SEDOL, Bloomberg ticker, Reuters RIC, local exchange symbol — all mapped to AEDP Instrument ID
- **Sector taxonomy:** AEDP's Africa-adapted sector classification (derived from GICS, adjusted for African market structure)
- **Country and currency master:** ISO codes, currency decimals, FX pair references

**Update frequency:** Daily for dynamic fields; on-change for static fields

**Phase 1 source:** Exchange published security registers, GLEIF (LEI database — public), ISO standards (public)

**This pipe feeds identity resolution in the Data Fabric layer.**

**Kafka topic:** `aedp.reference.{entity_type}.normalized`

---

## Pipe 8: FX Pipe

**Purpose:** Currency rates for all markets and currency pairs AEDP needs.

**Currencies:** ZAR, NGN, EGP, KES, XOF, MAD, TZS, BWP, USD, EUR, GBP

**Data points:**
- Currency pair
- Date / timestamp
- Open, High, Low, Close (for daily)
- Spot rate (for intraday)
- Source (central bank, market rate, interbank)

**Update frequency:**
- Phase 1: Daily central bank reference rates (most African central banks publish daily)
- Phase 2+: Intraday market rates

**Phase 1 sources:** Central Bank of Nigeria, South African Reserve Bank, Central Bank of Kenya, Banque Centrale des États de l'Afrique de l'Ouest (BCEAO), free-tier FX APIs (OpenExchangeRates, ExchangeRate-API)

**Kafka topic:** `aedp.fx.rate.normalized`

---

## Pipe 9: ESG Pipe

**Purpose:** Environmental, Social, and Governance scores and underlying metrics per issuer.

**Data points:**
- AEDP Entity ID (issuer)
- ESG score (composite)
- Environmental score + sub-metrics (carbon emissions, water use, waste)
- Social score + sub-metrics (workforce, community, human rights)
- Governance score + sub-metrics (board composition, executive pay, audit quality)
- Data vintage (when the underlying data was collected)
- Source

**Phase 1 sources:** World Bank development indicators (public), AfDB sustainable finance data (public), voluntary company sustainability reports (filed with exchanges), MSCI ESG (licensed when budget allows)

**Update frequency:** Annual or semi-annual (ESG data refreshes slowly)

**Kafka topic:** `aedp.esg.score.normalized`

---

## Pipe 10: Regulatory Pipe

**Purpose:** Regulatory filings, announcements, enforcement actions, and market notices.

**Document types:**
- Company regulatory filings (annual reports, interim results, circulars)
- Exchange regulatory notices (trading halts, rule changes, listing requirements)
- Regulator enforcement actions (SEC Nigeria, CMA Kenya, FSCA South Africa, etc.)
- Material price-sensitive announcements (SENS-style disclosures)

**Processing:** Documents are ingested as structured metadata + full text. Full text is indexed in Elasticsearch for search. Structured fields (company, date, document type, category) go through the normalized path.

**Update frequency:** Real-time (as announcements are published)

**Phase 1 sources:** Exchange news portals (public), regulator websites (public), RSS feeds

**Kafka topic:** `aedp.{exchange}.regulatory.filing`

---

## Pipe 11: News Pipe

**Purpose:** Market-relevant news articles and company mentions.

**Data points:**
- Headline
- Full text (where licensed)
- Publication timestamp
- Source
- Entities mentioned (AEDP Entity IDs resolved via NLP)
- Sentiment score (derived by NLP model)
- Relevance tags (exchange, sector, macro, corporate action, regulatory)

**Processing:** Headlines and text go through NLP enrichment:
1. Named entity recognition → resolve to AEDP Entity IDs
2. Sentiment classification (positive/negative/neutral)
3. Topic classification (earnings, M&A, macro, regulatory, etc.)

**Phase 1 sources:** Public RSS feeds from major African financial news sources, exchange press releases

**Phase 2+ sources:** Licensed news feeds (Reuters, Bloomberg, Dow Jones)

**Kafka topic:** `aedp.news.article.enriched`

---

## Phase 1 Pipe Priority

Not all pipes need to be production-ready at launch. Phase 1 priority order:

| Priority | Pipe | Reason |
|---|---|---|
| 1 | Instrument Pipe | Everything depends on having a security master |
| 2 | Reference Data Pipe | Cross-references and entity master needed by all other pipes |
| 3 | Market Data Pipe | Core product — EOD prices are the minimum viable data product |
| 4 | Corporate Actions Pipe | Required for adjusted price series; critical for data quality |
| 5 | FX Pipe | Needed to normalize prices across currencies |
| 6 | News Pipe | Enables intelligence layer; sources available publicly |
| 7 | Regulatory Pipe | Compliance and analytics products depend on this |
| 8 | ESG Pipe | Sources available publicly; growing demand |
| 9 | Trade Pipe | EOD trade summary available; real-time requires Phase 2 |
| 10 | Settlement Pipe | Requires partner integrations — Phase 2 |
| 11 | Order Book Pipe | Requires real-time feed — Phase 2 |
