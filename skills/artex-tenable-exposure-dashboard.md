---
last_reviewed: 2026-12-30
name: "ARTEX x Tenable Offensive Exposure Dashboard"
author: "rafansmpj"
github_url: "https://github.com/rafansmpj/artex-tenable-exposure-dashboard"
description: "Dashboard mapping Tenable One exposure of business-critical assets (ACR ≥ 8, ranked by AES) to the Artex AI pentest framework's attack lanes."
license: "MIT"
tier: "contributed"
tags: ["tenable-one", "exposure-management", "attack-surface", "red-team", "ai-pentest", "offensive-security"]
domains: ["vulnerability-management"]
integrations: ["Tenable", "Tenable Hexa AI MCP", "Anthropic"]
date_added: 2026-12-18
contribution_agreement_date: 2026-12-18T13:33:30Z
works_with_tenable_hexa_mcp: true
compatible_platforms: ["Claude Code", "Claude Desktop"]
invocation: "/artex-tenable-exposure-dashboard"
---

A read-only planning aid for authorized AI-driven penetration testing. Given live Tenable One exposure data, it shows how an autonomous LLM-driven pentest platform such as [Artex](https://github.com/BaaRai/ARTEX) could reach your environment, and which of your most business-critical assets are the most exposed targets. It never runs Artex, exploits or scans, and never changes anything in Tenable.

## What it does

- Ranks Tenable One assets with an Asset Criticality Rating (ACR) of 8 or higher (the high-criticality tier: 8, 9 and 10) by Asset Exposure Score (AES), profiles each one, and assigns it a primary Artex lane.
- Pulls active critical and high findings on the most exposed assets, ranked by VPR.
- Maps every finding to one of six Artex capability lanes: network recon, web/API exploitation, injection, content discovery, binary analysis and post-foothold chaining. Local privilege-escalation CVEs stay in the post-foothold lane.
- Writes a plausible kill chain and a "What Artex can't do here" panel. Every mapping is labelled an informed inference, not a claimed Artex module.

## How it works

The skill reads assets and findings through the Tenable Hexa AI MCP (`tenable_one_search_assets`, `tenable_one_search_findings`) and maps findings using the guide in `references/finding-mapping.md`. A standard-library Python builder then renders a standalone, offline HTML dashboard with four tabs: Attack Surface, Target Assets, Finding → Technique Map and Exploitation Narrative. The skill makes no other network calls and stores no API keys.
