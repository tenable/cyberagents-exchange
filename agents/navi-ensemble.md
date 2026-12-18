---
name: "navi Ensemble"
author: "packetchaos"
github_url: "https://github.com/packetchaos/ensemble"
description: "46 exposure-management specialists over Tenable navi in one local console: find, score, tag, with gated writes."
license: "MIT"
tier: "contributed"
tags: [tenable, exposure-management, navi, vulnerability-prioritization, asset-tagging, compliance, cisa-kev]
domains: ["vulnerability-management"]
integrations: [Tenable, Anthropic]
date_added: 2026-12-18
contribution_agreement_date: 2026-12-18T07:16:43Z
works_with_tenable_hexa_mcp: false
---

navi Ensemble is a team of 46 specialist agents that run over [Tenable navi](https://github.com/packetchaos/navi)
(`navi.db` and the Tenable API) and bring their results together in a local web console. It is the
successor to The Hounds: the same specialists, rebuilt with server-side caching and an architecture for
very large estates.

## What it does

Each specialist looks for one kind of exposure and shows the evidence behind every number:

- **Prioritize:** an Exposure Score that fuses 16 signals per asset, CISA KEV due dates, attack-path
  choke points to crown jewels, SLA tracking and Asset Criticality Rating calibration.
- **Find the gaps:** scan health and credential blind spots, ownership, asset classification, IoT / OT
  discovery, end-of-life software, certificates, post-quantum crypto, AI inventory and identity inventory.
- **Compliance:** compliance overview and drill-down, framework dashboards, and a Configuration Priority
  Rating that scores each failed audit check 0–10, the way VPR does for vulnerabilities.
- **Act safely:** tags and ACR changes go back to Tenable only after a preview and an explicit
  confirmation. Writes are off by default. Automation Station keeps everything current on a schedule
  once you arm it, and Run the Ensemble runs every specialist in the background (read-only) so each page
  is ready when you open it.

## How it works

Specialists detect exposure with deterministic SQL and rules over the local `navi.db`. The same database
gives the same answer, and every count opens the assets behind it. Heavy results are built once in the
background and cached on the server, keyed to the exact `navi.db` they came from. It is designed for about
150,000 assets and a 600 GB `navi.db`.

It runs on Python 3.10+ with a zero-dependency built-in server (`python3 run.py`) and builds a sample
database on first run for evaluation. A model (Anthropic, any OpenAI-compatible endpoint, Bedrock or a
fully local Ollama) is optional: it turns plain-English requests into a query, rule or plan you review, and
never produces the findings or scores. Every outbound data flow is listed in the repository README.
