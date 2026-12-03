# Remote PC Diagnostics plugin for Claude Code

Connects Claude Code to your shop's Remote PC Diagnostics (RPCD) server and adds the `pc-repair` skill, a playbook for
diagnosing and repairing Windows PCs with the rpcd tools.

## What's inside

| Path | What it is |
| --- | --- |
| `.mcp.json` | The rpcd MCP server at https://mcp.peakswc.com/mcp |
| `skills/pc-repair/SKILL.md` | Which checks answer which complaint, and how to fix safely (one fix at a time, ask first, undo) |
| `assets/icon.svg`, `assets/icon-512.png` | The RPCD icon, for directory listings |

## Install

The marketplace file is at the root of this repository (`.claude-plugin/marketplace.json`).

```
/plugin marketplace add budcribar/rpcd-plugins
/plugin install rpcd@peakswc
```

Then run `/mcp`, pick **rpcd** and sign in
with your shop account email ("Sign in with email"). Approve the access you want to give: read, change settings, or fix.

## Keeping it current

The tool names in the skill must match the server's tools. The server's own test suite reads this skill from the `main` branch
here and fails when it names a tool that doesn't exist. When a tool is renamed, update the skill and bump `version` in
`.claude-plugin/plugin.json`.

## Privacy and support

- Privacy policy: https://mcp.peakswc.com/privacy
- Terms of service: https://mcp.peakswc.com/terms
- Support: https://mcp.peakswc.com/support or support@peakswc.com
