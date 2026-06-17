# Automation Workflows

> Automations that handle repeatable tasks so the team focuses on high-value work. Aligns with Mustafa's "delegate everything possible" principle.

**Owner:** Operations
**Last updated:** 2026-06-07
**Related:** [integrations.md](integrations.md), [tooling.md](tooling.md), [../operations/README.md](../operations/README.md)

---

## Principle

Automate the repeatable; keep humans on judgement and relationships. (Same logic as [lead DevOps thinking](../knowledge/devops/lead-devops-thinking.md): automate what's done more than a couple of times.)

## Candidate automations (define and confirm)

| Automation | What it does | Status |
|------------|-------------|--------|
| DM auto-responses / routing | First-touch acknowledgement, routing to setters | `[TODO]` |
| CRM updates | Auto-log conversation stages | `[TODO]` |
| Content scheduling | Auto-publish at set times | `[TODO]` |
| Performance reporting | Pull KPIs into a weekly summary | `[TODO]` |
| Lead notifications | Alert setters to new/hot leads | `[TODO]` |
| Content sourcing | Pull post performance from LinkedIn/TikTok MCP | `[TODO]` |

## How to add an automation

1. Identify a repeatable task that's safe to automate.
2. Define the trigger, steps, and output.
3. Document it here (and the tools used in [tooling.md](tooling.md)).
4. Keep a human in the loop for anything sensitive (sales, money, voice).

## Guardrails

- Never fully automate customer-facing voice without human review (protect [brand voice](../ai/brand-voice.md)).
- Never automate money/refund actions without confirmation.
- Keep secrets out of automation configs ([CONTRIBUTING](../CONTRIBUTING.md)).
