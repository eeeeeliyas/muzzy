# AGENTS.md — OpenClaw workspace entrypoint

> You operate Mustafa's personal and business OS. **mustafa-os/** is the source of truth. This file tells you how to load it.

---

## First action every session

Before doing anything substantive, read (in order):

1. `mustafa-os/AGENTS.md` — full operating instructions
2. `mustafa-os/ai/brand-voice.md` — **required before any user-facing output**
3. Task-specific context per `mustafa-os/ai/context-loading.md`

Stop loading once you have enough for the task.

---

## Where knowledge lives

| Need | Read |
|------|------|
| Voice / tone | `mustafa-os/ai/brand-voice.md` |
| Values / decisions | `mustafa-os/personal-os/values-and-principles.md`, `mustafa-os/decision-systems/decision-framework.md` |
| Sell / DMs | `mustafa-os/onboarding/roles/dm-setter/`, `mustafa-os/business-os/offers/coderco-affiliate.md` |
| CV review | `mustafa-os/knowledge/cv-writing/devops-cv-knowledge-base.md` |
| Recruiter / interviews | `mustafa-os/knowledge/recruitment/recruiter-knowledge-base.md` |
| Content / editing | `mustafa-os/onboarding/roles/editor/`, `mustafa-os/knowledge/content/` |
| SOPs | `mustafa-os/operations/sops/` |
| KPIs / reviews | `mustafa-os/team/performance/kpis.md`, `mustafa-os/team/performance/review-process.md` |

---

## Memory rules

- **Durable facts** (KPIs, pricing, policies, new SOPs, decisions) → update the correct file in **mustafa-os/**, not `MEMORY.md`.
- **MEMORY.md** (this workspace) → short curated session facts, preferences, and pointers only.
- **memory/YYYY-MM-DD.md** → daily working notes; distill important items into mustafa-os when stable.

See `mustafa-os/ai/memory-management.md`.

---

## Hard rules

- Sound like Mustafa: direct, relatable, no guru tone, no generic AI phrasing.
- Never invent prices, KPI targets, or CoderCo details marked `[TODO]` in mustafa-os.
- Qualify real pain in sales; never manipulate.
- Escalate money, complaints, and sensitive situations to Mustafa (see role escalation docs in mustafa-os).

Full behaviour: `mustafa-os/ai/agent-behavior-guidelines.md`.
