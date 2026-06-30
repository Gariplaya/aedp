# AELP Leverage Strategy

## What AELP Actually Is

Understanding AELP's real nature is essential before deciding how to leverage it.

| Attribute | Detail |
|---|---|
| **Operated by** | African Securities Exchanges Association (ASEA) — an industry association |
| **Funded by** | African Development Bank (AfDB) + KOAFEC trust fund |
| **Built by** | DirectFN Ltd (Sri Lanka-based fintech) |
| **Hosted on** | Oracle Cloud Infrastructure (OCI) |
| **Phase 1 exchanges** | JSE, NGX, EGX, NSE, BRVM, Bourse de Casablanca, SEM |
| **Phase 2 exchanges** | BSE (Botswana), GSE (Ghana) + 6 more toward 15 total |
| **Broker coverage** | 30+ onboarded broker firms |
| **Data it exposes** | Live order books, market depth — to participating licensed brokers only |
| **Public API** | None. AELP is a closed broker-to-broker network. |

**The critical reality:** AELP is not a data API. It is a regulated, closed trading network for licensed brokers. There is no AELP endpoint to call. Access requires a formal relationship with ASEA or one of its participating institutions.

---

## Five Paths to Leverage AELP

Listed in priority order:

### Path 1: ASEA Partnership (Recommended First Move)

**What:** Approach ASEA directly and propose AEDP as the official data intelligence layer of the AELP ecosystem.

**Why this works:**
- ASEA is an industry association — their mandate is to grow the ecosystem, not compete within it
- ASEA has no incentive or capacity to build a data platform; they want someone to build it
- AEDP is clearly complementary (data/intelligence) to AELP (execution/trading)
- AfDB and ASEA are actively looking for projects that deepen African capital market infrastructure

**What to offer:** Build AEDP as the data layer that makes AELP more valuable. Offer free analytics access to ASEA, participating exchanges, and brokers during Phase 1 in exchange for:
- Aggregated normalized data feed from AELP Link
- ASEA endorsement and introductions to member exchanges
- Inclusion in AELP onboarding materials for brokers

**Action:** Draft a formal partnership proposal to ASEA. This should come after a working product exists (Phase 1 complete) — not before.

---

### Path 2: DirectFN Data Agreement

**What:** Negotiate directly with DirectFN Ltd, the company that built and operates the AELP Link system.

**Why this works:**
- DirectFN already has normalized, cross-market data from operating AELP
- They are a commercial company (unlike ASEA) — they can license data independently
- They have a strategic interest in a downstream data platform that makes their infrastructure more valuable

**What to offer:** A data redistribution/licensing agreement. AEDP pays for a normalized data feed; DirectFN gains a channel that validates and extends the value of their AELP investment.

**Risk:** DirectFN may be contractually constrained by their ASEA/AfDB agreement from monetizing AELP data independently. Verify this before engaging.

---

### Path 3: Per-Exchange Direct Data Agreements

**What:** Go directly to the commercial data services arm of each exchange.

| Exchange | Data Service |
|---|---|
| JSE | JSE DataLink (real-time + EOD products) |
| NGX | NGX Data Services |
| EGX | EGX Market Data (contact via exchange) |
| NSE | NSE Data Services |
| BRVM | BRVM Data (via Bourse Régionale) |

**Why this works:**
- Each exchange already licenses its own data independently of AELP
- This gives AEDP the same underlying data without needing AELP access
- Multiple exchange agreements collectively deliver what AELP aggregates

**Approach:** Start with JSE and NGX (largest markets, most developed data services). Use early agreements as reference deals when negotiating with smaller exchanges.

---

### Path 4: Broker Data Partnerships

**What:** Partner with 2–3 of the 30+ AELP-onboarded brokers.

**Why this works:**
- Brokers receive live market data feeds via AELP Link
- AEDP is not competing with brokers — it provides analytics that helps their clients
- A broker giving AEDP data access in exchange for free analytics dashboards for their clients is a clear win-win

**What to offer:** White-label analytics portal for the broker's clients, in exchange for normalized data feeds from the broker's AELP connection.

---

### Path 5: Build First, Negotiate Later

**What:** Build AEDP on public data first. Negotiate real-time and premium access once there is a live, credible product.

**Why this works:**
- Exchanges and ASEA negotiate differently with a working product than with a pitch deck
- Public EOD data is sufficient for Phase 1 (instruments, corporate actions, reference data, EOD prices)
- This path requires zero agreements to start and de-risks the entire strategy

**What's achievable on public data:**
- Full instrument master for all 7 exchanges (publicly listed securities registers)
- End-of-day prices (published on exchange websites daily)
- Corporate actions (announcements published on exchange portals)
- Regulatory filings
- FX rates (public free-tier providers)
- Macro/economic data (World Bank, IMF, AfDB)
- News (RSS + licensed aggregators)

**This is the default starting point for Phase 1.**

---

## Recommended Approach

| Timeline | Action |
|---|---|
| Month 1–3 | Build on public data. Zero dependencies. |
| Month 3–6 | Initiate direct exchange data conversations (JSE and NGX first) |
| Month 6–9 | Approach DirectFN with a working product to show |
| Month 9–12 | Formally approach ASEA for partnership once credibility is established |
| Month 12+ | Deepen ASEA/AELP integration as a recognized ecosystem partner |

---

## What Not to Do

- Do not build AEDP as a technical dependency on AELP's infrastructure (OCI, DirectFN systems) — you have no control over it
- Do not wait for AELP access before starting — you will never launch
- Do not position AEDP as competing with AELP's trading function
- Do not approach ASEA cold without a working product to demonstrate
