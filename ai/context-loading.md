# Context Loading

> What an AI agent should load, in what order, for which task, to gain enough context efficiently without loading the whole repo.

**Owner:** Mustafa
**Last updated:** 2026-06-07
**Related:** [../AGENTS.md](../AGENTS.md), [memory-management.md](memory-management.md), [../docs/navigation-guide.md](../docs/navigation-guide.md)

---

## Always-load core (every task with output)

1. [brand-voice.md](brand-voice.md)
2. [../personal-os/values-and-principles.md](../personal-os/values-and-principles.md)
3. [../decision-systems/decision-framework.md](../decision-systems/decision-framework.md) (for advice/decisions)

Stop loading once you have enough for the task.

## Task-specific bundles

### Selling / DM support
- [../onboarding/roles/dm-setter/README.md](../onboarding/roles/dm-setter/README.md)
- [../business-os/offers/coderco-affiliate.md](../business-os/offers/coderco-affiliate.md)
- [../business-os/customer-personas.md](../business-os/customer-personas.md)

### Content / editing
- [../knowledge/content/content-principles.md](../knowledge/content/content-principles.md)
- [../onboarding/roles/editor/README.md](../onboarding/roles/editor/README.md)

### CV review
- [../knowledge/cv-writing/devops-cv-knowledge-base.md](../knowledge/cv-writing/devops-cv-knowledge-base.md)

### Recruiter / interview / salary
- [../knowledge/recruitment/recruiter-knowledge-base.md](../knowledge/recruitment/recruiter-knowledge-base.md)

### Career advice / coaching
- [../decision-systems/decision-framework.md](../decision-systems/decision-framework.md)
- [../knowledge/recruitment/recruiter-knowledge-base.md](../knowledge/recruitment/recruiter-knowledge-base.md)

### DevOps technical
- [../knowledge/devops/README.md](../knowledge/devops/README.md)

### Planning / strategy
- [../goals/README.md](../goals/README.md)
- [../business-os/overview.md](../business-os/overview.md)

### Maintaining the repo
- [../CONTRIBUTING.md](../CONTRIBUTING.md)
- [../docs/architecture.md](../docs/architecture.md)

## How to find anything else

- Use folder `README.md` indexes and the [knowledge map](../knowledge/knowledge-map.md).
- File names are predictable (see [navigation guide](../docs/navigation-guide.md)); often you can jump straight to a file.

## Efficiency principles

- Load the minimum needed; don't ingest the whole repo.
- Prefer the single authoritative file over scattered mentions.
- Re-load a file if you need its current truth rather than trusting memory.
