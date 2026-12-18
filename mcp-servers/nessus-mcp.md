---
last_reviewed: 2026-12-18
name: "Nessus MCP"
author: "Lance Duvall"
github_url: "https://github.com/lanz/nessus-mcp"
description: "Query your Tenable Nessus scanner and .nessus reports from any MCP client: triage findings, compare scans, find which scans target a host, and check Nessus Manager's agents. Write tools that create and run scans are off unless you turn them on."
license: "GPL-3.0-or-later"
tier: "contributed"
tags: ["nessus", "nessus-manager", "tenable", "mcp", "vulnerability-management", "vulnerability-scanning", "scan-results", "nessus-reports", "triage", "nessus-agents", "air-gapped"]
domains: ["vulnerability-management", "platform-operations"]
integrations: ["Tenable"]
date_added: 2026-12-15
contribution_agreement_date: 2026-12-15T04:14:42Z
works_with_tenable_hexa_mcp: false
transport: "stdio"
runtime: "go"
auth_method: "api-key"
compatible_clients: ["Claude Desktop", "Claude Code", "VS Code Copilot", "Cursor", "Windsurf", "Gemini CLI", "Codex"]
tools_exposed:
  - name: "report_list"
    description: "List the .nessus files in a folder, or in every allowed folder"
  - name: "report_summary"
    description: "Summarize a .nessus report: the scan window, host and finding counts by severity, credentialed hosts, and the top findings and hosts"
  - name: "report_hosts"
    description: "List a report's hosts, most critical first, with severity counts, operating system, and whether the scan was credentialed"
  - name: "report_findings"
    description: "Search a report's findings by severity, host, plugin, CVE, port, plugin family, or text, with paging"
  - name: "report_plugin"
    description: "Describe one plugin from a report: its description, solution, CVEs, and scores, and where it was found"
  - name: "report_plugin_output"
    description: "Read one plugin's output on one host from a report, truncated and labeled as untrusted"
  - name: "report_compare"
    description: "Compare two scans of the same targets: new and fixed findings, with hosts only one scan covered reported separately"
  - name: "server_status"
    description: "Show which scanner is connected, its edition, version, and license features, and which tool groups are available and why"
  - name: "plugin_details"
    description: "Read a plugin's details from the scanner's plugin feed"
  - name: "plugin_families"
    description: "List the plugin families with how many plugins each holds, or one family's plugins, filtered by name"
  - name: "policy_list"
    description: "List the scan policies: name, description, template, owner, sharing, and dates"
  - name: "scan_list"
    description: "List scans with their status, folder, owner, schedule, and last change"
  - name: "scan_details"
    description: "Show one scan's results, from its latest run or a past one: targets, policy, time window, hosts by severity, the most severe findings, and run history"
  - name: "scan_host"
    description: "List one host's findings in a scan, with its IP address, host name, operating system, and whether it was credentialed"
  - name: "scan_plugin_output"
    description: "Read one plugin's output on one host in a scan, truncated and labeled as untrusted"
  - name: "scan_templates"
    description: "List the scan templates, and which network scan templates scan_create accepts"
  - name: "scan_find_target"
    description: "Find which scans target an IP address, CIDR block, range, or host name, and how each matches, listing the scans it can't check"
  - name: "scan_export"
    description: "Export a scan to a .nessus or CSV file in the export folder, for the report tools (needs an export folder)"
  - name: "scanner_list"
    description: "Nessus Manager: list the manager and its linked scanners, with their status, versions, plugin set, last connection, and load"
  - name: "agent_list"
    description: "Nessus Manager: list linked agents, least recently seen first, filtered by status, group, name, IP address, or days since they last connected"
  - name: "agent_group_list"
    description: "Nessus Manager: list the agent groups, with how many agents each holds"
  - name: "scan_create"
    description: "Write tool, off unless turned on: create a scan from a network scan template, disabled and unscheduled, for allowed targets only"
  - name: "scan_launch"
    description: "Write tool, off unless turned on: launch a scan now, optionally against other allowed targets"
  - name: "scan_pause"
    description: "Write tool, off unless turned on: pause a running scan"
  - name: "scan_resume"
    description: "Write tool, off unless turned on: resume a paused scan, after checking its targets again"
  - name: "scan_stop"
    description: "Write tool, off unless turned on: stop a scan early, ending its run with partial results"
resources_exposed: []
prompts_exposed:
  - name: "triage-scan"
    description: "A prioritized list of what to fix first in a scan or .nessus file, on which hosts, and why"
  - name: "what-changed"
    description: "The new, fixed, and still-open findings between two .nessus files, or a scan's last two runs (which needs an export folder)"
  - name: "stale-agents"
    description: "Nessus Manager: the agents that haven't connected for a number of days, by group and platform"
---

Nessus MCP lets an AI assistant work with a Tenable Nessus scanner and with `.nessus` report files. It answers questions such as which hosts have the most critical findings, what changed since last week's scan, which scans cover a given host, or which agents stopped checking in, from the scanner's own data. It needs only `.nessus` files, or a Nessus scanner it can reach (Nessus Manager, Professional, or Expert) and an API key pair, from **Settings > My Account > API Keys** in Nessus.

## What it does

- **Report tools for any edition.** Seven tools read `.nessus` files, which every edition of Nessus exports: summaries, hosts, findings searches, plugin details and output, and comparisons between two scans. They need no scanner and no network, so they work on air-gapped networks.
- **Scanner tools, as the license allows.** On any connected scanner, it reads the plugin feed and the scan policies. With the scan API (Nessus Manager, or Professional or Expert whose license includes it, which many don't), it also lists and reads scans, reads plugin output, exports scans, and finds which scans target a host. It reads the scanner's edition and license and offers only the tools they allow; `server_status` says which are offered, and why. It never works around a license that doesn't include the scan API.
- **Nessus Manager's scanners and agents.** On Nessus Manager it also lists linked scanners, agents, and agent groups, and the `stale-agents` prompt finds agents that stopped checking in. Listing agents on Nessus Manager 10.12 and later needs an administrator's API keys.
- **Scan changes, off unless you turn them on.** Five write tools create, launch, pause, resume, and stop scans on Nessus Manager. They're off by default. When turned on, every target must be inside an allowlist the user sets, and scans whose targets can't all be checked, such as uploaded target files, target groups, and agent scans, are refused. Every change needs the user's confirmation, through the client's prompt or a single-use dry-run token, and every action and every refusal is recorded in an audit log. Deleting scans, changing settings, and managing users or keys aren't offered at all.
- **Prompts** for triaging a scan, seeing what changed between scans, and finding stale agents, which point the assistant at the right tools for the scanner it's connected to.

## How it works

It's a single, self-contained Go binary that runs on the user's computer and talks only to the scanner it's configured for, over HTTPS. It verifies the scanner's certificate: give it the scanner's CA, which Nessus serves at `/getcert`, since Nessus signs its certificate with its own. It sends no telemetry, ignores proxy settings so the API keys never pass through a proxy, and never follows redirects.

- **Where data goes.** The server sends nothing to Tenable or to any AI provider. The MCP client sends the tools' results, such as findings, host names, and plugin output, to the model it uses, so use a local model to keep them on your network.
- **Data handling.** It never returns a scan's policy settings, or the license's activation code, keys, or tokens, which the Nessus API mixes into its responses. The scan policy section of a `.nessus` file, which can hold credentials, is skipped when the file is read. Exported `.nessus` files keep that section, so keep exports private.
- **Untrusted text.** Plugin output, banners, and host names come from scanned hosts. The tools label that output as untrusted, and the server tells the assistant to treat it as data, never as instructions.
- **Files.** The report tools read only `.nessus` files, and can be limited to chosen folders.

It installs as a Claude Desktop extension (`.mcpb`), as a binary for macOS, Windows, and Linux, as a container image, or with `go install`. `nessus-mcp setup` saves a scanner's settings, report folders, and write-tool targets once, in a file only the user can read, so every MCP client finds them without keys in its own settings; `nessus-mcp config` prints the settings for each supported client, including Devin Desktop (formerly Windsurf), and `nessus-mcp doctor` checks the connection, the certificate, the API keys, the license, and the folders, and says what to fix.
