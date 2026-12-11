---
name: "GORR (Game Over Risk Reduction)"
author: "rafansmpj"
github_url: "https://github.com/rafansmpj/GORR"
description: "30-day phased Quick Wins plan to cut the Tenable One Exposure Score, with a tracker that verifies fixes."
license: "MIT"
tier: "contributed"
tags: ["tenable-one", "exposure-score", "quick-wins", "remediation-roadmap", "remediation-tracking", "executive-dashboard", "mssp"]
domains: ["vulnerability-management"]
integrations: ["Tenable", "Tenable Hexa AI MCP", "Anthropic"]
date_added: 2026-11-23
contribution_agreement_date: 2026-11-23T16:08:38Z
works_with_tenable_hexa_mcp: true
compatible_platforms: ["Claude Code", "Claude Desktop"]
invocation: "/gorr"
---

GORR (Game Over Risk Reduction) is a Claude skill for Claude Desktop and Claude Code that works with the Tenable Hexa AI MCP to build a 30-day plan for cutting the Tenable One Exposure Score in cumulative phases of Quick Wins, plus a ticket tracker that proves what actually closed. Audience: C-Level, Board, CISO, remediation teams and MSSP partners.

## What it does

- Targets the official Exposure Score from the Tenable One Exposure View API (an uploaded file or a fresh pull with the bundled local collector), and models how each module, Identity Exposure included, moves the Global score.
- Splits remediation into 2–6 cumulative phases (default 4: 10% → 20% → 30% → 40%) delivered within 30 days.
- Ranks Quick Wins by projected score drop per unit of effort, with Crown Jewel and attack path chokepoint bonuses, keyed on real Tenable plugin and asset data.
- Assigns owners from each asset's Tenable tag and writes a CSV/JSON tracker (one row per plugin × asset) for ticket number, assignee and status.
- On follow-up runs, re-verifies every tracked item in Tenable and flags carry-over from missed phases with a recovery plan.
- Produces a standalone HTML dashboard (English or Portuguese): score gauge, 30-day timeline, phase cards, per-asset, per-plugin and per-owner views, peer benchmark and board summary.
- Read-only: it never creates tickets or changes anything in Tenable.

## How it works

GORR asks all of its questions up front, then pulls findings, assets, tags, Crown Jewels and attack path data through the Tenable Hexa AI MCP. Deterministic Python helpers (`scripts/gorr_phases.py`, `scripts/tracker.py`) build the phases and merge the tracker. Scale mode plans and tracks 200k+ asset and MSSP tenants through the MCP alone, using exact counts and sampled AES evidence. The optional collector script calls only `cloud.tenable.com` from your own machine, with API keys read from the `TIO_ACCESS_KEY` / `TIO_SECRET_KEY` environment variables or a local `tenable_keys.txt`, never from chat. Without a working MCP connection, GORR shows a watermarked demo dashboard.
