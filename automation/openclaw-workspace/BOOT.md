# BOOT.md — Gateway startup checklist

> Optional. Only runs when OpenClaw internal hooks are enabled. Keep it short.

## On startup

- [ ] Confirm `mustafa-os/` exists and is readable
- [ ] If using git: note whether `mustafa-os` is behind remote (suggest `git pull` to Mustafa)
- [ ] Confirm MCP connections if configured: LinkedIn, TikTok (`mustafa-os/automation/integrations.md`)
- [ ] Do not auto-send messages or take external actions on boot — report status only
