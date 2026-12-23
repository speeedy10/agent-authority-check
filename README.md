# Agent Authority Check

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-speeedy10-agent-authority-check-4bdf6874/badge.svg)](https://www.tensorblock.co/mcp/servers/github-speeedy10-agent-authority-check-4bdf6874)

Open-source deterministic authority preflight for MCP servers and tool-using AI agents, maintained by **FOXIFY** — the operating layer between intent and consequence.

FOXIFY helps humans and agents read the current situation, bind the right authority, preflight a consequential action, and verify what actually happened. Models may assist with reasoning; evidence, state, authority, and receipts own the result.

It answers one narrow question before a deeper review:

> **Where does this code appear to carry meaningful authority?**

## What it maps

The scanner groups source-level observations around:

- tool registration and exposed actions
- secrets and ambient credentials
- network egress
- filesystem access and mutation
- shell and process execution
- database access and mutation
- browser automation
- payment and transaction surfaces

## Evidence boundary

A match is an observation, not a vulnerability verdict. It does not prove exploitability, reachability, or consequence.

For a meaningful finding, close the chain:

```text
SOURCE -> TRANSFORM -> SINK -> PRIVILEGE -> CONSEQUENCE
```

Promote only when **primitive + reachability + consequence** are established.

## Run the open-source scanner

```bash
python3 scan.py /path/to/repository > authority-scan.json
```

No packages are required. The scanner makes no network requests and does not execute target code.

## GitHub Action

Add FOXIFY to CI without installing a package:

```yaml
name: Agent Authority Check

on:
  pull_request:
  push:
    branches: [main]

jobs:
  authority-preflight:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Download pinned FOXIFY scanner
        run: |
          curl -fsS https://foxify.pro/downloads/agent-authority-check-v1.py -o /tmp/foxify-authority.py
          echo "122c6606b35b3c99436a702beca5efa6efa235550e486722ded1e8d64d03009e  /tmp/foxify-authority.py" | sha256sum -c -
      - name: Run authority preflight
        run: python3 /tmp/foxify-authority.py . > foxify-authority.json
      - uses: actions/upload-artifact@v4
        with:
          name: foxify-authority-evidence
          path: foxify-authority.json
```

The Action writes evidence JSON and a concise job summary. It is intentionally observation-only: a scanner hit is not promoted to a vulnerability without primitive + reachability + consequence.

## Review workflow

1. Start with classes that combine untrusted input and privileged authority.
2. Trace the exact source-to-sink path manually.
3. Verify authorization at the final action, not only at connection time.
4. Use a bounded local or owned test when static evidence is insufficient.
5. Record exact evidence and discard weak leads quickly.

See [`AUTHORITY-CHECKLIST.md`](./AUTHORITY-CHECKLIST.md) for the manual review checklist and [`EVIDENCE-SCHEMA.md`](./EVIDENCE-SCHEMA.md) for a compact evidence record.

## FOXIFY Agent Commerce — live machine preflights

FOXIFY also exposes remote machine-to-machine x402 preflights for autonomous agents.

- FOXIFY service name: `pro.foxify/agent-commerce`
- Official MCP Registry listing: **pro.foxify/agent-commerce v0.2.1** (registry version is distribution metadata; read live capability from the endpoint)
- Remote MCP transport: `https://foxify.pro/mcp`
- x402 payment-intent endpoint: `https://x402.foxify.pro/preflight`
- Exact action-authority endpoint: `https://foxify.pro/action-preflight`
- Live FOXIFY front door: `https://foxify.pro/`
- Machine quickstart: `https://foxify.pro/machine-start`
- Read-only public runtime status: `https://foxify.pro/api/public/runtime-status`
- Machine-readable FOXIFY overview: `https://foxify.pro/llms.txt`
- free metadata tool: `foxify_preflight_info`
- payment tool: `verify_agent_payment_intent` — **$0.05 USDC on Base**
- action-authority tool: `verify_agent_action_intent` — **$0.25 USDC on Base**
- decision output: `ALLOW / REVIEW / DENY` with evidence

The payment preflight checks mandate, amount, destination, merchant, expiry, and replay risk.

The action-authority preflight binds the exact subject, tool, operation, target, canonical parameters, authority lifetime, retry state, prior outcome, and postcondition contract before a consequential action executes.

Registry presence and valid x402 challenges prove availability/distribution only; they do not imply customer demand or external revenue. Bazaar cataloging is treated separately and is not claimed until a supporting facilitator actually catalogs the resource after external settlement.

**Try the machine surface in ~30 seconds:** [MACHINE-QUICKSTART.md](./MACHINE-QUICKSTART.md)  
**Guarded real x402 payment buyer example:** [examples/foxify-paid-call](./examples/foxify-paid-call)

## FOXIFY public-source review

Want a bounded result without running the scanner yourself?

See a synthetic delivery example first: **[SAMPLE-REPORT.md](./SAMPLE-REPORT.md)**

The canonical FOXIFY web surface owns current offers, pricing, and intake. This repository does not require a Telegram account, payment credential, or private-repository access.

- Free public-repository Authority Preview: https://foxify.pro/free-agent-authority-preview/
- Current security lanes and commercial boundaries: https://foxify.pro/security-practice/
- Current public pricing and machine surfaces: https://foxify.pro/pricing/
- Business, support, and security contact: **contact@foxify.pro**

Compatibility checkout or messaging transport is an adapter, not FOXIFY identity or authority. Use foxify.pro as the stable public entry point.

## FOXIFY

FOXIFY is the operating layer between intent and consequence for humans and agents. It maps what an agent can reach, change, execute, send, remove, pay, or authorize; binds the visible authority around that action; and verifies the outcome before success is promoted.

- Website and live topology: **https://foxify.pro**
- Machine quickstart: **https://foxify.pro/machine-start**
- Security practice: **https://foxify.pro/security-practice/**
- Contact: **contact@foxify.pro**

## Safety

Use this project only for source you are allowed to inspect. The open-source scanner is static-only: it does not exploit, authenticate to, or interact with target services.

## License

MIT
