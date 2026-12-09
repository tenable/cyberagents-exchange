---
name: "PKI Readiness Agent"
author: "Cr0si0n"
github_url: "https://github.com/Cr0si0n/PKI_Automation_and_Quantum_check"
description: "Ranks TLS endpoints from Tenable One scan data for certificate renewal automation and post-quantum readiness."
license: "MIT"
tier: "contributed"
tags: ["pki", "certificate-lifecycle", "post-quantum-cryptography", "tls", "crypto-agility", "tenable-one", "remediation-prioritization"]
domains: ["cryptography-pki"]
integrations: ["Tenable", "Anthropic"]
date_added: 2026-12-09
contribution_agreement_date: 2026-12-09T18:29:03Z
---

A read-only agent for certificate lifecycle management (CLM) owners. It uses the certificate, cipher and OpenSSL findings already in Tenable One to answer two planning questions: where certificate renewal must be automated before public TLS validity drops to 100 days (March 2027) and 47 days (March 2029), and which platforms are ready for post-quantum cryptography before RSA and ECC are deprecated after 2030 (NIST IR 8547).

## What it does

- Pulls certificate details (plugin 10863), post-quantum key-exchange status (277653 / 277650), TLS versions (56984) and OpenSSL detections from the Tenable One Inventory API, and parses each certificate's PEM.
- Scores every TLS endpoint (asset + port) on CA type (public, private, vendor default, self-signed), whether renewal looks automated, platform PQC readiness and certificate problems (expired, RSA < 2048, SHA-1/MD5).
- Assigns a risk level (P1 Critical to P4 Low) and a horizon (quick win, long term, verify first), with a recommended action for each endpoint.
- Exports a prioritized Excel workbook (Summary, Priorities, Quick wins, Long term, Method) and a CSV, or answers plain-English questions through a Claude tool-use loop with five read-only tools.

## How it works

A small Python client calls only the Tenable One Inventory *search* endpoints and refuses any other path, so it cannot change anything in Tenable. Keys are read from environment variables only. The analysis layer joins findings per asset and port and applies transparent, documented rules; the `report` and `export` commands run with no LLM at all. In `ask` and `chat` mode, the agent sends tool results, which include hostnames, IPs and certificate details, to the Anthropic API so Claude can choose tools and write the answer. Every outbound call is listed in the README's Data flows table.

Automation status is inferred from issuer, validity and replacement history rather than read from a CLM, and Tenable's PQC plugins report key exchange only, not whether an application can install a PQC-signed certificate. The README documents these limits.
