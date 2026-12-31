# DepGuard MCP — Supply-Chain License, KEV & EU CRA Auditor

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-iberiatools-depguard-mcp-1dd20fa3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-iberiatools-depguard-mcp-1dd20fa3)

**Run on Apify Store:** [https://apify.com/iberiatools/depguard-mcp](https://apify.com/iberiatools/depguard-mcp)
**1-Click AI Agent Endpoint:** [https://mcp.apify.com/?tools=iberiatools/depguard-mcp](https://mcp.apify.com/?tools=iberiatools/depguard-mcp)
**Full Audit Guide:** [IberiaTools Hub — EU CRA Dependency Audit](https://iberiatools-hub.iberiatools.workers.dev/eu-cra-dependency-audit)

Zero-scraping dependency auditor for AI agents (`mcp.apify.com`), Claude, Cursor, n8n, Make, and CI workflows. Official public APIs only — zero headless browsers, zero proxies, zero PII.

## Sample Cost (Pay-Per-Event USD, Capped by `maxPackages`)

| Audit Size | Breakdown | Total Cost |
| --- | --- | --- |
| **10 packages** | `$0.005` start + `$0.015` manifest + `1 × $0.002` batch | **$0.022** |
| **50 packages** | `$0.005` start + `$0.015` manifest + `2 × $0.002` batch | **$0.024** |
| **200 packages** | `$0.005` start + `$0.015` manifest + `8 × $0.002` batch | **$0.036** |

## Quick MCP Setup (`mcpServers`)

```json
{
  "mcpServers": {
    "depguard": {
      "url": "https://mcp.apify.com/?tools=iberiatools/depguard-mcp"
    }
  }
}
```

## Example Output Item (Flat LLM/RAG JSON)

```json
{
  "name": "sspl-db-driver",
  "version": "1.2.0",
  "ecosystem": "npm",
  "licenseExpression": "SSPL-1.0",
  "licenseRisk": "network_copyleft",
  "vulnCount": 0,
  "inCisaKev": false,
  "craArticle14Trigger": false,
  "maintenanceScore": 78,
  "deprecated": false
}
```

## Supported Inputs

- `package-lock.json` (npm v1/v2/v3), `requirements.txt`, `pyproject.toml`, `Cargo.lock`, `go.mod`
- CycloneDX 1.4/1.5/1.6 and SPDX 2.2/2.3 SBOM JSON
- Explicit `packages` array (`{ name, version, ecosystem, license }`)
- Public GitHub repository URL (`https://github.com/owner/repo` — zero auth tokens)

See [`examples/sample_packages_input.json`](./examples/sample_packages_input.json) and [`examples/n8n_workflow_snippet.json`](./examples/n8n_workflow_snippet.json).

## Legal Notice

Reads strictly public non-personal package metadata (`api.deps.dev`, `api.osv.dev`, `cisa.gov`, `registry.npmjs.org`, `pypi.org`, `crates.io`). Technical metadata aid only — NOT legal advice or CE certification.

Published by **AnnexGate Ops** / [IberiaTools Hub](https://iberiatools-hub.iberiatools.workers.dev/).
