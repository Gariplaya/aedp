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

### Roles

| Developer | GitHub handle | Merge rights |
|---|---|---|
| **Gari (Lead)** | `@Gariplaya` | Merges own PRs after CI passes. Reviews and approves all other PRs. |
| **Other dev(s)** | `@username` | Cannot merge without Gari's approval. CODEOWNERS enforces this on GitHub. |

Gari is the designated code owner for the entire repository (`.github/CODEOWNERS`). GitHub automatically requests his review on every PR raised by another contributor. If a developer pushes a new commit to an open PR after Gari has approved it, the approval is dismissed and a fresh review is required (`dismiss_stale_reviews: true`).

Gari's own PRs do not require a second reviewer — GitHub does not require an author to review their own code. They merge after CI passes.

### Branching

```
main  ──●──────────────────────●──────────────────●──── (always green)
         \                    /                   /
          feat/s03-inst-jse  /  feat/s03-inst-ngx /
           (Gari)           /    (Other dev)      /
                           ↑                     ↑
                    Gari merges own        Gari reviews + approves
                    after CI passes        then other dev merges
```

Branch naming — always include the sprint number:
```
feat/s{N}-{short-description}     new functionality
fix/s{N}-{short-description}      bug fix
chore/s{N}-{short-description}    infrastructure, tooling, config
docs/s{N}-{short-description}     documentation only
schema/s{N}-{short-description}   schema changes
```

Examples:
```
feat/s03-instrument-pipe-jse
feat/s05-market-data-pipe-ngx
fix/s05-fx-rate-normalization
chore/s01-terraform-rds
schema/s04-instrument-add-free-float
```

### Pull Request Rules

| Rule | Detail |
|---|---|
| **CODEOWNERS enforced** | All PRs from non-Gari contributors require `@Gariplaya` approval — blocked by GitHub until approved |
| **CI must pass** | Linting + tests must be green before any merge |
| **Stale review dismissal** | New commits after approval reset the approval — Gari must re-review |
| **Squash merge only** | One commit per issue on `main` — history reads like a changelog |
| **Linear history** | No merge commits on `main` (`required_linear_history: true`) |
| **Issue reference required** | Every PR body must include `Closes #N` — use the PR template |
| **Max branch age: 3 days** | If a branch lives longer, break the work into smaller issues |
| **No force pushes to `main`** | Enforced at repo level |

### Review SLA

- Gari aims to review open PRs **within 4 working hours** of being requested
- If blocked longer than 4 hours, the other dev should flag in standup
- Gari should not let more than 1 open PR sit unreviewed overnight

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
