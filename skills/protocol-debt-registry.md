---
last_reviewed: 2026-12-02
name: "Protocol Debt Registry"
author: "Juan Downey (maclockdown)"
github_url: "https://github.com/maclockdown/protocol-debt-registry"
description: "Record trust assumptions between software layers as owned, expiring entries; rank exposure by reach, not CVSS."
license: "MIT"
tier: "contributed"
tags: ["protocol-debt", "trust-assumptions", "threat-modeling", "security-review", "vulnerability-ranking", "registry"]
domains: ["vulnerability-management", "governance-risk-compliance"]
integrations: []
date_added: 2026-11-29
contribution_agreement_date: 2026-11-29T14:45:54Z
compatible_platforms: ["Claude Code"]
invocation: "/protocol-debt-registry"
---

Protocol debt is the gap between the capabilities a component exposes by default and what its consumers believe they enabled. A CVE collects that debt; a patch pays one instance. This skill helps you write the assumptions down as falsifiable, owned, expiring entries and keep the registry from going stale.

**Status:** method and tooling. The skill has not been validated on live services and reports 0 confirmed vulnerabilities. Tested on Claude Code only.

## What it does

- Turns trust assumptions into falsifiable registry entries, each with an owner and a `review_by` date
- Places every claim on a four-rung evidence ladder: present → reachable → attempt observed → demonstrated
- Ranks exposure by what an external input can reach, with CVSS as secondary context only
- Tags each claim A/B/C by evidence quality and records a compensating control while a fix is pending
- Includes a bundled offline validator (`scripts/validate_registry.py`) that reads the registry file and prints a report; treats any entry past its review date as unverified

## How it works

The skill instructs the assistant to read only the files you point to, make no network calls and execute nothing against the target. Output is a YAML registry that the bundled validator checks against `schema/registry-entry.schema.json`, plus a ranked summary table. Two worked examples are included: a Log4Shell retrospective and a documentation-only reading of a kernel runtime's own threat model.
