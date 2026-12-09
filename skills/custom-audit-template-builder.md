---
last_reviewed: 2026-12-09
name: "CustomAuditTemplateBuilder"
author: "Fuse323"
github_url: "https://github.com/Fuse323/CustomAuditTemplateBuilder"
description: "Build Tenable Linux audit templates with per-check human approval."
license: "MIT"
tier: "contributed"
tags: ["tenable", "linux", "compliance", "audit-files", "human-in-the-loop"]
domains: ["governance-risk-compliance", "platform-operations"]
integrations: ["Tenable"]
date_added: 2026-12-09
contribution_agreement_date: 2026-12-09T18:34:47Z
compatible_platforms: ["Codex"]
invocation: "$custom-audit-template-builder"
---

CustomAuditTemplateBuilder helps security practitioners design Tenable Unix audit files for Linux checks, with a human approval step for each check.

## What it does

The skill starts with a basic Unix audit structure and assists with targeted checks for Linux configuration, command output, or kernel module state. It asks for the command for a command-based check, or can suggest one for review. The user approves each proposed check and its pass/fail logic before a final audit file is generated.

## How it works

The skill considers the target environment, evidence, expected results, errors, and missing data; references Tenable documentation; and presents checks for review. After approval, it produces an audit file and usage notes with a test matrix. It does not automatically run commands on a target or launch a scan. Generated files require testing with the intended Tenable product and Linux environment; the skill does not validate them with a Tenable scanner automatically.
