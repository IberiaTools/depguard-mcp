# DepGuard MCP — Supply-Chain License, KEV & EU CRA Auditor

**Run on Apify Store:** [https://apify.com/iberiatools/depguard-mcp](https://apify.com/iberiatools/depguard-mcp)
**1-Click AI Agent Endpoint:** [https://mcp.apify.com/?tools=iberiatools/depguard-mcp](https://mcp.apify.com/?tools=iberiatools/depguard-mcp)
**Full Audit Guide:** [IberiaTools Hub — EU CRA Dependency Audit](https://iberiatools-hub.iberiatools.workers.dev/eu-cra-dependency-audit)

Zero-scraping dependency auditor for AI agents (`mcp.apify.com`), n8n, Make, and CI workflows. Audits npm, PyPI, Cargo, Go, CycloneDX, and SPDX using official public APIs only — zero headless browsers, zero proxies, zero target-site scraping.

---

## Supported Inputs

- `package-lock.json` (npm v1/v2/v3)
- `requirements.txt` and `pyproject.toml` (PEP 621 & Poetry)
- `Cargo.lock` (Rust)
- `go.mod` (Go)
- CycloneDX 1.4/1.5/1.6 and SPDX 2.2/2.3 SBOM JSON
- Explicit `packages` array (`{ name, version, ecosystem, license }`)
- Public GitHub repository URL (`https://github.com/owner/repo` — zero auth tokens)

See [`examples/sample_packages_input.json`](./examples/sample_packages_input.json) and [`examples/n8n_workflow_snippet.json`](./examples/n8n_workflow_snippet.json).

## Outputs

Flat LLM/RAG-ready dataset plus an `AUDIT_REPORT` Key-Value Store JSON containing:

1. **SPDX license-risk classification** (permissive, weak copyleft, strong copyleft, network copyleft AGPL/SSPL, source-available BUSL, unknown) with compound `AND`/`OR` precedence.
2. **OSV.dev CVE advisories** correlated with CISA Known Exploited Vulnerabilities (KEV) and an EU CRA Article 14 24h trigger boolean.
3. **Maintenance, deprecation, yanked, and publish-age score (0–100)** from `deps.dev` and official registries (npm, PyPI, crates.io).
4. **EU CRA BSI TR-03183-2 SBOM completeness score (0–100).**

## Transparent Pay-Per-Event (PPE) Pricing

| Event | Price (USD) | Description |
| --- | --- | --- |
| `actor-start` | `$0.005` | Per run |
| `depguard-manifest-audit` | `$0.015` | Per manifest/repo audit |
| `depguard-package-batch-25` | `$0.002` | Per batch of up to 25 unique packages audited |

**Example:** Auditing a 50-package lockfile costs `$0.005 + $0.015 + $0.004 = $0.024` total.

## Data & Legal Notice

Reads strictly public non-personal package metadata from official open-source APIs (`api.deps.dev`, `api.osv.dev`, `cisa.gov`, `registry.npmjs.org`, `pypi.org`, `crates.io`). Technical metadata aid only — NOT legal advice or CE certification.

## Publisher

AnnexGate Ops / [IberiaTools Hub](https://iberiatools-hub.iberiatools.workers.dev/)
