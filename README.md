# African Exchange Data Platform (AEDP)

**The Intelligence & Innovation Layer Powering African Capital Markets**

> Vision: To be the digital infrastructure layer that unlocks data, drives innovation, and accelerates capital formation across Africa.
>
> Mission: Standardize. Integrate. Inspire. Powering decisions and opportunities across African capital markets.

---

## What is AEDP?

AEDP is a data and intelligence platform that sits as the intelligence layer above Africa's capital markets infrastructure. It ingests, normalizes, and distributes market data from African exchanges and delivers that data — alongside analytics and AI-powered intelligence — through open APIs, SDKs, and SaaS products to developers, financial institutions, researchers, and regulators.

AEDP is purpose-built to complement AELP (African Exchanges Linkage Project), the cross-border trading rails for African exchanges. AELP handles execution; AEDP handles data and intelligence.

```
[African Exchanges] → [AELP: Trading Rails] → [AEDP: Data & Intelligence Platform] → [Consumers]
```

---

## Phase 1 Target Exchanges

| Exchange | Country/Region |
|---|---|
| JSE – Johannesburg Stock Exchange | South Africa |
| NGX – Nigerian Exchange | Nigeria |
| EGX – Egyptian Exchange | Egypt |
| NSE – Nairobi Securities Exchange | Kenya |
| BRVM – Bourse Régionale des Valeurs Mobilières | West Africa (8 countries) |
| BVC – Bourse des Valeurs de Casablanca | Morocco |
| DCSE – Dar es Salaam Stock Exchange | Tanzania |

---

## Documentation Index

| Section | Description |
|---|---|
| [Strategy: Positioning](docs/strategy/positioning.md) | How AEDP relates to AELP and the broader market |
| [Strategy: AELP Leverage](docs/strategy/aelp-leverage.md) | How to leverage AELP without owning it |
| [Strategy: Go-to-Market](docs/strategy/go-to-market.md) | Target segments and customer acquisition sequence |
| [Strategy: Monetization](docs/strategy/monetization.md) | Revenue streams and monetization roadmap |
| [Architecture: Overview](docs/architecture/overview.md) | Five-layer architecture, data flow, system design |
| [Architecture: Data Pipelines](docs/architecture/data-pipelines.md) | The 11 data pipes and data fabric services |
| [Architecture: Tech Stack](docs/architecture/tech-stack.md) | Technology decisions and rationale per infrastructure stage |
| [Architecture: Infrastructure Stages](docs/architecture/infrastructure-stages.md) | Four-stage migration plan: Local → VPS → AWS → Scale |
| [Roadmap: Phased Plan](docs/roadmap/phased-roadmap.md) | Four phases from fabric to scale |
| [Risks: Risk Register](docs/risks/risk-register.md) | Risks, likelihood, impact, and mitigations |

---

## Governance Principles

- **Open Standards** — schemas, APIs, and data formats published openly
- **Data Governance & Stewardship** — clear lineage, quality scoring on every record
- **Privacy, Security & Compliance** — per-market regulatory compliance from day one
- **Transparency & Auditability** — every data decision is traceable

---

## Key Relationships

| Partner | Role | Relationship Type |
|---|---|---|
| AELP / ASEA | Trading rails, exchange connectivity | Strategic partner (not owned) |
| DirectFN Ltd | AELP technology operator | Potential data agreement |
| African Development Bank | AELP funder, development finance | Alignment / grant opportunities |
| Individual Exchanges | Primary data sources | Commercial data licensing |
| Brokers | Distribution channel + data partners | Bilateral partnerships |
| Cloud Provider (AWS) | Infrastructure | Commercial vendor |
