---
last_reviewed: 2026-12-10
name: "Tenable IR Device Triage"
author: "TalosTheKing"
github_url: "https://github.com/TalosTheKing/tenable-ir-device-triage"
description: "Triages a device for exposed vulnerabilities, enumerates remediation steps, creates an active tracker, notes available patches, and starts a NIST-aligned IR report draft."
license: "MIT"
tier: "contributed"
tags: ["incident-response", "vulnerability-management", "remediation", "tracker", "tenable-one", "nist"]
domains: ["security-operations", "vulnerability-management"]
integrations: ["Tenable"]
date_added: 2026-12-09
contribution_agreement_date: 2026-12-09T17:59:14Z
compatible_platforms: ["Claude Code"]
invocation: "/tenable-ir-device-triage"
---

Tenable IR Device Triage is a read-only skill that helps incident responders triage a specific device that may be compromised by exposed vulnerabilities.

## What it does

- Pulls open Critical/High findings for a given asset from Tenable One inventory
- Enumerates concrete remediation steps from each finding’s solution
- Creates a snapshot remediation tracker (JSON + Markdown) with status, VPR, CVEs, and available patch references
- Identifies available patches (KB numbers or update guidance)
- Generates a starter NIST SP 800-61r3–aligned incident response report draft

## How it works

The skill calls the Tenable One inventory findings search API (`POST /api/v1/t1/inventory/findings/search`) using keys supplied only via environment variables. It filters for open Critical/High findings on the target asset, extracts solution and patch indicators, writes a local tracker, and produces a structured IR report draft. No data is written back to Tenable.
