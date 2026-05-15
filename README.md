# startup-cto-skills

startup-cto-skills 是给创始人、独立开发者和小团队使用的 AI CTO 工作流，帮助你做 MVP 范围、技术栈、架构、安全、招聘、build-vs-buy 和上线决策。 欢迎大家 star 这个仓库，也欢迎 fork、提 issue 或提交 PR 一起完善。

startup-cto-skills provides CTO-style operating workflows for founders and indie hackers. It helps small teams make pragmatic technical decisions without prematurely hiring a full-time technical executive. If this repository helps you, please star it, follow the maintainer on GitHub, and open issues for workflows you want to see next.

---

## Installation

`startup-cto-skills` is a repository of reusable instruction bundles centred on `SKILL.md`.
Each `skills/<topic>` directory is one installable unit. Copy the whole folder, not
only `SKILL.md`, because future versions may include `references/`, assets, scripts,
or README context.

### 1. Codex

Codex can use these folders directly as local skills. This is the simplest installation path.

**Clone the repo**

```bash
git clone https://github.com/wdzhwsh4067/startup-cto-skills.git
cd startup-cto-skills
```

**Install one skill**

```bash
mkdir -p ~/.codex/skills
cp -R skills/architecture-review ~/.codex/skills/
```

**Install all current skills**

```bash
mkdir -p ~/.codex/skills
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Update after pulling new changes**

```bash
git pull
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Finish**

- Restart Codex so newly added skills are picked up.
- Then ask naturally, for example: `Scope the MVP for this SaaS idea.` or `Review my startup architecture before launch.`

If you prefer not to use the terminal, copying the `skills/<topic>` folder(s) into
`~/.codex/skills/` manually works as well.

### 2. Claude Code

**Primary method: Plugin marketplace installation**

After this repository is published as a Claude Code plugin marketplace, installation can be done with:

```bash
# Add the marketplace (one-time)
/plugin marketplace add https://github.com/wdzhwsh4067/startup-cto-skills

# Install the plugin
/plugin install startup-cto-skills

# Reload to apply
/reload-plugins
```

All skills in this pack are available automatically after reload.

**Alternative: subagent wrapper**

If you prefer manual control over individual skills, create a user-level subagent:

```bash
mkdir -p ~/.claude/agents
cp skills/architecture-review/SKILL.md ~/.claude/agents/architecture-review.md
```

Then open `~/.claude/agents/architecture-review.md` and make sure the frontmatter is valid
for Claude Code subagents:

```yaml
---
name: architecture-review
description: Review startup product architecture for correctness, simplicity, scaling path, data model, API boundaries, reliability, security, observability, and operational risk.
---
```

After that, start a new Claude Code session or open `/agents`, and invoke it naturally or explicitly:

```text
Use the architecture-review subagent to help with my workflow.
```

If you prefer commands instead of subagents, create a project or user command under
`.claude/commands/` or `~/.claude/commands/` and paste or adapt the corresponding
`SKILL.md` content there.

Official Claude Code docs:

- [Subagents](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [Slash commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands)

### 3. Other agents or manual use

If your agent supports reusable prompt files, system prompts, or agent profiles, the minimum
portable unit is the skill directory itself:

```text
skills/<topic>/
└── SKILL.md
```

In that case:

1. Copy the whole skill directory into your prompt library or project.
2. Preserve `SKILL.md` and any future `references/`, `assets/`, or `scripts/` files together.
3. Adapt the frontmatter and body to the target agent's native format if needed.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wdzhwsh4067/startup-cto-skills&type=Date&cache_bust=2026-05-15T20)](https://star-history.com/#wdzhwsh4067/startup-cto-skills&Date)


## Skill index

| Skill | Status | Purpose | Trigger keywords |
|-------|--------|---------|-----------------|
| [`architecture-review`](skills/architecture-review/SKILL.md) | Beta | Review startup product architecture for correctness, simplicity, scaling path, data model, API boundaries, reliability, security, observability, and operational risk | "architecture-review", "architecture review", "architecture" |
| [`build-vs-buy`](skills/build-vs-buy/SKILL.md) | Beta | Make build-versus-buy decisions for startup infrastructure, including auth, billing, email, search, AI, CRM, analytics, support, storage, observability, and compliance tooling | "build-vs-buy", "build vs buy", "build" |
| [`hiring-plan`](skills/hiring-plan/SKILL.md) | Beta | Build a technical hiring plan for early-stage startups, including role definition, founder bottleneck, contractor versus employee, interview loop, trial project, scorecard, and onboarding plan | "hiring-plan", "hiring plan", "hiring" |
| [`launch-readiness`](skills/launch-readiness/SKILL.md) | Beta | Audit startup launch readiness across product flows, onboarding, payments, analytics, support, monitoring, legal pages, security, rollback, and founder operating checklist | "launch-readiness", "launch readiness", "launch" |
| [`mvp-scope`](skills/mvp-scope/SKILL.md) | Beta | Scope an MVP for founders and indie hackers by narrowing user, painful workflow, must-have features, launch criteria, learning goals, and cut lines | "mvp-scope", "mvp scope", "mvp" |
| [`security-baseline`](skills/security-baseline/SKILL.md) | Beta | Create a practical startup security baseline covering secrets, authentication, authorization, backups, logging, dependency updates, access control, incident response, and customer trust | "security-baseline", "security baseline", "security" |
| [`startup-cto`](skills/startup-cto/SKILL.md) | Beta | Practical CTO replacement workflow for founders and indie hackers | "startup-cto", "startup cto", "startup" |
| [`tech-stack`](skills/tech-stack/SKILL.md) | Beta | Choose a pragmatic startup tech stack based on team skill, product type, AI needs, data sensitivity, speed, cost, deployment path, integrations, and migration risk | "tech-stack", "tech stack", "tech" |

> **Adding a new skill?** Create a new `skills/<topic>/SKILL.md`, keep the frontmatter clear, and add a row to the index above.

---

## architecture-review

**What it does** — Review startup product architecture for correctness, simplicity, scaling path, data model, API boundaries, reliability, security, observability, and operational risk.

**Key workflow**

- Identify core user flows, components, data stores, queues, integrations, and external services.
- Find single points of failure, hidden complexity, weak boundaries, and data consistency risks.
- Separate must-fix issues from future-scale issues.
- Recommend the smallest architecture that supports the next milestone.

**Primary output** — Return `Architecture map`, `Risks`, `Simplifications`, `Must-fix items`, and `Next milestone design`.

**Reference files**

```text
skills/architecture-review/
└── SKILL.md
```
---

## build-vs-buy

**What it does** — Make build-versus-buy decisions for startup infrastructure, including auth, billing, email, search, AI, CRM, analytics, support, storage, observability, and compliance tooling.

**Key workflow**

- Define the job, risk, switching cost, integration burden, and budget.
- Compare build, buy, open-source, and manual operations.
- Evaluate time-to-market, data ownership, compliance, lock-in, reliability, customization, and team expertise.
- Recommend decision and revisit trigger.

**Primary output** — Return `Decision table`, `Recommendation`, `Vendor questions`, `Revisit trigger`, and `Implementation plan`.

**Reference files**

```text
skills/build-vs-buy/
└── SKILL.md
```
---

## hiring-plan

**What it does** — Build a technical hiring plan for early-stage startups, including role definition, founder bottleneck, contractor versus employee, interview loop, trial project, scorecard, and onboarding plan.

**Key workflow**

- Identify bottleneck: product, backend, frontend, design, data, AI, DevOps, security, QA, support, or leadership.
- Decide employee, contractor, agency, advisor, or no-hire.
- Write role outcomes, interview scorecard, trial task, and first 30 days.
- Avoid prestige hiring that does not remove the bottleneck.

**Primary output** — Return `Hiring diagnosis`, `Role spec`, `Interview loop`, `Trial project`, and `Onboarding plan`.

**Reference files**

```text
skills/hiring-plan/
└── SKILL.md
```
---

## launch-readiness

**What it does** — Audit startup launch readiness across product flows, onboarding, payments, analytics, support, monitoring, legal pages, security, rollback, and founder operating checklist.

**Key workflow**

- Test critical path: signup, onboarding, payment, core action, support, and cancellation.
- Check analytics, error tracking, logs, backups, status communication, and rollback.
- Prepare support macros, FAQ, pricing, terms/privacy links, and launch copy.
- Define what to monitor in the first 24 hours.

**Primary output** — Return `Launch checklist`, `Blockers`, `Monitoring plan`, `Support scripts`, and `Day-one operating plan`.

**Reference files**

```text
skills/launch-readiness/
└── SKILL.md
```
---

## mvp-scope

**What it does** — Scope an MVP for founders and indie hackers by narrowing user, painful workflow, must-have features, launch criteria, learning goals, and cut lines.

**Key workflow**

- Identify target user, urgent problem, buying trigger, and current workaround.
- Define the single workflow the MVP must complete.
- Split features into must-have, demo-only, later, and delete.
- Write acceptance criteria and launch metrics.
- Create a two-week or four-week build plan.

**Primary output** — Return `MVP thesis`, `Feature cuts`, `Acceptance criteria`, `Launch metric`, and `Build plan`.

**Reference files**

```text
skills/mvp-scope/
└── SKILL.md
```
---

## security-baseline

**What it does** — Create a practical startup security baseline covering secrets, authentication, authorization, backups, logging, dependency updates, access control, incident response, and customer trust.

**Key workflow**

- Identify sensitive data, user roles, integrations, and threat exposure.
- Check secrets, auth, permissions, data retention, backups, logs, monitoring, dependencies, admin access, and support tooling.
- Prioritize fixes by customer trust and exploitability.
- Draft a plain-English security posture for customers or investors.

**Primary output** — Return `Security checklist`, `Critical fixes`, `30-day baseline`, `Customer answers`, and `Incident prep`.

**Reference files**

```text
skills/security-baseline/
└── SKILL.md
```
---

## startup-cto

**What it does** — Practical CTO replacement workflow for founders and indie hackers.

**Key workflow**

- Define the business-critical user journey.
- Split the roadmap into `learn`, `sell`, `retain`, and `scale` work.
- Choose architecture by constraints: solo-founder speed, team familiarity, hosting cost, security exposure, data model, integrations, and migration path.
- Create a build-vs-buy table for auth, billing, email, analytics, search, storage, AI, CRM, support, and observability.
- Define a minimum security baseline: secrets, auth, backups, logging, access control, dependency updates, incident response, and data deletion.

**Primary output** — `CTO diagnosis:` product stage, main bottleneck, technical risk.; `Recommended path:` concrete stack, architecture, or decision.; `Tradeoff table:` option, upside, downside, when to switch.; `30/60/90-day plan:` milestones with acceptance criteria.; `Risks to watch:` security, reliability, compliance, team, cost..

**Reference files**

```text
skills/startup-cto/
└── SKILL.md
```
---

## tech-stack

**What it does** — Choose a pragmatic startup tech stack based on team skill, product type, AI needs, data sensitivity, speed, cost, deployment path, integrations, and migration risk.

**Key workflow**

- Capture team skills, product requirements, deadline, budget, and scale needs.
- Compare boring default options before exotic ones.
- Evaluate frontend, backend, database, auth, payments, storage, AI, hosting, observability, and analytics.
- Identify migration triggers and lock-in risks.

**Primary output** — Return `Recommended stack`, `Tradeoff table`, `Avoid list`, `Migration plan`, and `First setup tasks`.

**Reference files**

```text
skills/tech-stack/
└── SKILL.md
```
---

## Shared design principles

All skills in this collection follow these rules:

1. **Output-first** — every skill should produce a message, checklist, memo, script, audit, or decision artifact the user can use immediately.
2. **Evidence-grounded** — do not invent facts, documents, claims, numbers, policies, prices, citations, or legal/financial conclusions.
3. **Workflow-specific** — each skill focuses on one concrete job instead of becoming a generic assistant.
4. **Portable by design** — every skill is self-contained in its own directory and can be copied independently.
5. **Safe boundaries** — regulated areas include clear reminders to verify with qualified professionals or primary sources.

## Adding a new skill

To add a skill to this collection:

**1. Create a directory**

```text
skills/<new-skill-name>/
```

**2. Add the required file**

| File | Required | Purpose |
|------|----------|---------|
| `SKILL.md` | Yes | Frontmatter (`name`, `description`) plus workflow rules loaded by the agent |
| `references/*.md` | Optional | Longer rule files, examples, policies, templates, or checklists |
| `scripts/*` | Optional | Deterministic tools for repeatable file or data operations |

**3. Frontmatter template**

```yaml
---
name: <new-skill-name>
description: One-sentence description of what the skill does, when to trigger it, and what it returns.
version: 0.1.0
---
```

**4. Update this README**

Add a row to the [Skill index](#skill-index) table and, if useful, add a short section describing the new skill.

**5. Status labels**

| Label | Meaning |
|-------|---------|
| `Draft` | Rules defined; not yet tested on realistic examples |
| `Beta` | Tested on examples; edge cases may remain |
| `Stable` | Validated on real workflows; rules are settled |
