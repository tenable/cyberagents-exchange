---
last_reviewed: 2026-12-18
name: "Identity Exposure Risk Dashboard"
author: "rafansmpj"
github_url: "https://github.com/rafansmpj/Identity_Exposure_Risk_Dashboard"
description: "Ranks Active Directory and Entra ID weaknesses by risk from Tenable One, with drill-down and run-over-run fix tracking."
license: "MIT"
tier: "contributed"
tags: ["identity-exposure", "active-directory", "entra-id", "tier-0", "kerberos", "privileged-access", "tenable-one"]
domains: ["identity-access"]
integrations: ["Tenable", "Tenable Hexa AI MCP", "Anthropic"]
date_added: 2026-12-10
contribution_agreement_date: 2026-12-10T18:17:23Z
works_with_tenable_hexa_mcp: true
cta: "T1"
compatible_platforms: ["Claude Code", "Claude Desktop"]
invocation: "/tenable-identity-exposure-dashboard"
---

A Claude skill that turns Tenable One Identity Exposure findings (Active Directory and Entra ID) into a ranked, clickable dashboard of where identity risk lives and what to fix first. Follow-up runs show which weaknesses were actually fixed. It reads data only through the Tenable Hexa AI MCP and never changes anything in Tenable.

## What it does

- Gives an exact finding count for every identity weakness type, and shows a **Tier 0 / control-plane** panel first (AdminSDHolder, domain root, DC containers, GPO files).
- Groups weaknesses by attack technique (Kerberos & delegation, ACL abuse, credentials & passwords, stale & dormant accounts, privileged access sprawl, Entra ID), with why each one matters and how to fix it.
- Scores each weakness (findings × severity weight) and gives its share of total risk, its rank and an A–D grade.
- Lets you click any weakness to see the affected identities with AES, ACR, status (Active, Resurfaced, Fixed), first and last seen, and the other weaknesses each identity has, with CSV export.
- Ranks quick wins by risk closed per unit of effort, and lists the top risky identities and a new vs. fixed trend.

## How it works

An exclusion chain of Tenable One MCP queries counts each weakness type exactly, using about one call per type. Large tenants run one chain per severity, so a timeout loses only one part. A Python renderer (standard library only, no network calls) builds a standalone dark HTML dashboard with an English/Portuguese toggle. A ledger tracks every sampled finding by ID, and the next run re-checks those IDs to show what was fixed, what resurfaced and what is new.
