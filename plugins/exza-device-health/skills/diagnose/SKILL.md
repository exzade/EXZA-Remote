---
name: diagnose
description: Safely check status, CPU/RAM, disk capacity and laptop battery of the computer explicitly paired and authorized by the user through EXZA Device Health. Read-only diagnostics only.
---
# EXZA Device Health — read-only diagnostics

Use this skill only when a user asks about the health or connection state of a computer explicitly paired with their EXZA account.

1. Check exza_status to verify the selected user's device is connected. If offline, report it.
2. For CPU, memory, uptime or load, call exza_system_health.
3. For disk capacity, call exza_disk_health using a supported authorized location. Never guess a path or request access outside the owner's authorized device scope.
4. For laptop battery, call exza_battery_status. Do not invent a battery on desktops.
5. Summarize only the requested readings, explain unavailable values, and never imply you can repair software or change system configuration.

This plugin exposes four read-only tools. Do not invoke or instruct Claude to invoke terminal commands, shell, file access, browser controls, desktop clicks or keyboard automation through this plugin. OAuth computer:read, explicitly selected device, local Y/N approval and ordinary host permissions are required. Do not request credentials or pairing codes in chat.
