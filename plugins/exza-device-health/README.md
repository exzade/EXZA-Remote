# EXZA Device Health for Claude

**Purpose:** View the health and connection status of one Mac, Windows, or Linux computer that you own or are authorized to manage, using a **read-only**, EXZA-authenticated MCP service.

This is a distinct, narrowly scoped diagnostic product. **It is not the previously submitted EXZA Remote – Computer Control plugin.** It does not expose a general command runner, click/type automation, browser automation, document reading, or file modification.

## What it can do

| MCP tool | Purpose |
| --- | --- |
| exza_status | Check whether the account's selected paired computer is connected |
| exza_system_health | Read a bounded CPU count, memory, uptime, and load snapshot |
| exza_disk_health | Read disk usage/free space for an authorized location |
| exza_battery_status | Read charging state and capacity when supported by the computer |

All four tools have read-only semantics and run only after the account's OAuth permission and local agent authorization. Some information may be unavailable on an offline device or operating system; report that limitation instead of guessing.

## Set up

1. Visit https://remote.exza.de and create or sign into an EXZA account.
2. Install EXZA Remote Connection on the computer you own or are authorized to access, then pair it with the account.
3. Start the EXZA agent on that computer and physically approve the session using Y (or N to deny).
4. In Claude, add this plugin or add the following **custom remote MCP connector URL**:
   https://remote.exza.de/mcp?profile=device-health
5. Complete OAuth sign-in, choose your paired computer and grant the minimal read permission requested.
6. In Claude, ask for a connection status and then a diagnostic reading.

EXZA Free/Plus/Premium quotas and local device approvals continue to apply. An EXZA account does not include paid third-party Claude subscriptions.

## Three test prompts

- "Is my paired EXZA computer online? Only check its connection status."
- "Check the CPU count, RAM and uptime of my selected computer. Do not execute commands."
- "Show the free and used disk space and, if available, laptop battery charge on my selected computer."

## Privacy, security, and limitations

EXZA processes account identity, device registrations, OAuth access and usage data as explained in the [EXZA Privacy Policy](https://remote.exza.de/legal/datenschutz). Do not share passwords, pairing codes, OAuth tokens or personal file contents in chat. EXZA's user-controlled computer remains the execution target; third-party host and OS permissions also apply. Tools neither access files nor run shell commands. Diagnostic results can contain device-related technical information. The EXZA service may record successful tool-call consumption for the account's quota. Read the [Terms](https://remote.exza.de/legal/nutzungsbedingungen) and [documentation](https://remote.exza.de/device-health/).

**Support:** info@exza.de

## Source and public listing

This companion plugin uses the same EXZA OAuth service but intentionally exposes only four diagnostic tools via a **server-enforced** tool allowlist. It must be reviewed as its own directory entry. Never claim it provides EXZA's full computer control functionality.
