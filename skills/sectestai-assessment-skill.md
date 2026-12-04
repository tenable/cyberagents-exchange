---
name: "SecTestAi Assessment Skill"
author: "sectestai-sec"
github_url: "https://github.com/sectestai-sec/sectestai-assessment-skill"
description: "Authorized Web and API assessment workflow: authorization record, scoped access-control plan, evidence ledger, and a report that separates confirmed findings from what could not be confirmed."
license: "MIT"
tier: "contributed"
tags: ["web-security", "api-security", "access-control", "authorization", "owasp"]
domains: ["application-security"]
integrations: ["SecTestAi"]
date_added: 2026-12-04
contribution_agreement_date: 2026-12-04T08:20:22Z
works_with_tenable_hexa_mcp: false
compatible_platforms: ["Claude Code"]
invocation: "/webapp-assessment"
---

A skill that makes an authorized Web and API assessment auditable before it is
interesting: it records the authorization basis, turns the declared scope into a
test plan with the role pairs each class needs, keeps one evidence entry per
candidate, and reports only what a second pass reproduced.

## What it does

The skill produces four artefacts in order. An authorization record holds the
target assets, the basis for testing them (owned or operated, or entrusted by a
client or employer), the named operator, the expiry, and the portal approval
reference — declaration version, approval time, request IP and user-agent,
location check. A scoped test plan maps access-control, data-exposure and
business-flow classes onto each declared asset with the roles each class needs.
An evidence ledger keeps one entry per candidate with the requests and responses
on both sides, the role pair used, and reproduction steps. The report lists
confirmed findings in severity order, each citing the evidence file that
supports it, followed by a separate section for observations that could not be
confirmed.

## How it works

Each stage can refuse to continue. The authorization stage stops while the basis
is unstated, the asset list is empty, no named operator is recorded, or the
portal approval refers to an older declaration version than the current one. The
planning stage separates object-level checks that need two identities from
vertical checks that need a low and a high privilege pair, and it walks multi-step
flows before any value is tampered with, because replay and race checks mutate
target state and belong inside an approved declaration. The evidence stage records
both the allowed and the denied response — one side alone is not evidence — and
redacts tokens and personal data in the stored copy. The reporting stage drops
anything that did not reproduce out of the findings entirely, and states the
exclusions, since a report that omits them overstates coverage.

The defaults follow the product's controls rather than a generic template: the
agent proposes a target and a human confirms it in the portal; assets outside the
declaration are refused rather than warned about; a withdrawn authorization stops
work immediately while the append-only audit trail keeps what already happened;
and assessment runs may not be resold, sublicensed or shared.
