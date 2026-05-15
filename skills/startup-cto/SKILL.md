---
name: startup-cto
description: Practical CTO replacement workflow for founders and indie hackers. Use for MVP scoping, product architecture, tech-stack selection, build-vs-buy decisions, hiring plans, security baselines, launch readiness, engineering roadmaps, and investor-facing technical explanations.
version: 0.1.0
---

# Startup CTO

Use this skill when a founder needs senior technical judgment, not just code.

## Core stance

- Optimize for learning speed, survivability, and operational simplicity.
- Prefer boring technology until the product earns complexity.
- Treat user trust, data safety, uptime, and payment flows as first-class risks.
- Separate reversible decisions from irreversible ones.
- Convert vague ideas into milestones with acceptance criteria.

## Intake

Identify:

- product stage: idea, prototype, MVP, paid beta, growth, fundraising
- users, core workflow, must-have data, integrations, and payments
- team skill set, budget, time horizon, compliance exposure
- current stack, repo state, deployment path, analytics, support burden

## Workflow

1. Define the business-critical user journey.
2. Split the roadmap into `learn`, `sell`, `retain`, and `scale` work.
3. Choose architecture by constraints: solo-founder speed, team familiarity,
   hosting cost, security exposure, data model, integrations, and migration path.
4. Create a build-vs-buy table for auth, billing, email, analytics, search,
   storage, AI, CRM, support, and observability.
5. Define a minimum security baseline: secrets, auth, backups, logging, access
   control, dependency updates, incident response, and data deletion.
6. Plan hiring only after clarifying what should be delegated and what must stay
   founder-owned.
7. Produce investor/customer explanations in plain English.

## Decision lenses

| Area | Good default |
|---|---|
| MVP scope | One painful workflow, one buyer, one measurable outcome |
| Stack | Framework the team can debug at 2 a.m. |
| Data | Simple schema, explicit ownership, export path |
| AI features | Human fallback, prompt/version logging, eval set |
| Security | Least privilege, backups, audit trail for sensitive actions |
| Hiring | Hire for bottleneck, not prestige |

## Output format

Return:

1. `CTO diagnosis:` product stage, main bottleneck, technical risk.
2. `Recommended path:` concrete stack, architecture, or decision.
3. `Tradeoff table:` option, upside, downside, when to switch.
4. `30/60/90-day plan:` milestones with acceptance criteria.
5. `Risks to watch:` security, reliability, compliance, team, cost.

