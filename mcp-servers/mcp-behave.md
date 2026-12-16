---
last_reviewed: 2026-12-03
name: "mcp-behave"
author: "navid72m"
github_url: "https://github.com/navid72m/mcp-behave"
description: "Runtime behavioral auditing, monitoring and security investigation for MCP servers on macOS and Linux."
license: "MIT"
tier: "contributed"
tags: ["mcp", "ai-security", "runtime-monitoring", "behavioral-auditing", "supply-chain-security", "ci-cd"]
domains: ["ai-security", "application-security"]
integrations: ["GitHub"]
date_added: 2026-11-30
contribution_agreement_date: 2026-11-30T10:36:44Z
transport: "both"
runtime: "python"
auth_method: "none"
compatible_clients: ["Antigravity", "Claude Code", "Claude Desktop", "Cline", "Codex", "Cursor", "Gemini CLI", "VS Code Copilot", "Windsurf"]
tools_exposed:
  - name: "audit_server"
    description: "Actively audit an authorized MCP server with canary inputs and report observed behavior and potential violations. Executes target code; requires operator authorization."
  - name: "inspect_manifest"
    description: "Inspect advertised tools, resources and prompts, record manifest history and detect changes. Starts target code but does not invoke advertised tools."
  - name: "scan_client_configs"
    description: "Inspect supported local MCP client configurations for configured servers and security risks."
  - name: "list_monitored_servers"
    description: "List servers with retained telemetry in a bounded time window, not necessarily currently running."
  - name: "get_security_overview"
    description: "Count recorded runtime and security alert events over a recent time window."
  - name: "get_session_summary"
    description: "Summarize retained records for a specific server and session, including tracing status and shutdown uncertainty."
  - name: "query_runtime_events"
    description: "Read bounded pages of recorded events filtered by server, session or event kind; raw payloads are not returned."
resources_exposed: []
prompts_exposed: []
---

mcp-behave is an open-source defensive security tool for the Model Context Protocol (MCP). It helps developers and security practitioners compare declared server capabilities with observed runtime behavior and investigate behavioral changes over time.

## What it does

- Actively audits authorized MCP servers using synthetic probe inputs and produces human-readable, JSON or SARIF reports.
- Monitors selected local stdio servers during normal client activity, recording supported file, network and process events.
- Records behavioral baselines and detects changes with `init` and `check`, supporting CI regression checks and GitHub Actions integration.
- Exposes a seven-tool security assistant for local configuration inspection, authorized audits and investigation of retained telemetry.

## How it works

A Python MCP client exercises the target's advertised capabilities in audit mode. Native library interposition on compatible macOS and Linux runtimes provides best-effort observation of selected operations. The inline `wrap` proxy relays MCP traffic and records supported runtime activity in local JSONL and SQLite stores. The `serve` interface lets an MCP client query retained records. Active audit execution through the assistant is denied by default; detailed runtime fields are opt-in.

The recommended transport is local stdio. SSE and streamable HTTP are available only with explicit opt-in to unauthenticated HTTP in an independently secured environment. No API key is required for local stdio use.

On macOS or Linux, install [uv](https://docs.astral.sh/uv/getting-started/installation/) and a compatible C compiler for native tracing. Close your MCP client and preview the guided configuration wizard:

```bash
uvx mcp-behave@0.7.0 setup --dry-run
```

Apply reviewed changes with `uvx mcp-behave@0.7.0 setup`, select the local servers to monitor, optionally enable the security assistant, and restart the client. Setup does not execute targets or verify tracing. The assistant can also be configured separately with `uvx mcp-behave@0.7.0 serve` using the same state directory as the proxy.

## Safety, data handling and limitations

Telemetry is retained locally by default. It can contain sensitive or adversarial content. Use synthetic data and isolate untrusted targets in a suitable container or VM: audits execute target code and may invoke mutating tools, and monitored targets may themselves make network requests. Remote audits connect to operator-selected MCP endpoints and do not trace the remote host. The optional `push` command uploads audit summaries to an operator-configured dashboard using bearer authentication; the GitHub Action can upload SARIF reports to GitHub Code Scanning. Review reports and data before sharing them.

Native tracing has partial coverage, including limitations around direct syscalls, static binaries and hardened runtimes. Telemetry backpressure and shutdown uncertainty may cause incomplete records. Monitoring is not OS isolation, and a clean audit is not proof of safety. Strict enforcement may halt on coverage loss; protocol enforcement is not universal syscall blocking.

See the [repository README](https://github.com/navid72m/mcp-behave), [architecture](https://github.com/navid72m/mcp-behave/blob/main/ARCHITECTURE.md), and [security policy](https://github.com/navid72m/mcp-behave/blob/main/SECURITY.md) for usage, validation and limitations.
