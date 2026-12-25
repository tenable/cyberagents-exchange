---
last_reviewed: 2026-07-30
name: "SentinelOne AI Analyst: Claude Skills"
author: "Sentinel-One"
github_url: "https://github.com/Sentinel-One/ai-siem/tree/main/plugins/s1-secops-skills"
description: "A full-stack AI SOC analyst for SentinelOne: ten skills including the new detection-lab, one MCP server, support for Claude, Microsoft Copilot and AWS Quick, self-hosting on AWS, Azure or Google Cloud, and tamper-evident audit logs."
license: "AGPL-3.0"
tier: "contributed"
partner_contribution: true
tags: ["sentinelone", "soc", "threat-hunting", "powerquery", "singularity-data-lake", "hyperautomation", "claude-skills"]
domains: ["security-operations"]
integrations: ["SentinelOne"]
date_added: 2026-07-09
contribution_agreement_date: 2026-12-25T00:00:00Z
compatible_platforms: ["Claude Code", "Claude Desktop", "Claude Cowork", "GitHub Copilot", "Windsurf"]
invocation: "No slash command. Install the plugin (or point Claude Code/Cowork at the CLAUDE.md persona) and describe what you want in natural language — the matching skill (mgmt-console-api, powerquery, sdl-api, sdl-dashboard, sdl-log-parser, hyperautomation, sdl-solutions, soc-investigator, threat-hunter, or detection-lab) is invoked automatically."
---

This bundle turns Claude into a Principal SOC Analyst for SentinelOne's Singularity Platform. `CLAUDE.md` sets the operating persona and session protocol. Ten skills encode confirmed API behaviour, field schemas and working methods. They reach the tenant through one MCP server, `s1-secops-mcp` (bundled in the same repository, see the separate MCP server listing), which includes Purple AI, VirusTotal and Shodan tools. It is read-only by default.

## Highlights

- **New skill: detection-lab** — designs one detection from the tenant's real fields, proves it fires with a real alert before it goes live, and tunes it on evidence.
- **Multiple clients** — Claude Desktop and Cowork, Claude Code, GitHub Copilot CLI, VS Code with GitHub Copilot, Microsoft Copilot Studio and AWS Quick, plus any client that connects to the remote edition over the network.
- **Self-hosted on three clouds** — deploy kits for AWS, Azure and Google Cloud, or run the remote edition on your own machine or behind your own reverse proxy.
- **Audit logs** — the remote (HTTP) edition records what callers ask it to do as hash-chained, tamper-evident OCSF records, sent to standard output and, by default, to SentinelOne AI SIEM. Names, e-mail addresses and IP addresses are not recorded by default.

## What it does

- **Alert investigation** — works an alert or case to a verdict with threat-intel enrichment, cross-source correlation, MITRE ATT&CK mapping and a report.
- **Threat hunting** — hunts across every connected source, with or without an alert, including the tenant's exploited and KEV-listed CVEs.
- **Detection engineering** — builds a detection, proves it fires, tunes it on evidence and manages rule libraries from Git.
- **Dashboards and parsers** — generates SDL dashboards and OCSF log parsers, and validates them against the tenant.
- **Response automation** — builds Hyperautomation workflows from a sentence, including human approval steps.
- **Anomaly detection** — baselines behaviour per user, host or device and flags spikes, drops, silences and first-seen activity.
- **Packaged solutions** — deploys 16 repeatable SDL solutions, such as data source onboarding, risk-based alerting and alert noise reduction.

## How it works

The persona decides what to do, and each `SKILL.md` carries the procedure and confirmed schemas so Claude doesn't guess field names. The MCP server runs on your machine and reads credentials from environment variables or the OS keychain. Install the plugin, then add the server with the one-line Docker installer described in the repository.

**Note on license:** this listing inherits the ai-siem repository's AGPL-3.0 license. AGPL's network-use clause may be a consideration for a "install and point at a customer console" skill bundle — worth reviewing against your intended distribution model before submission.
