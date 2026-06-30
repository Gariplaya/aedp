# Sprint Process

## Cadence

- **Sprint length:** 2 weeks
- **Sprint start:** Monday
- **Sprint end:** Friday (end of second week)
- **Sprint 0:** 1-week setup sprint before regular cadence begins

## Ceremonies

### Sprint Planning (Monday, Week 1 — 2 hours max)
1. Product Owner presents the prioritised sprint backlog
2. Team reviews each issue: clarify acceptance criteria, identify blockers
3. Team estimates (story points or T-shirt sizes — keep it simple)
4. Team commits to the sprint goal — one sentence describing what the sprint delivers
5. Issues are moved from `Backlog` → `Sprint` on the GitHub Project board

### Daily Standup (async — post to team channel)
Three questions only:
- What did I complete yesterday?
- What will I work on today?
- Is anything blocking me?

Tech Lead resolves blockers same day.

### Sprint Review (Friday, Week 2 — 1 hour)
- Each engineer demos their completed work against the acceptance criteria
- Only DONE items are demoed (in progress ≠ done)
- Product Owner accepts or rejects each item
- Rejected items go back to backlog with clearer criteria

### Sprint Retrospective (Friday, Week 2 — 45 minutes, after review)
Three columns:
- **Keep:** what worked well this sprint
- **Drop:** what slowed us down or added no value
- **Try:** one concrete change to make next sprint

One action item is assigned per retro and tracked in the next sprint.

---

## Definition of Done

An issue is **Done** when ALL of the following are true:

- [ ] Code is merged to `main` (feature branch → PR → review → merge)
- [ ] Tests exist and pass in CI
- [ ] No new linting errors introduced
- [ ] If it's an API change: OpenAPI spec is updated
- [ ] If it's a schema change: schema version bump + changelog entry
- [ ] If it's a pipe: data quality score computed and logged for at least one ingestion run
- [ ] If it adds infrastructure: Terraform plan applied and reviewed
- [ ] Product Owner has verified the acceptance criteria are met

---

## GitHub Workflow

### Branching

```
main                   ← production-ready code only
├── sprint/s01         ← sprint branch (optional, for large sprints)
├── feat/instrument-pipe-jse
├── feat/market-data-pipe-ngx
├── fix/fx-rate-normalization
└── chore/terraform-eks-setup
```

Branch naming:
- `feat/` — new functionality
- `fix/` — bug fix
- `chore/` — infrastructure, tooling, configuration
- `docs/` — documentation only
- `schema/` — schema changes

### Pull Request Rules
- Minimum 1 reviewer (Tech Lead reviews all schema and API changes)
- PR description must reference the GitHub Issue: `Closes #42`
- CI must pass (linting + tests) before merge
- Squash merge to keep `main` history clean

### Issue Labels

| Label | Use |
|---|---|
| `pipe` | Data ingestion pipe work |
| `fabric` | Data normalization, identity resolution |
| `api` | REST/GraphQL/WebSocket API |
| `infra` | AWS infrastructure, Terraform, K8s |
| `sdk` | SDK development |
| `docs` | Documentation |
| `schema` | Schema changes |
| `devportal` | Developer portal |
| `monitoring` | Observability, alerting |
| `priority:high` | Must complete this sprint |
| `priority:medium` | Should complete this sprint |
| `priority:low` | Nice to have |
| `blocked` | Waiting on external dependency |
| `exchange:jse` | JSE-specific work |
| `exchange:ngx` | NGX-specific work |
| `exchange:egx` | EGX-specific work |
| `exchange:nse` | NSE-specific work |
| `exchange:brvm` | BRVM-specific work |

---

## Story Point Scale

| Points | Meaning |
|---|---|
| 1 | Trivial — config change, small fix, < 1 hour |
| 2 | Small — well understood, < half a day |
| 3 | Medium — some complexity, ~1 day |
| 5 | Large — multi-day, some unknowns |
| 8 | Very large — consider splitting |
| 13 | Too big — must be split before sprint |

---

## Velocity Target (Phase 1)

- Sprint 0: not measured (setup sprint)
- Sprint 1–2: baseline — measure actual velocity, don't commit to targets
- Sprint 3+: target 20–30 points per sprint for a 3-person team
- If consistently below 20: reduce sprint scope or investigate blockers
- If consistently above 30: re-examine estimation calibration
