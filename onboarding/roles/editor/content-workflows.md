# Editor: Content Workflows

> How work flows to you and back out, and where you fit in the content pipeline.

**Owner:** Mustafa
**Last updated:** 2026-06-07
**Related:** [../../../operations/sops/content-production-sop.md](../../../operations/sops/content-production-sop.md), [../../../operations/workflows/content-pipeline-workflow.md](../../../operations/workflows/content-pipeline-workflow.md), [delivery-expectations.md](delivery-expectations.md)

---

## Where you fit

```mermaid
flowchart LR
    Brief["Brief + footage"] --> You["You edit"]
    You --> QC["Self QC"]
    QC --> Submit["Submit for approval"]
    Submit --> Approve["Mustafa approves"]
    Approve --> Publish["Publish"]
    Submit -->|changes| Rev["Revision"]
    Rev --> Submit
```

## Your workflow

1. **Receive the brief and footage.** Confirm you have everything (raw files, any script, the intended platform/format). If not, ask before starting.
2. **Understand the goal.** What's this piece meant to do? What's the hook?
3. **Edit** to [editing standards](editing-standards.md) and [brand guidelines](brand-guidelines.md).
4. **Self-QC** with [quality control](quality-control.md).
5. **File correctly** ([file management](file-management.md)).
6. **Submit for approval** via the agreed channel.
7. **Handle revisions** per [revision process](revision-process.md).
8. **Mark delivered** and update status.

## Inputs you need

- Raw footage / assets.
- Brief or script (or the idea).
- Target platform and format.
- Deadline.

If any are missing, that's an escalation, ask, don't guess.

## Communication

Follow [communication standards](../../../team/communication-standards.md). Flag blockers (missing footage, unclear brief) immediately.
