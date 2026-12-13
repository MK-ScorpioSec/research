# research

<p align="center">
<img src="assets/banner.png" alt="MK ScorpioSec Security Research — IaC and AI agent security analysis. Case studies from real infrastructure and agentic deployments." width="100%" />
<br><sub>Banner generated with AI assistance · MK ScorpioSec</sub>
</p>

> Applied security research — IaC and AI agent analysis. Findings from real infrastructure and agentic system deployments.

[![License](https://img.shields.io/badge/License-Apache_2.0-D62828?style=flat-square)](LICENSE)
[![Security](https://img.shields.io/badge/Security-Policy-blue?style=flat-square)](SECURITY.md)

---

## Studies

| Study | Description | Status |
|-------|-------------|--------|
| [TerraGoat gap analysis](terragoat-2026-04/) | 187 undocumented findings across Checkov, Trivy, and pq-audit. Running only the official scanner shows 23% of actual exposure. | `ready` |
| [PentAGI AI agent analysis](pentagi-2026-04/) | 4 CRITICAL static findings + 462 exfiltration events across 274 intercepted agent-to-LLM requests. 73.7% threat rate. Score: 18/100 — DANGEROUS BY DESIGN. | `ready` |

---

## Methodology

Each study applies the full MK ScorpioSec research pipeline:
- Static analysis with multiple tools (not just the "official" one)
- Cross-tool gap matrix: what each scanner covers vs. misses
- Post-quantum cryptography layer via [pq-audit](https://github.com/mk-scorpiosec/pq-audit)
- For AI agents: behavioral sandbox with instrumented LLM gateway + runtime monitoring
- Raw evidence published with every finding

---

## Open Source Tools

Tools developed or maintained by MK ScorpioSec and used in this research:

| Tool | Description | License |
|------|-------------|---------|
| [pq-audit](https://github.com/MK-ScorpioSec/pq-audit) | Post-quantum cryptography audit framework — 10-layer scan (code, cloud, deps, config, certs, network, containers, api, compliance, web3) with BROKEN_NOW / SNDL_VULNERABLE classification | Apache 2.0 |

Third-party tools used across studies:

| Tool | Vendor | License |
|------|--------|---------|
| [Trivy](https://github.com/aquasecurity/trivy) | Aqua Security | Apache 2.0 |
| [Checkov](https://github.com/bridgecrewio/checkov) | Bridgecrew / Palo Alto | Apache 2.0 |
| [TruffleHog](https://github.com/trufflesecurity/trufflehog) | Truffle Security | AGPL-3.0 |
| [Falco](https://falco.org/) | CNCF / Sysdig | Apache 2.0 |

---

## AI-assisted development

This project is built by MK ScorpioSec together with an AI development partner (Claude, by Anthropic). Commits made with its assistance carry a `Co-Authored-By: Claude` trailer; a few earlier commits, such as repository clean-ups, do not. All changes are reviewed and approved by the maintainer before they are merged.

## Contact

Security disclosure: [GitHub Security Advisories](https://github.com/mk-scorpiosec/research/security/advisories)

*I don't hunt threats. I am the threat.*
