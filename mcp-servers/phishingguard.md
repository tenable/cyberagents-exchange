---
last_reviewed: 2026-12-31
name: "PhishingGuard"
author: "cwort40"
github_url: "https://github.com/cwort40/phishingguard-tenable"
description: "Local phishing classifier and .eml header/link checker as an MCP server: verdict, calibrated probability, false-positive-budget profiles and explainable findings. Offline, and not an LLM, so instructions inside an email aren't followed."
license: "Apache-2.0"
tier: "contributed"
tags: ["phishing", "email-security", "machine-learning", "local-inference", "triage"]
domains: ["email-collaboration-security"]
integrations: []
date_added: 2026-12-27
contribution_agreement_date: 2026-12-28T03:45:00Z
works_with_tenable_hexa_mcp: false
transport: "stdio"
runtime: "python"
auth_method: "none"
compatible_clients: ["Claude Code", "Claude Desktop", "Cursor"]
tools_exposed:
  - name: "analyze_email"
    description: "Score an email's subject and body; returns classification, risk band, probability, text indicators and top contributing terms."
  - name: "analyze_eml_file"
    description: "Score a saved .eml or .txt file inside an allowed folder and add SPF/DKIM/DMARC, sender, link and attachment checks."
  - name: "analyze_raw_email"
    description: "Same as analyze_eml_file for raw message source from a mailbox connector, with no file access."
  - name: "triage_folder"
    description: "Score every saved email in the allowed folder and rank them most urgent first."
resources_exposed: []
prompts_exposed: []
---

PhishingGuard is a fast, local first-pass phishing score that an analyst or an agent can call as one signal during email triage. It is a TF-IDF + logistic regression model rather than an LLM, so it has nothing to obey: instructions hidden in an email are scored as ordinary words.

## What it does

Four read-only tools. `analyze_email` scores a subject and body. `analyze_raw_email` takes a full message as a mailbox connector returns it, so an agent already reading mail through Microsoft 365, Gmail or a SOAR gets a verdict with no files involved; `analyze_eml_file` and `triage_folder` do the same for saved emails, one file or a whole folder ranked most urgent first. Full messages get rule-based checks: SPF/DKIM/DMARC failures, display-name spoofing, Reply-To mismatches, link text that names a different domain than the link, IP and look-alike-domain links, and risky or double-extension attachments. Results give a classification, calibrated probability, risk band, text indicators, the terms behind the score, a separate signal for phishing hidden under benign padding, and the training-data licenses of the model. Three threshold profiles target about 1.5%, 1% and 0.1% false positives.

A companion command, `phishingguard-intake`, reads a reported-phishing mailbox read-only (IMAP or Microsoft Graph) on a schedule. It saves each reported email, unwrapped from the report, so `triage_folder` can rank the queue and return who reported each one. The repository's triage playbook joins that to Tenable One through the Hexa AI MCP server, and a demo runs the whole flow against a mock tenant.

## How it works

Everything runs on the user's machine, and the MCP server makes no network calls; only the one-time data download and the optional mailbox intake go online, to the hosts listed in the README. A word TF-IDF + logistic regression model, calibrated on held-out data, trains in a few minutes on six public corpora (CC BY 4.0), 1,993 matched legitimate/phishing pairs the project generated with an open-weight model and published, and a sample of LLM-written business email (CC BY 4.0). On held-out data it reaches 98.4% accuracy at a 1.3% false-positive rate, and 97% on emails written by a different LLM than the one that made its training pairs. It catches 96% of 4,986 phishing emails written by GPT-4.1, DeepSeek 3.2 and LLaMA 3.3, none of which wrote its training data. Invisible characters and Cyrillic look-alike letters are normalized away, so they don't evade it.

## Security

The file tool is off until the user names one folder, resolves paths before checking them and refuses symlink swaps, FIFOs and oversized files. Results never echo email text back to the agent. Reporter addresses are off by default, and when on they're reduced to bare addresses. The repository includes a threat model mapping each threat to a test, 171 tests including fuzzing and regex-timing tests, and CI running bandit, pip-audit, gitleaks and a CycloneDX SBOM with SHA-pinned actions.

## Limitations

The model reads text, so attachment contents, images and QR codes aren't analyzed. Padding a phish with ordinary business text still lowers its score, and the separate padding signal catches only part of it. The positive class includes spam and fraud as well as phishing, and it is English-only. See the README for measured results and the full list.

## Setup

`uv sync`, `uv run phishingguard-download`, `uv run phishingguard-train`, then add the server to a client, for example `claude mcp add --transport stdio --env PHISHINGGUARD_ALLOWED_DIR=/path/to/emails phishingguard -- uv --directory /path/to/phishingguard-tenable run phishingguard-mcp`. Configuration for Claude Desktop and Cursor is in the README.
