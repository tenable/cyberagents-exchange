---
name: "IdentityTrace | Microsoft 365 Compromise Investigator"
author: "tnucoder"
github_url: "https://github.com/tnucoder/identitytrace-M365-investigator"
description: "Investigate suspected Microsoft 365 account compromise from supplied evidence and produce a cited timeline, scoped findings, and read-only follow-up queries."
license: "MIT"
tier: "contributed"
tags: ["incident-response", "microsoft-365", "entra-id", "account-compromise", "email-security", "oauth"]
domains: ["security-operations", "identity-access"]
integrations: ["Microsoft Sentinel"]
date_added: 2026-12-09
contribution_agreement_date: "2026-12-09T18:12:062"
works_with_tenable_hexa_mcp: false
compatible_platforms: ["Claude Code", "Codex"]
invocation: "/identitytrace-m365-investigator"
---

## What it does

IdentityTrace helps an incident responder answer whether a Microsoft 365 account was used without authorization, what activity the evidence supports, and which data would change the assessment. Its six workflows cover device-code phishing, suspected session theft, help-desk resets, MFA and passkey enrollment, OAuth consent, and business email compromise.

## How it works

Point the skill at a scoped set of log exports or excerpts. It correlates evidence from Microsoft Entra, Microsoft 365, and analyst-supplied sources, produces a UTC timeline, and attaches source references and confidence to each finding. The report separates initial access, persistence, data exposure, and containment effectiveness. It also identifies incomplete coverage and suggests focused collection steps.

Microsoft Sentinel is supported through analyst-run KQL examples. The project also documents Microsoft Defender XDR, Purview, Exchange Online, and Graph collection options. The skill itself processes supplied evidence and needs no MCP server, tenant credentials, or live connection. The source repository includes installation instructions for Claude Code and Codex and eight synthetic cases.
