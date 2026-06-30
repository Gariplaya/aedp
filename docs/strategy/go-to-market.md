# Go-to-Market Strategy

## Principle: Sequence Markets by Friction

Don't try to serve all customer segments at once. Each segment requires different sales motions, different product features, and different pricing. Start with the lowest-friction, highest-signal segment and use traction there to unlock the next.

---

## Customer Segments

### Segment 1: Developers & Fintechs (Phase 1 — Launch Target)

**Who:** Developers building African capital markets products — trading apps, robo-advisors, portfolio trackers, research tools, compliance platforms. Also African fintech startups that need market data but can't afford Bloomberg.

**Pain:** No single, clean, programmatic API for cross-market African data. Every project requires custom per-exchange scraping or expensive incumbent data.

**Offer:** Free tier API access with generous rate limits. SDKs (Python first). Sandbox environment. Interactive documentation.

**Why start here:**
- Low sales friction — developers self-serve
- Fast feedback loop on data quality and API design
- Developer community builds word-of-mouth
- No sales cycle — they sign up and start building

**Success metric:** Active API keys, monthly API calls, GitHub stars, developer community size

**Channels:**
- Developer documentation site
- GitHub presence (open-source SDKs)
- African fintech community spaces (Slack groups, Twitter/X, LinkedIn)
- Partnerships with African tech hubs and accelerators (Andela, Co-creation Hub, iHub)

---

### Segment 2: Research Firms & Academics (Phase 2 — First Revenue)

**Who:** Boutique African capital markets research firms, pan-African investment banks' research desks, academic institutions researching African financial markets, development finance organizations.

**Pain:** African market data is scattered, inconsistent, and expensive. Cross-market historical analysis is nearly impossible without significant data cleaning effort.

**Offer:** Paid data subscriptions — clean historical datasets, corporate actions history, cross-market comparable analysis tools, analytics dashboards.

**Why second:**
- Willing to pay early for quality data
- Less sensitive to product polish than enterprise clients
- Become validators and references ("our data was used in this research paper")
- Relatively small deal sizes — good for proving commercial model

**Pricing:** Monthly/annual subscription tiers. Research tier: $200–$800/month for data access + dashboards.

**Channels:**
- Direct outreach to African financial research firms
- Academic partnerships (university data labs)
- Conference presence (ASEA Annual Conference, Africa Financial Industry Summit)

---

### Segment 3: Asset Managers & Institutional Investors (Phase 3 — Scale Revenue)

**Who:** Pan-African ETF managers, emerging market fund managers (allocating to Africa), sovereign wealth funds, development finance institutions with African equity exposure.

**Pain:** Lack of standardized, reliable data makes pan-African portfolio management operationally expensive. No good cross-market performance attribution, ESG scoring, or risk analytics.

**Offer:** Institutional data feed (real-time or T+0 EOD), portfolio analytics dashboard, ESG data, white-label reporting.

**Why third:**
- Long sales cycles — 6–12 months to close
- Require product maturity and track record (references from Segment 2)
- High deal values — $5K–$50K+/year contracts

**Channels:** Direct enterprise sales, referrals from research firm relationships, fund management conferences.

---

### Segment 4: Brokers, Banks & Custodians (Phase 3 — Scale Revenue)

**Who:** The 30+ brokers onboarded to AELP, African commercial banks with brokerage arms, global custodians with African market operations.

**Pain:** No good analytics to offer their clients. Compliance and regulatory reporting across multiple African markets is manual and expensive.

**Offer:**
- White-label analytics portal for their retail/institutional clients
- Compliance & regulatory reporting dashboards
- Market surveillance tools
- Data distribution as a service (AEDP manages their data vendor relationships)

**Channels:** Direct sales, AELP broker network (if ASEA partnership secured), JSE/NGX broker communities.

---

### Segment 5: Exchanges & Regulators (Phase 4 — Platform Deals)

**Who:** The African exchanges themselves, capital markets regulators (CMA Kenya, SEC Nigeria, FSB South Africa, etc.).

**Pain:** Exchanges want to expand data monetization. Regulators need cross-market surveillance and reporting that they currently can't do.

**Offer:**
- Hosted data distribution infrastructure for exchanges (AEDP manages their data commercial offering)
- Cross-market surveillance dashboards for regulators
- RegTech products (trade reporting, AML pattern detection)
- DR (disaster recovery) data services

**Why last:** These deals require the deepest trust, longest sales cycles, and most mature product.

---

## Pricing Architecture

| Tier | Target | Price | What's Included |
|---|---|---|---|
| Free | Developers | $0 | 100 API calls/min, 1yr history, sandbox |
| Starter | Fintechs, indie devs | $99/month | 1K calls/min, 3yr history, 1 exchange |
| Professional | Research, analytics | $499/month | 5K calls/min, full history, all exchanges, dashboards |
| Enterprise | Institutions, brokers | Custom | Unlimited, real-time, SLA, white-label |
| Exchange/Regulator | Exchanges, regulators | Platform deal | Hosted, custom integration, regulatory modules |

---

## Launch Sequence

```
Phase 1: Developer community → prove data quality, API usability
    ↓
Phase 2: Research firms paying → prove commercial model
    ↓
Phase 3: Institutions + brokers → scale revenue, build credibility
    ↓
Phase 4: Exchanges + regulators → become platform infrastructure
```

Each phase uses the previous phase's traction as social proof for the next segment.
