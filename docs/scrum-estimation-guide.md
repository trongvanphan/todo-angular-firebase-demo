# Scrum Agile Work Estimation Guide

## Why Estimate?

Estimation in Scrum helps teams:

- **Forecast** how much work can be completed in a Sprint.
- **Identify risk early** — large estimates signal uncertainty or complexity.
- **Facilitate conversation** — the act of estimating surfaces assumptions and gaps in understanding.
- **Track velocity** — a team's average completed Story Points per Sprint, used for mid/long-term planning.

> **Key principle:** Estimates are *relative*, not absolute. A "5" is roughly five times the effort of a "1", not five hours.

---

## 1. Story Points & the Fibonacci Scale

The most common unit of estimation in Scrum is the **Story Point (SP)**. Teams typically use a modified Fibonacci sequence:

| Points | Meaning |
|--------|---------|
| **1** | Trivial. A few minutes, no unknowns. |
| **2** | Simple. Small change, well-understood. |
| **3** | Moderate. Straightforward but requires some thought or testing. |
| **5** | Significant. Multiple files, some design decisions, or moderate complexity. |
| **8** | Complex. Cross-cutting change, integration work, or non-trivial logic. |
| **13** | Large. Approaching the limit of what should be in a single Sprint story. |
| **21** | Very large / epic-like. **Break it down** before Sprint planning. |

The widening gaps (1, 2, 3, 5, 8, 13…) reflect increasing uncertainty — the bigger the task, the less precise the estimate.

### When to use Story Points

- During **Sprint Planning** or **Backlog Refinement** sessions.
- When the team wants to compare the relative size of work items.
- To calculate and track **team velocity** over time.

---

## 2. Planning Poker

**Planning Poker** is the most widely used technique for arriving at a consensus estimate.

### How It Works

1. **Product Owner** reads a User Story and answers clarifying questions.
2. Each team member privately selects a Fibonacci card representing their estimate.
3. On "reveal", everyone shows their card simultaneously.
4. The **highest** and **lowest** estimators explain their reasoning.
5. The team discusses briefly and re-votes until consensus is reached (or close enough).

### Example Session

| Story | Alice | Bob | Carol | Consensus | Discussion |
|-------|-------|-----|-------|-----------|------------|
| "Add email validation to signup form" | 2 | 2 | 3 | **2 SP** | Quick agreement — standard regex check. |
| "Integrate Stripe payment gateway" | 8 | 13 | 5 | **8 SP** | Bob raised security concerns; after discussion, team agreed on 8 with an extra spike for PCI compliance. |
| "Migrate database to PostgreSQL" | 21 | 13 | 21 | **Break down** | Too uncertain. Split into: schema migration (8), data migration script (5), rollback plan (3), QA verification (3). |
| "Fix typo on landing page" | 1 | 1 | 1 | **1 SP** | No discussion needed. |

### Tips

- Set a **time-box** (e.g., 2 minutes per story) to avoid endless debate.
- If the team cannot agree after 3 rounds, take the **average (rounded to nearest Fibonacci)** and move on.
- Remote teams can use online tools like **Scrum Poker**, **PlanITPoker**, or built-in Jira/Linear estimation features.

---

## 3. T-Shirt Sizing

A simpler, coarser technique often used during early roadmap planning or when a team is just forming.

| Size | Approximate Story Point Range | When to Use |
|------|-------------------------------|-------------|
| **XS** | 1 | Trivial bug fix, config change |
| **S** | 2–3 | Small feature, well-scoped change |
| **M** | 5 | Average feature, some integration |
| **L** | 8–13 | Major feature, significant unknowns |
| **XL** | 13+ | Epic — needs decomposition |

### Example

- "Update privacy policy page" → **XS**
- "Add dark mode toggle to settings" → **S**
- "Implement user notification system with push and email" → **M**
- "Build admin dashboard with analytics charts" → **L**
- "Re-architect authentication to support SSO and OAuth2" → **XL** (break down!)

---

## 4. Concrete Examples by Task Type

Below are realistic examples across common development tasks, estimated in Story Points.

### Bug Fixes

| Task | SP | Rationale |
|------|----|-----------|
| Fix CSS alignment on login button | 1 | Single file, visual only |
| Fix null pointer exception on empty cart | 2 | Small code change + unit test |
| Fix race condition in concurrent order processing | 5 | Requires investigation, testing, possibly refactoring |
| Fix intermittent production memory leak | 8 | Deep profiling, uncertain root cause, regression risk |

### Frontend Features

| Task | SP | Rationale |
|------|----|-----------|
| Add "required" asterisk to form labels | 1 | Trivial CSS/template change |
| Implement client-side form validation | 3 | Multiple fields, validation rules, error messages |
| Build filterable, sortable data table component | 5 | Reusable component, pagination, state management |
| Implement drag-and-drop Kanban board | 8 | Complex interaction, accessibility, animation, edge cases |
| Build offline-first Progressive Web App | 13 | Service workers, sync logic, conflict resolution, testing |

### Backend / API

| Task | SP | Rationale |
|------|----|-----------|
| Add a new read-only GET endpoint | 2 | Simple CRUD, existing pattern |
| Implement rate-limiting middleware | 5 | Research, config, testing at scale |
| Design and implement REST API for new resource | 5 | CRUD + validation + tests + docs |
| Integrate third-party SSO provider (OAuth2) | 8 | Security-critical, multiple flows, token management |
| Migrate from monolith to event-driven microservice | 21 | **Break into multiple stories** |

### DevOps / Infrastructure

| Task | SP | Rationale |
|------|----|-----------|
| Update CI pipeline Node.js version | 1 | Config change only |
| Set up staging environment | 3 | Terraform/CDK, basic monitoring |
| Implement blue-green deployment strategy | 5 | Traffic switching, rollback, health checks |
| Migrate production database with zero downtime | 13 | Careful planning, dry runs, rollback plan |

### Documentation / Non-Code

| Task | SP | Rationale |
|------|----|-----------|
| Update README with new environment variable | 1 | Minor text change |
| Write API documentation for 5 endpoints | 3 | Structured, follow existing format |
| Create onboarding guide for new developers | 5 | Multiple sections, screenshots, review |
| Write comprehensive architecture decision record (ADR) | 3 | Structured template, focused scope |

---

## 5. Practical Tips for Teams

### DO

- **Estimate as a team** — the conversation is more valuable than the number.
- **Reference past work** — "Is this bigger or smaller than the Stripe integration we did last Sprint?"
- **Include all effort** — coding, testing, code review, documentation, deployment.
- **Re-estimate if scope changes** — if a "3" turns out to be much harder, update the estimate.
- **Track velocity over 3+ Sprints** before relying on it for forecasting.

### DON'T

- **Don't equate SP to hours** — this defeats the purpose of relative estimation.
- **Don't estimate in isolation** — missed assumptions lead to bad estimates.
- **Don't game velocity** — artificially inflating points doesn't help anyone.
- **Don't spend too long** — if a story is >13 SP, break it down and estimate the pieces.

### Handling Common Situations

| Situation | Recommendation |
|-----------|---------------|
| Team can't agree | Time-box discussion; average and move on |
| Story is too big (>13 SP) | Split into smaller, independently deliverable stories |
| High uncertainty | Add a **Spike** (time-boxed research story) to reduce unknowns first |
| New team, no baseline | Use T-shirt sizing for the first Sprint, then switch to SP |
| External dependency | Estimate your work separately; flag dependency as a risk |

---

## 6. Quick Reference: Estimation Flowchart

```
Is the story well-understood?
├── No → Ask questions / add a Spike (1-2 SP)
│         └── After Spike → Re-estimate with new knowledge
└── Yes → Team estimates using Planning Poker
          ├── Consensus reached → Record estimate, move on
          ├── Large spread (>3 gaps) → Discuss high/low reasoning, re-vote
          └── Estimate ≥ 13 → Break story into smaller pieces, estimate each
```

---

## Summary

| Technique | Best For | Granularity |
|-----------|----------|-------------|
| **Story Points + Planning Poker** | Sprint Planning, Backlog Refinement | Fine-grained |
| **T-Shirt Sizing** | Roadmap planning, early-stage estimation | Coarse |
| **Spikes** | Reducing uncertainty before committing to an estimate | Time-boxed |

Remember: **estimates are predictions, not promises.** The goal is to have informed conversations, not to achieve perfect accuracy. Over time, your team's estimates will naturally improve as you build a shared understanding of your codebase and velocity.
