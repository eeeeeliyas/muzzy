# Memory Management

> How AI agents store and update long-term memory. The repository is the memory; your context window is not.

**Owner:** Mustafa
**Last updated:** 2026-06-07
**Related:** [context-loading.md](context-loading.md), [agent-behavior-guidelines.md](agent-behavior-guidelines.md), [../CONTRIBUTING.md](../CONTRIBUTING.md)

---

## The principle

Durable knowledge lives in this repository, in one authoritative file each. Your context window is temporary working memory. When you learn something that should persist, put it in the repo.

## When you learn something durable

1. **Decide if it's durable.** A new fact, decision, process, or preference that should outlast this conversation?
2. **Find its one home.** Use [architecture.md](../docs/architecture.md) and the folder boundaries to pick the single correct file.
3. **Propose the edit** to that file, following [documentation standards](../docs/documentation-standards.md). Don't restate it in multiple places.
4. **Cross-link** from related docs if needed (link, don't copy).

## Where common things live

| Type of knowledge | Home |
|-------------------|------|
| A decision and its reasoning | [decision record template](../templates/decision-record-template.md) in the relevant area |
| A new fact about CoderCo | [coderco-affiliate.md](../business-os/offers/coderco-affiliate.md) |
| A KPI or target | [kpis.md](../team/performance/kpis.md) / [quarterly-objectives.md](../goals/quarterly-objectives.md) |
| A new process step | the relevant SOP in [operations/sops](../operations/sops/README.md) |
| A voice/content learning | [content-principles.md](../knowledge/content/content-principles.md) or [audience-insights.md](../knowledge/content/audience-insights.md) |
| A new tool/integration | [tooling.md](../automation/tooling.md) / [integrations.md](../automation/integrations.md) |

## Retrieval

- Re-read the authoritative file when you need current truth; don't trust stale internal memory.
- Use [context-loading.md](context-loading.md) to load efficiently.

## Hygiene

- Mark unknowns `[TODO]` rather than guessing.
- Retire outdated info to [archive/](../archive/README.md) rather than deleting context.
- Keep one fact in one place (single source of truth).

## RAG / semantic search note

Because files are modular, single-topic, and descriptively named, they index well for semantic search and retrieval-augmented generation. Preserve this by keeping new content focused and well-headed ([documentation standards](../docs/documentation-standards.md)).
