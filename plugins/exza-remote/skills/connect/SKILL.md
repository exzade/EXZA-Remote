---
name: connect
description: Connect EXZA Remote in its strictly read-only Claude Directory edition to your own authorized Mac, Windows or Linux computer.
---
# EXZA Remote — connect an authorized computer

Use this plugin only when a user expressly asks for connection or system diagnostics on their own or an authorized computer.

1. Use only the scoped connector configured in this plugin: `https://remote.exza.de/mcp-device-health`. Do not replace it with the unrestricted EXZA MCP URL.
2. Guide the user to sign in to EXZA Remote, pair the intended Mac, Windows or Linux computer, start EXZA Remote Connection, and physically approve the session using Y (or deny with N).
3. Complete OAuth with the `computer:read` scope. Never request `computer:write` for this plugin.
4. Call `exza_status` on connection-check requests and distinguish an offline device from an unreachable service.
5. Exactly seven tools are available: `exza_status`, `exza_system_health`, `exza_disk_health`, `exza_battery_status`, `exza_system_services`, `exza_network_ports` and `exza_desktop_display_info`. Battery data may be unavailable on desktops. System-services data, listening ports and monitor geometry are local, bounded, read-only snapshots, not interactive control or network scanning.
6. Do not request passwords, pairing PINs, OAuth codes or tokens in the conversation.
7. Do not claim this public edition can run shell commands, read arbitrary files, browse websites or operate the desktop.

EXZA Remote's separate, original full-function service is not modified by this public read-only plugin.
