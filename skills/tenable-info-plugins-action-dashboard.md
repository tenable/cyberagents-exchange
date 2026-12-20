---
name: "Tenable Info Plugins Action Dashboard"
author: "rafansmpj"
github_url: "https://github.com/rafansmpj/info_plugin_dash"
description: "Turns Tenable Info plugin output into per-asset verdicts and next steps for 8 teams, scoped to assets with ACR ≥ N."
license: "MIT"
tier: "contributed"
tags: ["tenable-one", "tenable-vm", "informational-plugins", "plugin-output", "scan-health", "hardening", "csv-export"]
domains: ["vulnerability-management", "security-operations"]
integrations: ["Tenable", "Tenable Hexa AI MCP", "Anthropic"]
date_added: 2026-12-20
contribution_agreement_date: 2026-12-20T04:33:45Z
works_with_tenable_hexa_mcp: true
compatible_platforms: ["Claude Code", "Claude Desktop"]
invocation: "/tenable-info-plugins-dashboard"
---

A read-only Claude skill that turns Tenable Informational plugin output into actions. Info findings have no severity and arrive by the thousand, so they are usually ignored, yet their output shows which services still answer SSLv2, which hosts the scanner could not log into, and who is in the local Administrators group. This skill reads that output for your most critical assets and tells each team what it means and what to do next.

## What it does

- Scopes every run to the assets whose Asset Criticality Rating (ACR) is at or above a value you choose.
- Maps 200 Info plugins to 10 use cases (asset discovery, network exposure, crypto/TLS/SSH, scan health, software and patch, identity and privilege, Windows/Linux hardening, threat hunting, web server surface, OT/ICS) and to the 8 teams that own them.
- Parses each in-scope asset's plugin output into a verdict (Action needed, Review, OK, Context), the key facts and the next step, with the raw output one click away.
- Exports per plugin or use case to CSV, as a findings list or a per-asset action list ready for tickets.
- Keeps a run history with per-run logs, and refreshes live when the dashboard is served locally.

## How it works

Claude pulls the exact ACR scope, tenant-wide Info counts and output samples through the Tenable Hexa AI MCP (`tenable_one_search_assets`, `vm_explorer_list_vulnerabilities`, `vm_explorer_get_vulnerability_outputs`). For full coverage, the user runs a standard-library Python collector on their own machine. It calls only the Tenable VM export endpoints at `cloud.tenable.com`, with the user's own API keys kept in a local file or environment variables, and exports just the 200 dashboard plugins. A local Python builder merges both sources into a standalone, offline HTML dashboard in English or Portuguese. Nothing in the tenant is created, changed or deleted.
