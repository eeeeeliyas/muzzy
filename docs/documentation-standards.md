# Documentation Standards

> The rules every document in mustafa-os follows so content stays consistent, human-readable, AI-readable, and maintainable.

**Owner:** Mustafa
**Last updated:** 2026-06-07
**Related:** [../CONTRIBUTING.md](../CONTRIBUTING.md), [architecture.md](architecture.md)

---

## Format

- Markdown only (`.md`).
- One `# H1` title per file.
- Descriptive headings that state the topic, not generic labels.
- Short paragraphs, bullet lists, tables, and checklists over long prose.
- Code, scripts, and templates go in fenced code blocks.

## Document header

Every document starts with:

```md
# Title

> One-sentence purpose statement.

**Owner:** [role or person]
**Last updated:** YYYY-MM-DD
**Related:** [links]
```

## Writing style

Documentation must be:

- **Clear** - plain language, no jargon without definition.
- **Concise** - no filler.
- **Professional** - but in Mustafa's direct voice for anything customer- or content-facing (see [`../ai/brand-voice.md`](../ai/brand-voice.md)).
- **Structured** - predictable sections.
- **Actionable** - the reader knows what to do after reading.

## AI optimisation

To make content easy for AI agents to retrieve and use:

- Use descriptive headings so sections can be matched semantically.
- Keep one topic per file; avoid large monolithic documents.
- Maintain consistent terminology (see [glossary.md](glossary.md)).
- Make relationships explicit with cross-links.
- Avoid duplication so there is one answer per question.

## Training optimisation

To make content easy for new hires to learn from:

- Explain the concept before the steps.
- Include examples (good and bad) where useful.
- State the expected outcome.
- Provide step-by-step instructions and checklists.
- End with what "good" looks like.

## Single source of truth

- Each fact lives in one file. Link to it; do not copy it.
- If two files would say the same thing, one owns it and the other links.
- When information changes, update the one owner.

## Cross-linking

- Link related documents in both directions.
- Use relative links so the repo works on GitHub and locally.
- Folder `README.md` files index their folder and link to siblings.

## Markers and conventions

- `[TODO]` - missing or assumed information needing Mustafa's input.
- `[DRAFT]` - content not yet approved for use.
- Dates in ISO format `YYYY-MM-DD`.

## Quality bar

A document is done when:

- It has the standard header.
- It covers exactly one topic.
- It is linked from its folder `README.md`.
- Related docs are cross-linked.
- There is no duplicated content.
- Unknowns are marked `[TODO]`.
