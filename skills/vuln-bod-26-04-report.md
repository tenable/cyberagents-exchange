---
last_reviewed: 2026-12-14
name: "Vulnerability Exposure and BOD 26-04 Report"
author: "jeremiahbatac"
github_url: "https://github.com/jeremiahbatac/vuln-bod-26-04-report"
description: "Finds assets in Tenable Vulnerability Management exposed to a named CVE or campaign and builds a Word report mapping them to CISA BOD 26-04 deadlines with a remediation runbook."
license: "MIT"
tier: "contributed"
tags: ["bod-26-04", "cisa", "kev", "remediation", "reporting", "php2shell"]
domains: ["vulnerability-management", "governance-risk-compliance"]
integrations: ["Tenable"]
date_added: 2026-12-01
contribution_agreement_date: 2026-12-02T01:19:00Z
works_with_tenable_hexa_mcp: false
compatible_platforms: ["Claude Code", "Claude Desktop", "Claude Cowork"]
invocation: "/vuln-bod-26-04-report"
---

Turns a named vulnerability into a finished remediation document for a federal or federal-aligned team.

## What it does

Confirms which Tenable container your API keys belong to, finds the assets that run an affected version, ranks them by Asset Criticality Rating and Asset Exposure Score, and maps each one to a CISA BOD 26-04 tier and due date. It writes a Word report with a severity-colored summary, per-asset actions, forensic triage targets, and a runbook grouped by Linux, Windows, appliances and public-facing hosts.

## How it works

The assistant reads from your Tenable container with read-only API calls, using keys you provide at run time. When the detection plugin has not run, it infers exposure from installed software and labels the result as inferred. It researches the advisory and the directive, cites each source with a link, and states its limits in the report. It makes no changes in Tenable and sends no container data to any website.
