# Infrastructure

> Where things run and how they're maintained. Lightweight for now; expand as the operation grows.

**Owner:** Operations / Mustafa
**Last updated:** 2026-06-07
**Related:** [tooling.md](tooling.md), [integrations.md](integrations.md)

---

## What "infrastructure" means here

For this business, infrastructure is mostly SaaS tools plus this repository. There's little self-hosted infrastructure today.

## Components

| Component | Where it runs | Notes |
|-----------|--------------|-------|
| mustafa-os repository | GitHub | Source of truth; access controlled |
| SaaS tools | Vendor-hosted | See [tooling.md](tooling.md) |
| Content storage | `[TODO]` | See [file management](../onboarding/roles/editor/file-management.md) |
| AI agents | OpenClaw / vendor | See [ai/](../ai/README.md) |

## Maintenance

- Keep access lists current; remove access when people leave.
- Back up critical data (content assets, CRM exports) `[TODO: define]`.
- Review tools and costs periodically.

## Security baseline

- 2FA on all accounts that support it.
- Secrets in a secrets manager, never in the repo.
- Least-privilege access everywhere.
- No client/personal data committed to the repo.

> As the operation grows, expand this doc (or split it) to cover anything self-hosted.
