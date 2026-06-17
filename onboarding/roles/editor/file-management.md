# Editor: File Management

> How to keep files organised so nothing is lost and anyone can find anything.

**Owner:** Operations / Editor
**Last updated:** 2026-06-07
**Related:** [content-workflows.md](content-workflows.md), [delivery-expectations.md](delivery-expectations.md), [../../../automation/tooling.md](../../../automation/tooling.md)

---

## Storage

Asset storage tool: `[TODO]`. Confirm access during [tool setup](../../../onboarding/tool-setup.md).

## Folder structure (suggested, confirm)

```text
content/
├── raw/            incoming footage
├── projects/       working edit project files
├── exports/        finished, approved exports
└── archive/        older finished content
```

## Naming convention

Use a consistent, predictable pattern, for example:

```text
YYYY-MM-DD_platform_topic_vN
2026-06-07_tiktok_break-into-devops_v2.mp4
```

- ISO date first (sorts chronologically).
- Platform, then short topic.
- Version number (`v1`, `v2`...).

## Rules

- Never work off a single local-only copy; keep files in shared storage.
- Keep raw footage until the piece is published and confirmed.
- Final exports go in `exports/` with the naming convention.
- Don't leave files only on your machine.

## Versioning

- Increment the version on each revision (`v1` -> `v2`).
- Keep the approved final clearly labelled.

## Security

- Don't store credentials or anything sensitive in shared folders.
- Follow [CONTRIBUTING security rules](../../../CONTRIBUTING.md).
