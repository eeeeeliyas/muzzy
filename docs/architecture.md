# Repository Architecture

> How mustafa-os is organised and what belongs in each folder.

**Owner:** Mustafa
**Last updated:** 2026-06-07
**Related:** [navigation-guide.md](navigation-guide.md), [documentation-standards.md](documentation-standards.md)

---

## Design intent

The structure is optimised for three readers at once:

1. **Mustafa** running his life and business.
2. **Team members** learning roles and executing work.
3. **AI agents** loading focused context quickly.

To serve all three, folders are predictable, files are modular and single-topic, and information lives in exactly one authoritative location.

---

## Top-level folders

```text
mustafa-os/
├── README.md            Entry map for humans
├── AGENTS.md            Entry map for AI agents
├── CONTRIBUTING.md      How to add and change content
├── docs/                Meta-documentation about the repo
├── personal-os/         Mustafa as a person: story, values, habits
├── business-os/         The business: offers, revenue, customers
├── goals/               Vision, goals, objectives, roadmap, reviews
├── projects/            Active, future, archived initiatives
├── knowledge/           Reference knowledge bases
├── operations/          SOPs, checklists, workflows, processes
├── team/                Roles, performance, hiring, communication
├── onboarding/          New-hire and role-specific training
├── ai/                  AI agent operating instructions
├── automation/          Tooling, integrations, infrastructure
├── decision-systems/    Frameworks, principles, heuristics
├── templates/           Reusable templates
└── archive/             Retired material
```

---

## What belongs where

| If the content is about... | It belongs in... |
|----------------------------|------------------|
| Who Mustafa is, his values, habits, story | `personal-os/` |
| What the business sells and how it makes money | `business-os/` |
| Where things are headed (targets, timelines) | `goals/` |
| A specific initiative with a start and end | `projects/` |
| Durable reference knowledge (CV, recruiter, devops, content) | `knowledge/` |
| A repeatable procedure or checklist | `operations/` |
| Who does what, performance, hiring | `team/` |
| Teaching a new hire a role | `onboarding/` |
| Instructions aimed at AI agents | `ai/` |
| Tools, integrations, infrastructure | `automation/` |
| How decisions are made | `decision-systems/` |
| A blank reusable structure | `templates/` |
| Something retired but worth keeping | `archive/` |

---

## Boundaries that prevent duplication

These pairs are easy to confuse. Use this to keep single source of truth:

- **knowledge/ vs operations/** - `knowledge/` is *what is true* (principles, references). `operations/` is *what to do* (steps). An SOP links to the knowledge it relies on.
- **team/roles/ vs onboarding/roles/** - `team/roles/` is the concise definition of a role (responsibilities, KPIs at a glance). `onboarding/roles/` is the full training track that teaches someone to do it.
- **business-os/ vs goals/** - `business-os/` describes how the business works *now*. `goals/` describes where it is *going*.
- **ai/brand-voice.md** is the one home for voice. Everything else links to it.

---

## Folder index files

Every folder contains a `README.md` that:

- States the folder's purpose in one line.
- Lists its files with a one-line description each.
- Links to related folders.

This makes the repository self-describing for both humans and AI agents.
