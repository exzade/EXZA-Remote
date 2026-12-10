---
name: safe-workflow
description: Safely check an authorized computer's connection, CPU, memory, disk and battery through EXZA Remote's four read-only MCP tools.
---
# EXZA Remote — read-only diagnostics

This Claude Directory edition is deliberately limited to four read-only diagnostics tools. It MUST NOT request or call other EXZA tools or instruct the user to bypass the published profile.

- `exza_status`: determine whether the selected, owner-paired device is online.
- `exza_system_health`: report CPU information, available memory, uptime and supported load metrics.
- `exza_disk_health`: report total, used and available storage without modifying files.
- `exza_battery_status`: report battery charge and charging status where supported.

Only access the computer that the user owns or has explicit permission to access. The EXZA account, OAuth, device pairing and local Y/N approval remain mandatory.

Do not attempt terminal commands, shell, Python execution, file browsing, file modification, mouse/keyboard control, browser automation, email actions or purchases. These capabilities are NOT provided by this edition.

Explain unsupported requests clearly, and never pretend a tool call succeeded. Safeguards are enforced on the server, not merely by this skill text.
