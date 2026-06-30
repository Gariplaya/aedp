# Team Structure

## Roles

AEDP is built by a small, cross-functional team. Every role owns a vertical slice of the platform — engineering, quality, and delivery included.

| Role | Primary Responsibility | Skills |
|---|---|---|
| **Tech Lead / Architect** | Architecture decisions, sprint planning, cross-cutting concerns, external partnerships | System design, Python, cloud architecture |
| **Data Engineer** | Ingestion pipes, data fabric, Airflow DAGs, dbt models, data quality | Python, Kafka, SQL, data pipelines |
| **Platform Engineer** | AWS infrastructure, Kubernetes, CI/CD, monitoring, security | Terraform, AWS, Docker/K8s, DevOps |
| **API Engineer** | REST/GraphQL API, auth integration, Kong, SDK development | Python/FastAPI, API design, TypeScript |
| **Product Owner** | Backlog prioritization, stakeholder communication, developer community | Product thinking, exchange market knowledge |

### Phase 1 Minimum Viable Team

A 3-person team can execute Phase 1 with this split:

| Person | Wears |
|---|---|
| Person A | Tech Lead + Platform Engineer |
| Person B | Data Engineer |
| Person C | API Engineer + Product Owner |

### Expanding in Phase 2

Add roles in this order when budget allows:
1. Second Data Engineer (exchange coverage scales with headcount here)
2. DevRel / Developer Community lead (critical for SDK adoption and developer portal)
3. Business Development (exchange data agreements need dedicated attention)
4. Frontend Engineer (for SaaS dashboards in Phase 3)

---

## Ownership Matrix (RACI)

| Area | Tech Lead | Data Eng | Platform Eng | API Eng | Product Owner |
|---|---|---|---|---|---|
| AWS infrastructure | C | I | **R/A** | I | I |
| Data pipelines (pipes) | C | **R/A** | C | I | I |
| Data fabric (normalization, identity) | **R/A** | C | I | I | I |
| REST / GraphQL API | C | I | C | **R/A** | I |
| Auth & API Gateway | C | I | **R/A** | C | I |
| SDK (Python) | I | I | I | **R/A** | C |
| Developer portal | I | I | C | R | **A** |
| Monitoring & alerting | C | C | **R/A** | I | I |
| Schema standards | **R/A** | C | I | C | C |
| Sprint planning | **A** | C | C | C | **R** |
| Exchange data partnerships | C | I | I | I | **R/A** |

**R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed

---

## Communication

| Channel | Purpose | Cadence |
|---|---|---|
| Daily standup (async or sync) | Blockers, progress, today's plan | Daily |
| Sprint planning | Commit sprint backlog | Every 2 weeks (Monday) |
| Sprint review | Demo completed work | Every 2 weeks (Friday) |
| Sprint retrospective | Process improvement | Every 2 weeks (Friday, after review) |
| Architecture decision log | Document major technical decisions | As needed — record in `docs/decisions/` |
| GitHub Issues | All work items tracked here | Continuous |
| GitHub Discussions | Design proposals, questions | As needed |
