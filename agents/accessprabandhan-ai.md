---
last_reviewed: 2026-12-02
name: "AccessPrabandhan AI"
author: "bhardwaj-anurag"
github_url: "https://github.com/bhardwaj-anurag/accessprabandhan-ai"
description: "Evidence-grounded identity security investigation using graph analysis, bounded local AI tool selection and verifiable findings."
license: "Apache-2.0"
tier: "contributed"
tags:
  - "agentic-ai"
  - "identity-security"
  - "identity-governance"
  - "access-governance"
  - "graph-analysis"
domains:
  - "identity-access"
  - "governance-risk-compliance"
integrations: []
date_added: 2026-11-30
contribution_agreement_date: 2026-11-30T23:00:00Z
works_with_tenable_hexa_mcp: false
---

Submitted 2026-11-30. `contribution_agreement_date` is the owner's acceptance time, 2026-11-30 15:00 PT.

## What it does

AccessPrabandhan AI reviews an exported identity snapshot for ownership gaps, inactive membership, nested and circular entitlements, sensitive exposure, overdue recertification, mover risk, and data-quality defects. It writes an opportunity ledger. It does not change the directory that produced the export.

Identity reviews often depend on a narrative that nobody can tie back to a record. This agent keeps each finding attached to evidence identifiers in the supplied snapshot and rejects a proposal that the stored records do not support.

## How it works

The snapshot becomes an identity graph. Deterministic counts open a fixed set of tools: orphaned groups, single active owners, invalid or inactive owners, inactive members, transitive entitlements, membership cycles, sensitive exposure, overdue recertification, mover risk, and data quality. Closed gates are skipped.

In the default mode every open tool runs locally and no model is called. In the optional local mode a model may choose one open tool at a time, up to six steps. The tool's rules create the finding. A model proposal is kept only when the cited records satisfy that category's predicate. Its explanation and remediation are then replaced with fixed text. Model prose is stored separately and is not authoritative.

## Use

The package installs with `python -m pip install .` on Python 3.11 and has no third-party dependencies. The deterministic demonstration is:

```bash
accessprabandhan evaluate examples/synthetic_defects.json --out out/demo
```

`--out` is required. The command writes a ledger, a Markdown report, and an evaluation file. The included snapshot is synthetic. A local Phi-4 Mini demonstration exists and is not required to run the deterministic path. Remote model calls are experimental, off unless a separate flag is set, and are not a validated release path.

## Limits

On the labeled development snapshot the graph path recalled 16 of 16 planted pairs and direct checks recalled 11 of 16. A 30-pair holdout matched labels written from the same rules. Those figures are not a production accuracy claim, and the model did not discover findings beyond the rules. The first live prompt abstained and missed findings. That result is kept. There is no Active Directory, Okta, SailPoint, or Tenable Hexa MCP integration. Structural identifiers can remain sensitive, so the supported demonstration uses synthetic data.
