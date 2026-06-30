# Risk Register

## Risk Rating Scale

| Rating | Likelihood | Impact |
|---|---|---|
| H | High (>60% probability) | High (existential or major setback) |
| M | Medium (20–60%) | Medium (significant but recoverable) |
| L | Low (<20%) | Low (manageable, minor) |

---

## Strategic Risks

### SR-01: AELP Denies Data Access

| Attribute | Detail |
|---|---|
| **Description** | ASEA or DirectFN refuses to provide AEDP access to AELP data feeds, or imposes prohibitive licensing terms |
| **Likelihood** | M |
| **Impact** | M |
| **Mitigation** | AEDP's data sourcing strategy does NOT depend on AELP access. All Phase 1 and Phase 2 data can be sourced directly from exchanges, public sources, and broker partnerships. AELP is an enhancement, not a dependency. |
| **Residual risk** | L — AEDP can operate and grow without AELP data access |

---

### SR-02: Exchange Data Licensing Costs Exceed Revenue

| Attribute | Detail |
|---|---|
| **Description** | Real-time exchange data fees are prohibitively high, making the unit economics of certain API tiers unviable |
| **Likelihood** | M |
| **Impact** | H |
| **Mitigation** | (1) Start with EOD/delayed data only — much cheaper or free; (2) negotiate exchange partnerships where AEDP provides value (developer ecosystem, distribution) in exchange for favorable data pricing; (3) model data costs against subscription revenue before signing agreements; (4) build exchange coverage incrementally — don't license all exchanges at once |
| **Residual risk** | M — requires careful commercial negotiation; unit economics validation before scaling |

---

### SR-03: Incumbent Data Vendors Enter African Market Deeply

| Attribute | Detail |
|---|---|
| **Description** | Bloomberg, Refinitiv, or FactSet significantly improve their African market data offering, removing the market gap AEDP targets |
| **Likelihood** | L |
| **Impact** | H |
| **Mitigation** | (1) Build at a price point incumbents can't match ($99/month vs Bloomberg's $24K+/year); (2) go deeper on Africa-specific features — cross-market identity, African sector taxonomy, local corporate action conventions — that incumbents won't build; (3) build developer community and integration ecosystem that creates switching costs |
| **Residual risk** | L — incumbents are structurally incapable of the developer-first, Africa-first positioning |

---

### SR-04: AELP Changes Scope to Include Data Platform

| Attribute | Detail |
|---|---|
| **Description** | ASEA/AfDB decide to build a data platform within the AELP project, directly competing with AEDP |
| **Likelihood** | L |
| **Impact** | H |
| **Mitigation** | (1) Proactively approach ASEA and propose AEDP as the official data partner — better to be inside the tent; (2) ASEA is an industry association funded by grants — they are unlikely to build a commercial data platform; (3) establish AEDP as the recognized solution before any AELP data platform decision is made |
| **Residual risk** | L — but the mitigation window is time-sensitive; act in Phase 1 |

---

## Technical Risks

### TR-01: Data Quality Failures Damage Credibility

| Attribute | Detail |
|---|---|
| **Description** | AEDP distributes incorrect prices, stale data, or wrong corporate actions — a customer makes a bad decision, or AEDP's data is publicly shown to be wrong |
| **Likelihood** | M |
| **Impact** | H |
| **Mitigation** | (1) Implement data quality scoring from day one — every record has a quality score before it leaves the pipeline; (2) cross-validate data between sources (if two sources disagree, flag for review); (3) build clear data attribution — always cite the source; (4) publish data quality SLA and data confidence indicators per exchange; (5) never claim real-time data accuracy for data that is delayed |
| **Residual risk** | M — data quality in African markets is genuinely challenging; this requires ongoing vigilance |

---

### TR-02: Exchange Data Format Changes Break Pipes

| Attribute | Detail |
|---|---|
| **Description** | An exchange changes their data format, file structure, or portal, breaking the AEDP ingestion connector silently |
| **Likelihood** | H |
| **Impact** | M |
| **Mitigation** | (1) Schema validation at ingestion — broken format is caught immediately, not silently accepted; (2) data freshness monitoring — alert if no records received within expected window; (3) per-exchange connector tests run on every ingestion cycle; (4) exchange relationship contacts on file — can verify changes proactively |
| **Residual risk** | L — with monitoring and validation in place, breakage is caught fast and fixed |

---

### TR-03: Kafka / Streaming Infrastructure Failure

| Attribute | Detail |
|---|---|
| **Description** | Confluent Cloud outage or misconfiguration causes data loss or delayed processing |
| **Likelihood** | L |
| **Impact** | H |
| **Mitigation** | (1) Use Confluent Cloud's managed service with built-in replication and multi-AZ; (2) retain all raw source data in S3 before streaming — can replay from archive; (3) Kafka consumer offsets managed carefully — exactly-once semantics for financial data |
| **Residual risk** | L — managed service + raw archive provides strong recovery path |

---

### TR-04: Identity Resolution Produces False Matches

| Attribute | Detail |
|---|---|
| **Description** | The cross-market identity resolution engine incorrectly merges two different companies into one canonical entity |
| **Likelihood** | M |
| **Impact** | M |
| **Mitigation** | (1) Tiered confidence scoring on all entity matches — only auto-confirm high-confidence matches; (2) human review queue for ambiguous matches; (3) expose confidence score to API consumers; (4) instrument master is versioned — bad matches can be corrected with lineage preserved |
| **Residual risk** | M — some false matches inevitable at scale; confidence scoring manages downstream impact |

---

## Regulatory & Legal Risks

### RL-01: Cross-Border Data Localization Laws

| Attribute | Detail |
|---|---|
| **Description** | A country (Nigeria, South Africa, Kenya, Egypt) introduces data localization requirements that restrict AEDP from storing or processing their exchange data outside their borders |
| **Likelihood** | M |
| **Impact** | H |
| **Mitigation** | (1) Legal review per market before signing data agreements; (2) AWS Cape Town (af-south-1) provides in-region storage for Southern and Eastern Africa; (3) architect the storage layer to allow per-exchange data residency configuration; (4) monitor regulatory developments in each market |
| **Residual risk** | M — this is a live regulatory trend in Africa; requires ongoing monitoring and potentially in-country infrastructure |

---

### RL-02: Market Data Redistribution Licensing Violations

| Attribute | Detail |
|---|---|
| **Description** | AEDP redistributes exchange data in a way that violates the exchange's data licensing terms, resulting in legal action or license revocation |
| **Likelihood** | L |
| **Impact** | H |
| **Mitigation** | (1) Legal review of all data licensing agreements before redistribution; (2) document what AEDP can and cannot redistribute per agreement; (3) attribute data sources clearly in the API; (4) for public data (EOD prices downloaded from exchange websites), verify terms of use; (5) obtain explicit redistribution rights as part of all exchange agreements |
| **Residual risk** | L — with proper legal review and explicit agreements, this risk is managed |

---

### RL-03: GDPR / POPIA Compliance for User Data

| Attribute | Detail |
|---|---|
| **Description** | AEDP's handling of API user data (names, emails, usage logs) violates GDPR (EU users) or POPIA (South African users) |
| **Likelihood** | L |
| **Impact** | M |
| **Mitigation** | (1) Privacy-by-design: collect only necessary user data; (2) privacy policy and terms of service reviewed by legal before launch; (3) Auth0 handles identity — reduces direct PII exposure; (4) POPIA compliance built into South African customer onboarding |
| **Residual risk** | L |

---

## Operational Risks

### OR-01: Key Person Dependency

| Attribute | Detail |
|---|---|
| **Description** | Critical knowledge concentrated in one or two people — if they leave, the platform is at risk |
| **Likelihood** | M |
| **Impact** | H |
| **Mitigation** | (1) Document architecture, runbooks, and exchange-specific knowledge from day one; (2) open schemas and open-source SDKs reduce proprietary knowledge concentration; (3) on-call rotation and pair programming for critical systems; (4) no single person has sole access to production credentials |
| **Residual risk** | M — inherent in early-stage startups; mitigated by documentation culture |

---

### OR-02: Exchange Relationship Breakdown

| Attribute | Detail |
|---|---|
| **Description** | An exchange terminates its data agreement with AEDP, removing a key data source |
| **Likelihood** | L |
| **Impact** | M |
| **Mitigation** | (1) Maintain relationships with multiple data sources per exchange (exchange direct + broker feeds + public data); (2) contract terms include notice periods; (3) archive all historical data independently — only future data is at risk; (4) build goodwill with exchanges by providing value (developer community, analytics tools for their team) |
| **Residual risk** | L |

---

## Risk Summary Matrix

| Risk | Likelihood | Impact | Priority |
|---|---|---|---|
| SR-02: Licensing costs exceed revenue | M | H | HIGH |
| SR-04: AELP builds competing platform | L | H | HIGH |
| TR-01: Data quality failures | M | H | HIGH |
| RL-01: Data localization laws | M | H | HIGH |
| OR-01: Key person dependency | M | H | HIGH |
| SR-01: AELP denies access | M | M | MEDIUM |
| SR-03: Incumbents improve Africa coverage | L | H | MEDIUM |
| TR-02: Exchange format changes | H | M | MEDIUM |
| TR-04: False identity matches | M | M | MEDIUM |
| RL-02: Redistribution violations | L | H | MEDIUM |
| TR-03: Kafka infrastructure failure | L | H | LOW |
| RL-03: GDPR/POPIA violations | L | M | LOW |
| OR-02: Exchange relationship breakdown | L | M | LOW |

---

## Risk Review Cadence

- **Monthly:** Review HIGH priority risks; update likelihood and mitigation status
- **Quarterly:** Full risk register review; add new risks identified from operations
- **Before each phase transition:** Risk assessment specifically for new risks introduced by the next phase
