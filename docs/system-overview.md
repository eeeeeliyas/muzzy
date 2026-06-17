# System Overview

> A high-level view of what mustafa-os is, what it captures, the assumptions made in this build, and what to fill in next.

**Owner:** Mustafa
**Last updated:** 2026-06-07
**Related:** [architecture.md](architecture.md), [../README.md](../README.md)

---

## What mustafa-os is

mustafa-os is a single repository that acts as the brain and memory of both Mustafa's personal life and his business. It captures goals, workflows, knowledge, projects, decision frameworks, automation, personal and team procedures, sales processes, content systems, fulfilment systems, and team training.

It is designed to be read and maintained by humans and by AI agents.

---

## The business in one picture

```mermaid
flowchart TD
    Brand["Personal brand: Muzzy"] --> Content["Content: LinkedIn + TikTok"]
    Content --> DMs["Inbound DMs"]
    DMs --> Setters["DM Setters qualify + sell"]
    Setters --> CoderCo["CoderCo yearly membership (affiliate split)"]
    Brand --> Services["CV writing, mock interviews, consultations"]
    Brand --> Spot["The Career Spot (community hub, Bristol)"]
    Content --> Editors["Editors produce the content"]
    Editors --> Content
```

- **Audience engine:** content in Mustafa's voice attracts an urban, often ethnic-minority UK audience trying to break into tech.
- **Monetisation:** DM setters qualify inbound interest and sell CoderCo memberships (yearly preferred); Mustafa earns an affiliate split. Additional revenue from CV writing, mock interviews, and consultations.
- **Mission layer:** The Career Spot gives younger people in Bristol role models and a path into good careers.

---

## What each system does

| System | Folder | Outcome it produces |
|--------|--------|--------------------|
| Personal OS | `personal-os/` | Clear identity, values, and personal procedures |
| Business OS | `business-os/` | Defined offers and revenue model |
| Goals | `goals/` | Direction and accountability |
| Knowledge | `knowledge/` | Reusable expertise (CV, recruiter, devops, content) |
| Operations | `operations/` | Repeatable, high-quality execution |
| Team + Onboarding | `team/`, `onboarding/` | People who perform with minimal supervision |
| AI | `ai/` | Agents that act in Mustafa's voice and judgement |
| Decision systems | `decision-systems/` | Consistent, principled decisions |

---

## Assumptions made in this build

These were inferred or set as sensible defaults and should be confirmed by Mustafa:

1. The repository lives at the workspace root and becomes the `mustafa-os` GitHub repo.
2. CoderCo is sold on an affiliate split; the yearly plan is preferred over monthly. Exact commission and pricing are `[TODO]`.
3. The brand name is "Muzzy"; tone rules are codified in [`../ai/brand-voice.md`](../ai/brand-voice.md).
4. DM setters and editors are the priority roles for deep onboarding; other roles have solid but lighter pages.

## Open items / TODO

The following need Mustafa's input and are marked `[TODO]` throughout the repo:

- Exact KPI targets per role (e.g. DMs/day, conversations, sets, close rate, edit turnaround).
- CRM / pipeline tool, editing software, scheduling and comms tools.
- CoderCo pricing, commission split, and current promo.
- Compensation, pay structure, and working hours for each role.
- Real client/case study examples for the editor and CV sections.

---

## Suggested next steps

1. Fill the `[TODO]` markers (search the repo for `[TODO]`).
2. Connect the LinkedIn and TikTok MCP sources noted in [`../automation/integrations.md`](../automation/integrations.md).
3. Add real DM scripts and winning content examples once approved.
4. Set the first quarter's objectives in [`../goals/quarterly-objectives.md`](../goals/quarterly-objectives.md).
