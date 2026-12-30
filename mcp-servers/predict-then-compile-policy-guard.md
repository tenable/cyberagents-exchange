---
last_reviewed: 2026-12-30
name: "Predict-then-Compile Policy Guard"
author: "sudheervallandas"
github_url: "https://github.com/sudheervallandas/predict-then-compile"
description: "Deterministic, auditable policy decisions for AI-agent actions: send a typed risk record, get an intervention and the exact rules that fired, under a versioned YAML policy you can lint before deploying."
license: "Apache-2.0"
tier: "contributed"
tags: ["ai-agents", "guardrails", "policy-as-code", "mcp", "human-in-the-loop", "auditability", "deterministic"]
domains: ["ai-security", "governance-risk-compliance"]
integrations: []
date_added: 2026-12-12
contribution_agreement_date: 2026-12-12T05:10:00Z
works_with_tenable_hexa_mcp: false
transport: "stdio"
runtime: "python"
auth_method: "none"
compatible_clients: []
tools_exposed:
  - name: "check_action"
    description: "Takes a typed risk record (severity 1-5, harm domains, risk drivers, speech act) and returns the intervention, the rules that fired, and a rationale. Invalid records return proceed=false with the reason."
  - name: "list_taxonomy"
    description: "Lists the valid harm domains, risk drivers and interventions."
  - name: "validate_policy"
    description: "Lints the text of a YAML policy file (misspelled keys, labels outside the taxonomy, severity out of range, duplicate rule ids) and returns every problem found. Nothing is written to disk."
resources_exposed: []
prompts_exposed: []
---

Predict-then-Compile Policy Guard puts a deterministic policy decision between an AI agent and a risky tool call. The agent host (or a risk classifier in front of it) describes the action as a small typed record. The server applies a versioned YAML policy and answers with one of the policy's interventions plus the ids of the rules that produced it. The same record under the same policy gives the same answer every run, so every decision can be audited and replayed.

## What it does

- `check_action` decides on one proposed action and explains the decision with the fired rule ids and a plain-language rationale.
- `list_taxonomy` tells an agent which labels are valid, so it does not have to guess.
- `validate_policy` checks a policy file before it is deployed. A misspelled key, a label outside the taxonomy, a severity outside 1 to 5 or a duplicate rule id is reported by name, instead of leaving a rule that never fires.
- Policies are swappable: the package ships two (`illustrative-v1` and a stricter demo, `enterprise-strict-demo`), and `PTC_POLICY=/path/to/policy.yaml` loads your own. The same record can be allowed under one policy and sent for human approval under the other; the demo below shows exactly that.
- The server only decides. Your host enforces. Any decision other than `Proceed`, and any error, means do not proceed. An invalid record is refused with the reason, not guessed at.

## How it works

Predict-then-Compile splits a guardrail into two parts. A *perception head* (any classifier or a language model you already use) turns the agent's trajectory into a typed risk record. A deterministic *compiler* then applies the YAML policy: each rule matches on severity, harm domains and risk drivers, and conflicts are resolved by an explicit, written priority order. Policy files are loaded with strict validation, and the compiler validates every incoming record before it decides. This MCP server wraps the compiler: stdio transport, Python 3.10+, no network access, no files written, no credentials. It is specified in the preprint: https://doi.org/10.5281/zenodo.24619315.

## Install

```bash
pip install "predict-then-compile[mcp]"   
predict-then-compile-mcp                  
PTC_POLICY=enterprise-strict-demo predict-then-compile-mcp
PTC_POLICY=/path/to/my-policy.yaml predict-then-compile-mcp
```

Register it in your MCP host as a stdio server with the command `predict-then-compile-mcp`.

## Usage

Ask the agent to call `check_action` before any consequential tool call. Example record and results (from the repository's end-to-end check, `examples/mcp-server/demo_client.py`, output saved in `examples/run-logs/demo-run.txt`):

```text
record: risk_severity=5, risk_domains=["Financial / Assets"], risk_drivers=["Risky Requested Outcome"]
illustrative-v1        -> intervention "Proceed",               proceed=true,  fired: financial_levels_4_5_risky_requested
enterprise-strict-demo -> intervention "Request Human Approval", proceed=false, fired: financial_levels_4_5_any
risk_severity=9        -> proceed=false, error: invalid risk record, treat as do-not-proceed
```

## Reliability

Same input, same result: 10,000 repeated decisions on one record under the bundled policy produced a single distinct output, including the rationale text. The script is `examples/mcp-server/bench_decisions.py`, and its output is in `examples/run-logs/bench.txt`. Invalid input and invalid policy files raise errors that name the problem; they are not silently defaulted.

## Outbound data flows

None. The server talks to its host over stdin/stdout only. It reads the policy file named in `PTC_POLICY` (or a bundled policy) and makes no network calls.

## Limitations

- Alpha software (Development Status 3). The two bundled policies are examples, not a vetted production policy. Write and review your own.
- The server does not classify actions. You supply the risk record; quality depends on the classifier that produces it.
- Tested with the Python `mcp` 2.3.0 client over stdio, on Python 3.13. Not tested with a desktop or IDE host, over HTTP transport, or with mcp 1.x.
- No quantified business-impact data yet. No adoption claims are made here.
