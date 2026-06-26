# ARD — Canonical Links & Sources

All authoritative URLs for Agentic Resource Discovery. When the user wants source material or you
need to verify a precise detail, point here. The **repo is the single source of truth**; the docs
site is a rendered companion that occasionally lags (e.g. `urn:ai:` vs `urn:air:`).

## Primary

| What | URL |
| :-- | :-- |
| Docs site (home) | https://agenticresourcediscovery.org/ |
| Rendered spec | https://agenticresourcediscovery.org/spec/ |
| Spec repo (source of truth) | https://github.com/ards-project/ard-spec |
| Announcement (Google Developers Blog, Jun 17 2026) | https://developers.googleblog.com/announcing-the-agentic-resource-discovery-specification/ |
| Base standard — ai-catalog | https://github.com/Agent-Card/ai-catalog |
| Agent Finder (product) | https://github.com/agentfinder |
| Connectors repo (Claude skills / Gemini gems) | https://github.com/ards-project/connectors |
| Docs feedback issues | https://github.com/ards-project/docs/issues |
| Spec feedback issues | https://github.com/ards-project/ard-spec/issues |

## Docs site pages

| Page | URL |
| :-- | :-- |
| Introduction | https://agenticresourcediscovery.org/introduction/ |
| Get started | https://agenticresourcediscovery.org/get_started/ |
| How ARD works | https://agenticresourcediscovery.org/how_ard_works/ |
| How to publish | https://agenticresourcediscovery.org/how_to_publish/ |
| How to build a client | https://agenticresourcediscovery.org/how_to_build_a_client/ |
| Reference implementations | https://agenticresourcediscovery.org/ref_implementations/ |
| Connect (index) | https://agenticresourcediscovery.org/connect/ |
| Connect → Claude | https://agenticresourcediscovery.org/connect/claude/ |
| Connect → Gemini | https://agenticresourcediscovery.org/connect/gemini/ |
| Spec | https://agenticresourcediscovery.org/spec/ |
| ai-catalog spec | https://agenticresourcediscovery.org/ai_catalog_spec/ |
| Glossary | https://agenticresourcediscovery.org/glossary/ |
| FAQ | https://agenticresourcediscovery.org/faq/ |
| Contributors | https://agenticresourcediscovery.org/contributors/ |

## Spec repo files (`ards-project/ard-spec`)

| File | Path | Purpose |
| :-- | :-- | :-- |
| The specification | `spec/ard.md` | Normative spec (single source of truth). |
| URN naming guide | `spec/urn-naming-guide.md` | Publisher/URN best practices per deployment context. |
| JSON Schema | `spec/schemas/ai-catalog.schema.json` | Draft 2020-12 manifest validation. |
| CDDL | `spec/schemas/ard.cddl` | RFC 8610 authoritative grammar (JSON + CBOR). |
| OpenAPI | `spec/schemas/ard.openapi.yaml` | OpenAPI 3.1 REST contract. |
| ADRs | `adr/0001…0009-*.md` | Architecture decision records (see adrs-and-history.md). |
| Conformance CLI | `conformance/bin/conformance-test` | Manifest + registry validator. |
| Conformance demo | `conformance/bin/run-conformance-demo` | One-click end-to-end suite. |
| Mock registry | `conformance/examples/registry-server.py` | Reference `/search` + `/agents` server (port 9010). |
| Example manifest | `conformance/examples/ai-catalog.json` | Spec-compliant sample. |

## Reference-implementation endpoints

| Implementation | Endpoints |
| :-- | :-- |
| GitHub Agent Finder | base `https://agentfinder.github.com/api/v1` · search `…/api/v1/search` · MCP `…/api/v1/mcp` |
| Hugging Face Discover | search `https://huggingface-hf-discover.hf.space/search` · MCP `https://huggingface-hf-discover.hf.space/mcp` · `hf` CLI |
| Cisco AI Catalog (AGNTCY/Outshift) | manifest `https://ai-catalog.outshift.io/.well-known/ai-catalog.json` · query `https://ai-catalog.outshift.io/v1/agents` |

## Related standards / primitives

| Standard | Relevance |
| :-- | :-- |
| Model Context Protocol (MCP) | Execution protocol ARD wraps (`application/mcp-server-card+json`). |
| A2A (Agent-to-Agent) | Execution protocol ARD wraps (`application/a2a-agent-card+json`). |
| Agent Name Service (ANS) | Complementary secure naming / PKI ("find with ARD, trust the name with ANS"). |
| RFC 8141 | URN syntax (governs `urn:air:` NID rules). |
| RFC 2606 / RFC 6761 | Reserved domains for local-dev placeholders (`example.com`, `*.localhost`). |
| RFC 8610 | CDDL (the authoritative schema grammar). |
| SPIFFE / DID (`did:web`) / JWS | Trust-layer cryptographic primitives. |
| Schema.org | Optional descriptive vocabulary usable as search filter dimensions. |

## Quick commands

```bash
# Clone the source of truth
git clone https://github.com/ards-project/ard-spec.git

# Validate a manifest (JSON Schema)
npx ajv-cli validate -s spec/schemas/ai-catalog.schema.json -d path/to/ai-catalog.json

# Validate a manifest or live registry (repo CLI)
./conformance/bin/conformance-test manifest https://example.com/.well-known/ai-catalog.json
./conformance/bin/conformance-test registry http://localhost:9010/api
./conformance/bin/run-conformance-demo

# Search a live Agent Finder
curl -s https://agentfinder.github.com/api/v1/search \
  -H 'content-type: application/json' \
  -d '{"query":{"text":"summarize a PDF"},"pageSize":3}' | jq '.results[]'
```
