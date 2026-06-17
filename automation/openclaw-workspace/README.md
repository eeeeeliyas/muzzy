# OpenClaw workspace files

> Copy these into your OpenClaw workspace root (`~/.openclaw/workspace/`). They are thin wrappers; **mustafa-os** remains the source of truth.

## Install

Assuming `mustafa-os` is already cloned at `~/.openclaw/workspace/mustafa-os/`:

```bash
cd ~/.openclaw/workspace

# Copy OpenClaw bootstrap files (skip README.md)
cp mustafa-os/automation/openclaw-workspace/AGENTS.md .
cp mustafa-os/automation/openclaw-workspace/SOUL.md .
cp mustafa-os/automation/openclaw-workspace/IDENTITY.md .
cp mustafa-os/automation/openclaw-workspace/USER.md .
cp mustafa-os/automation/openclaw-workspace/TOOLS.md .
cp mustafa-os/automation/openclaw-workspace/HEARTBEAT.md .
cp mustafa-os/automation/openclaw-workspace/MEMORY.md .

# Optional: startup checklist (only if you use BOOT hooks)
cp mustafa-os/automation/openclaw-workspace/BOOT.md .
```

After first-run setup, **delete `BOOTSTRAP.md`** from the workspace if OpenClaw created one and you have finished the ritual.

## What not to copy

- Do **not** replace `mustafa-os/` — that is the full operating system from GitHub.
- Do **not** duplicate KPIs, offers, or SOPs into `MEMORY.md`. Update files inside `mustafa-os/` instead.

## Update workflow

When you change voice, tools, or heartbeat checks, edit the files in this folder in GitHub, then re-copy to the workspace (or pull `mustafa-os` and copy again).

## Related

- [mustafa-os AGENTS.md](../../AGENTS.md)
- [OpenClaw instructions](../../ai/openclaw-instructions.md)
- [Memory management](../../ai/memory-management.md)
