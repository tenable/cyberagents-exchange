---
last_reviewed: 2026-12-09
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
- Exports a prioritized Excel workbook and a CSV, or answers plain-English questions through a Claude tool-use loop with five read-only tools. The workbook has a Summary, every endpoint by priority, Quick wins and Long term lists, the scoring rules, and a Quick-win plan: each type of fix (replace weak or expired certs, move self-signed and vendor-default certs to the enterprise CA, automate renewal, retire TLS 1.0/1.1, turn on TLS 1.3 and hybrid PQC key exchange) with live endpoint counts, step-by-step instructions and how to verify the fix.
- Scans infrastructure code (Terraform for AWS, Azure and GCP; Kubernetes and cert-manager; nginx and Apache; Dockerfiles; Ansible; Go, Java and .NET projects) to show where certificate renewal is already automated, where a cloud-managed or ACME/cert-manager/CLM option can automate it, and where the infrastructure must change first, such as self-hosted TLS that cloud certificate services cannot reach or certs baked into images. It also rates each application's quantum-safe TLS support from its load balancer policy, configured key-exchange groups and crypto library or runtime version.

## How it works

A small Python client calls only the Tenable One Inventory *search* endpoints and refuses any other path, so it cannot change anything in Tenable. Keys are read from environment variables only. The analysis layer joins findings per asset and port and applies transparent, documented rules; the `report` and `export` commands run with no LLM at all. In `ask` and `chat` mode, the agent sends tool results, which include hostnames, IPs and certificate details, to the Anthropic API so Claude can choose tools and write the answer. The infra-code scan only reads files and needs no Tenable keys; findings can be linked to Tenable endpoints by hostname. Every outbound call is listed in the README's Data flows table.

Automation status is inferred from issuer, validity and replacement history rather than read from a CLM, and Tenable's PQC plugins report key exchange only, not whether an application can install a PQC-signed certificate. The README documents these limits.
