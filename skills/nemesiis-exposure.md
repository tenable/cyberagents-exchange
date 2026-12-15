---
last_reviewed: 2026-12-10
name: "NemesIIS Exposure"
author: "rafansmpj"
github_url: "https://github.com/rafansmpj/NemesIIS_Exposure"
description: "Tracks NemesIIS (CVE-2026-142748) exposure, risk and remediation per asset from Tenable data, run over run."
license: "MIT"
tier: "contributed"
tags: ["nemesiis", "cve-2026-142748", "iis", "dotnet-framework", "remediation-tracking", "exposure-management", "tenable-one"]
domains: ["vulnerability-management"]
integrations: ["Tenable", "Tenable Hexa AI MCP", "Anthropic"]
date_added: 2026-12-10
contribution_agreement_date: 2026-12-10T10:59:23Z
works_with_tenable_hexa_mcp: true
compatible_platforms: ["Claude Code", "Claude Desktop"]
invocation: "/nemesiis-tenable-tracker"
---

A Claude skill that answers one question for a security team: are we vulnerable to NemesIIS (CVE-2026-142748), how much risk is it, and how do we fix it? It then tracks the answer run after run until the exposure is gone. It reads data only through the Tenable Hexa AI MCP and never changes anything in Tenable.

## What it does

- Classifies each asset as **Confirmed** (an open finding from any CVE plugin: 396343, 396258, 395725, 115901) or **Likely vulnerable** (the .NET Framework build from plugin 51351 is below the fixed build for its branch), and splits likely assets by whether IIS is present (plugin 139615).
- Marks IIS hosts last scanned before the 2026-12-08 patch as *Likely — IIS (pre-patch scan)*, and flags assets not assessed since the patch so that a missing finding isn't read as "safe".
- Ranks the work by status, ACR, AES, IIS presence and SLA, and shows an overall posture (CRITICAL / HIGH / GUARDED / CONTROLLED).
- Shows the fix: target build for each .NET branch, KBs, restart, the interim `UseLegacyPathHandling=false` mitigation, and how to confirm the fix with a re-scan.
- Compares each run with the previous one: new exposure, resolved, regressed, still exposed, no longer reported.

## How it works

The skill finds the CVE's plugins with a CVE search on every run, so plugins Tenable adds later are picked up automatically. It collects findings, assets and plugin outputs through the Tenable MCP, and Python scripts (standard library only) build a standalone dark HTML dashboard with an English/Portuguese toggle. Each run also writes CSV exports and a history file, and the next run uses that history to show what changed.
