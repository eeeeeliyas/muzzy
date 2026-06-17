# Integrations

> Connected tools and data sources, including the LinkedIn and TikTok MCP sources that feed content insights and AI agents.

**Owner:** Operations
**Last updated:** 2026-06-07
**Related:** [tooling.md](tooling.md), [../knowledge/content/audience-insights.md](../knowledge/content/audience-insights.md), [../ai/memory-management.md](../ai/memory-management.md)

---

## Content data sources (MCP)

Mustafa's content data is available to AI agents via MCP:

| Source | Provides | Status |
|--------|----------|--------|
| LinkedIn | Posts and performance | Available via MCP `[TODO: confirm/connect]` |
| TikTok | Posts and performance | Available via MCP `[TODO: confirm/connect]` |

Agents can use these to learn what content performs and why, and feed durable lessons back into [content principles](../knowledge/content/content-principles.md) and [audience insights](../knowledge/content/audience-insights.md).

## Business integrations (define and confirm)

| Integration | Connects | Purpose | Status |
|-------------|----------|---------|--------|
| CRM <-> DM platforms | Pipeline + Instagram/LinkedIn/TikTok | Track leads | `[TODO]` |
| Scheduling <-> calendar | Booking + calendar | Appointment setting | `[TODO]` |
| Payments <-> CRM | Checkout + pipeline | Record sales | `[TODO]` |
| CoderCo affiliate | Affiliate tracking | Attribute and track sales | `[TODO]` |

## How to add an integration

1. Define what connects to what and why.
2. Note auth method and who owns it (never store secrets here).
3. Document it in the table and in [tooling.md](tooling.md).

## Security

- Credentials live in a secrets manager, never in this repo ([CONTRIBUTING](../CONTRIBUTING.md)).
- Least-privilege access for every integration.
