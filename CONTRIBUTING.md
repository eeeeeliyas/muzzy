# Contributing to mustafa-os

This guide explains how to add, edit, and maintain content so the repository stays clean, consistent, and useful for both humans and AI agents.

Read this before making any change.

---

## Golden rules

1. **Single source of truth.** Each piece of information lives in exactly one file. Everywhere else, link to it. Never copy-paste content between files.
2. **One topic per file.** Keep files modular and focused. If a file covers two topics, split it.
3. **Markdown only.** All documentation is `.md`. No proprietary formats.
4. **Write for humans first, AI second.** Be clear, concise, professional, and actionable.
5. **Mark unknowns.** Use `[TODO]` for any information that is missing or assumed, so it is easy to find and fill later.

---

## File and folder naming conventions

- Folders and files: lowercase, hyphen-separated (`dm-setter.md`, `lead-qualification.md`).
- Each folder has a `README.md` that acts as the index for that folder.
- Names must be descriptive and predictable so AI agents can locate files by pattern.
- Dates use ISO format: `YYYY-MM-DD`.
- Templates live in [`templates/`](templates/README.md) and end with `-template.md`.

---

## Document structure standard

Every document should follow this shape:

```md
# Title

> One-sentence purpose statement.

**Owner:** [role or person]
**Last updated:** YYYY-MM-DD
**Related:** [links to related docs]

---

## Section headings (descriptive, not generic)

Content in short paragraphs, bullets, and checklists.
```

Full standards are in [`docs/documentation-standards.md`](docs/documentation-standards.md).

---

## How to add a new document

1. Decide where it belongs (see [`docs/architecture.md`](docs/architecture.md)). If unsure, check the folder `README.md` files.
2. Copy the closest template from [`templates/`](templates/README.md).
3. Fill it in following the document structure standard.
4. Add a link to it from the relevant folder `README.md` index.
5. Cross-link related documents in both directions.

---

## How to change an existing document

1. Edit in place. Do not duplicate.
2. Update the `Last updated` line.
3. If the change affects other documents, update their cross-links.
4. If you are retiring content, move it to [`archive/`](archive/README.md) rather than deleting it.

---

## Change management

- Small edits (typos, clarifications): edit directly.
- Structural changes (new folders, moving files, renaming): note the reasoning in the commit message and update affected `README.md` indexes and links.
- Process or policy changes: record the decision using the [decision record template](templates/decision-record-template.md) in the relevant area.

---

## Security

- Never commit secrets, credentials, API keys, or personal client data. These are excluded via [`.gitignore`](.gitignore).
- Use `[TODO: store in secrets manager]` placeholders instead of real values.

---

## Quality checklist before saving

- [ ] One topic, correct folder.
- [ ] Title, purpose, owner, last-updated present.
- [ ] Linked from the folder `README.md`.
- [ ] Related docs cross-linked.
- [ ] No duplicated content.
- [ ] `[TODO]` markers added for anything missing.
