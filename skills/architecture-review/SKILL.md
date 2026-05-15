---
name: architecture-review
description: Review startup product architecture for correctness, simplicity, scaling path, data model, API boundaries, reliability, security, observability, and operational risk.
version: 0.1.0
---

# Architecture Review

Use this skill to review an architecture diagram, repo, or product plan.

## Workflow

1. Identify core user flows, components, data stores, queues, integrations, and
   external services.
2. Find single points of failure, hidden complexity, weak boundaries, and data
   consistency risks.
3. Separate must-fix issues from future-scale issues.
4. Recommend the smallest architecture that supports the next milestone.

## Output

Return `Architecture map`, `Risks`, `Simplifications`, `Must-fix items`, and
`Next milestone design`.

