# EXZA Remote — Read-only Claude Directory Edition (v1.9.2)

This repository contains the original **EXZA Remote** Claude plugin package structure, adapted for a narrowly scoped public-directory candidate. The original full EXZA Remote service remains intact for existing ChatGPT and private MCP users.

## What this edition can do

With a computer explicitly paired to your EXZA account and a locally approved session, Claude can use these **four read-only tools**:

| MCP tool | Purpose |
| --- | --- |
| `exza_status` | Read current paired-computer connection status. |
| `exza_system_health` | Report CPU, RAM, load and system uptime. |
| `exza_disk_health` | Check available and used disk space. |
| `exza_battery_status` | Check charging state and capacity where hardware supports it. |

**It cannot** execute terminal/shell commands, run programs, list or modify arbitrary files, operate mouse or keyboard, access browser tabs, send emails, or make purchases. These unsupported tools are excluded **by the MCP server profile**, not just by the manifest or skill descriptions.

## Connection and requirements

- EXZA Remote account: https://remote.exza.de
- Own/authorized macOS, Windows or Linux computer
- EXZA Remote Connection client, paired and running
- Local owner approval: press **Y** (or **N** to deny)
- OAuth scope: `computer:read`
- MCP endpoint: `https://remote.exza.de/mcp?profile=device-health`

The URL contains the existing scoped server profile; it does not expose the original 84-tool MCP endpoint. EXZA's original, full private MCP service stays available separately at `https://remote.exza.de/mcp`.

### Claude Code local setup

Use **only this verified read-only branch**, not the repository's `main` branch. The main branch still contains the original unrestricted plugin.

For a local test, clone or download the branch `exza-remote-claude-readonly-20261210` and start Claude Code with the plugin directory:

```bash
claude --plugin-dir /path/to/EXZA-Remote/plugins/exza-remote
```

For Anthropic's public directory, submit the GitHub folder in this branch and verify the four-tool MCP discovery and full OAuth connection before publication.

### Claude.ai custom connector

Connect the exact restricted MCP URL given above, complete OAuth, select a paired device, and ask Claude for `exza_status`.

## Example prompts

1. Is my paired EXZA computer online?
2. Check the CPU, RAM and uptime of my authorized computer.
3. How much free disk space is available? If my computer has a battery, is it charging?

## Limits and safety

An EXZA account and a connected, approved computer are required. The Free plan is subject to available monthly usage, with optional paid plans. Battery availability varies by hardware and OS. The connector must not be used on someone else's computer without authorization.

The separate read-only profile uses the main EXZA OAuth infrastructure. Before a public resubmission, verify the end-to-end Claude OAuth authorization flow and that only these four tool names are exposed to the authenticated user. Anthropic approval is not guaranteed.

Privacy: https://remote.exza.de/legal/datenschutz.html

Terms: https://remote.exza.de/legal/nutzungsbedingungen.html

Support: info@exza.de

This is a third-party EXZA Remote plugin and not an official Anthropic product.
