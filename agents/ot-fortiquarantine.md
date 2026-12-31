---
last_reviewed: 2026-12-31
name: "OT FortiQuarantine"
author: "kuek7"
github_url: "https://github.com/kuek7/ot-fortiquarantine"
description: "Quarantine OT assets from Tenable OT Security policy violations on every FortiGate managed by FortiManager, with approval or automatic mode."
license: "MIT"
tier: "contributed"
tags: ["tenable-ot", "ot-security", "quarantine", "fortimanager", "fortigate", "incident-response", "syslog", "cli-tool", "docker"]
domains: ["ot-iot-security", "network-security"]
integrations: ["Tenable", "Fortinet"]
date_added: 2026-12-20
contribution_agreement_date: 2026-12-20T17:36:03Z
works_with_tenable_hexa_mcp: false
---

OT FortiQuarantine closes the gap between detection in Tenable OT Security and enforcement on
Fortinet firewalls: a policy violation becomes a firewall quarantine of the affected asset —
on demand, after an operator's approval, or automatically — without manual FortiManager steps.

## What it does

- Turns a Tenable OT Security policy violation into a quarantine: the recommended asset of the
  finding is put into a FortiManager address
  group that is blocked by deny rules, and the change is installed to the firewalls.
- Protects every FortiGate that carries the quarantine rules. The rules are defined once as a
  FortiManager policy block; the tool finds every FortiGate / VDOM whose policy package contains
  them, checks and installs each one, and reports a quarantine as active only when all have it.
- Lets the Tenable OT administrator decide per policy what is automated: adding the tool's
  "approval" syslog server to a policy queues its violations for an operator
  (`--pending`, `--approve`, `--reject`); the "auto-quarantine" server quarantines them directly.
- Releases quarantined hosts again and cleans up the objects it created.
- Never touches management addresses or the IPs in `PROTECTED_IPS`, never quarantines assets of
  high criticality automatically (configurable), and limits automatic quarantines per hour.

## How it works

The tool is a Python standard-library CLI that runs as a Docker container on a Linux server or
on the Tenable OT Security appliance. An interactive installer configures it and creates
least-privilege API users on FortiManager / FortiGate.

Tenable OT Security sends policy events as CEF over syslog, encrypted with TLS by default; Tenable
OT verifies the tool's certificate. Every event is only a trigger: the tool looks the event up
through the Tenable OT Security GraphQL API (forged messages are ignored), reads its policy
violation, and decides once per activation of that violation — many raw events lead to one
decision, and a violation that resurfaces after being resolved is decided again. A polling mode is
available as an alternative.

Changes are made through the FortiManager JSON-RPC API (ADOM objects, device database, workspace
locking) and installed per target. Before an install the tool holds the push if FortiManager has
other uninstalled changes for that FortiGate, and refuses it if the policy package is empty — an
install would then wipe the FortiGate's rules. A FortiGate-direct mode serves sites without
FortiManager.

Outbound connections go only to the configured Tenable OT Security, FortiManager / FortiGate and
optional notification targets (webhook, SMTP, syslog); they are listed in the README.
