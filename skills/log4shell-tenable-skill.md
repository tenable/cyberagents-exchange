---
last_reviewed: 2026-12-08
name: "Log4Shell Tenable Skill"
author: "securibee"
github_url: "https://github.com/securibee/log4shell-tenable-skill"
description: "Ranks Log4Shell (CVE-2021-44228 family) exposure per host from Tenable data via Hexa AI MCP as JSON, HTML, PDF and CSV."
license: "MIT"
tier: "contributed"
tags: ["log4shell", "log4j", "cve-2021-44228", "java", "exposure-plan", "remediation-prioritization"]
domains: ["vulnerability-management"]
integrations: ["Tenable", "Tenable Hexa AI MCP"]
date_added: 2026-12-08
contribution_agreement_date: 2026-12-08T18:14:22Z
works_with_tenable_hexa_mcp: true
cta: "T1"
compatible_platforms: ["Claude Code"]
invocation: "/log4shell-tenable"
---

Builds one ranked exposure plan for the Log4Shell family (CVE-2021-44228, CVE-2021-45046, CVE-2021-45105, CVE-2021-44832, CVE-2021-4104) from your own Tenable data. Every asset, install and finding in the plan comes from a Tenable Hexa AI MCP call made during the run. It says which hosts to fix first, which fix to apply, who owns each host, and which hosts can't be verified yet.

## What it does

- Checks that the Hexa AI MCP tools are loaded, and prints the setup command if they aren't.
- Re-reads the Tenable Research Log4Shell FAQ for the current CVEs, fixed releases (2.17.1, 2.12.4, 2.3.2), mitigations and exploitation status, and asks Tenable's plugin database for every plugin covering those CVEs.
- Reads each Log4j install's version and path from Tenable's detection plugins, plus CVE findings and package findings for container and cloud assets.
- Adds context per asset: credentialed scan status, whether Scan for Unpatched Vulnerabilities was on, AES and ACR, attack path level, operating system and owner (from a CMDB CSV or a confirmed Tenable tag category; it never guesses an owner).
- Gives each install a verdict, from Vulnerable and End of life through Unknown – verify to Patched and Not affected. Patched and Not affected always need positive evidence.
- Buckets hosts into Fix FIRST (internet-facing), Fix NEXT (serving requests), Fix SOON and Verify first, ranked by attack path level, ACR and AES.
- Writes `exposure-plan.json` (schema-validated, for people and agents), a self-contained HTML report, a PDF and a CSV, plus a credential follow-up list for the Auth Failure Analyzer skill.

It only reads data. It never launches scans, creates tags or changes anything in Tenable, and it never connects to a host.

## How it works

The skill collects findings through the Hexa AI MCP with the kit's `collect` commands, pacing calls and backing off on HTTP 429. Authentication plugins are recorded by ID only; their output is never read or printed.

`render.py`, a standard-library Python script, judges every install through `log4shell/rules.py`, ranks the hosts and writes the reports. An unknown input never counts as safe. The PDF comes from a local headless Chrome, and `render.py` makes no network calls. A saved run folder can be re-rendered without calling Tenable again.
