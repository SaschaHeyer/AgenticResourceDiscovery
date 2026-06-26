# ARD Ecosystem — Implementations, Contributors, Related Standards

## Reference implementations (live)

ARD is an open spec; multiple independent discovery services implement it. "Agent Finder"
([github.com/agentfinder](https://github.com/agentfinder)) is the *product* brand — it
exemplifies ARD but is not the spec.

### GitHub Agent Finder
- **What:** discovery service for agentic resources; integrated with GitHub Copilot as a remote MCP tool.
- **Endpoints:** base `https://agentfinder.github.com/api/v1`; search `POST …/api/v1/search`; MCP `…/api/v1/mcp`.
- **Demonstrates:** Copilot integration, ranked result matching for capability discovery.

### Hugging Face Discover
- **What:** search interface over thousands of Skills, ML Apps, and MCP servers across ARD-compliant services.
- **Access:** built into the `hf` CLI; REST `https://huggingface-hf-discover.hf.space/search`; MCP `…/mcp`.
- **Demonstrates:** multi-source discovery with federated catalog navigation and JSON output.

### Cisco AI Catalog (AGNTCY / Outshift)
- **What:** the AGNTCY Agent Directory implementation, with trust-manifest support for secure
  verification via publisher identity and resource integrity.
- **Endpoints:** manifest `https://ai-catalog.outshift.io/.well-known/ai-catalog.json`;
  query `https://ai-catalog.outshift.io/v1/agents`.
- **Demonstrates:** trust verification, card-type filtering, identity validation.

### Repo conformance reference
The `ards-project/ard-spec` repo also ships a zero-dependency mock registry
(`conformance/examples/registry-server.py`, port 9010) implementing `POST /search` and
`GET /agents`, plus an example manifest and a one-click demo (`conformance/bin/run-conformance-demo`).

## Enterprise adoption

**Google Cloud's Agent Registry** (within the Gemini Enterprise Agent Platform) is the first
production implementation: it manages governance, assigns namespaced URNs, and enforces security
policies using exactly this spec.

## Contributors & governance

A genuine multi-vendor working group. Organizations: **Cisco, Databricks, GitHub, GoDaddy,
Google, Hugging Face, Microsoft, Nvidia, Salesforce, ServiceNow, Snowflake**, plus **Amazon Web
Services**. Authors of the spec: **Junjie Bu (Google), R.V. Guha (Microsoft), Shaun Smith
(Hugging Face)**. (Guha is notable as the creator of RSS / Schema.org and a key RDF figure —
relevant given ARD's Schema.org-vocabulary support.)

Selected acknowledged contributors: Google — Alan Blount, Antonio Gulli, Polong Lin, Rao
Surapaneni, Srinivas Krishnan, Todd Segal; Microsoft — Kevin Scott, Jennifer Marsman, R.V. Guha;
GitHub — Evan Boyle, Jeremy Moseley, Meagan Cojocar, Trent Jones; Cisco — Guillaume De Saint
Marc, Luca Muscariello, Vijoy Pandey; plus contributors from AWS, Databricks, GoDaddy, Nvidia,
Salesforce, Snowflake.

**Governance:** no formal governance/working-group process is published yet — "designed,
reviewed, and supported by agent builders" at the listed orgs. Contribution model: normative spec
changes (`spec/ard.md` + `spec/schemas/`) start as a GitHub **issue** for discussion, then a
maintainer lands the change; everything else (examples, tooling, docs, typo/link fixes) is a
direct **PR**. License: Apache 2.0.

## Related standards & how ARD fits

- **ai-catalog** — the *base* standard ARD extends. It owns the artifact-agnostic data model, the
  progressive trust layer, and the verification rules. ARD adds `urn:air:` identifiers, root-level
  `capabilities`, and `representativeQueries` on top. (See `glossary-and-faq.md` and the
  ai-catalog spec page in `links.md`.)
- **MCP / A2A / Skills / OpenAPI** — *execution / invocation* protocols. ARD is the discovery
  layer **above** them: it's the "DNS + search engine" tier for agents, while these remain the
  "TCP/HTTP" that moves data. Complementary, never competitive.
- **Agent Name Service (ANS)** — complementary, not competing. ARD does task-based discovery
  across resource types; ANS does secure naming + PKI-verified identity. ARD entries can reference
  ANS identities in their `trustManifest`. The tagline: **"find the resource with ARD, and trust
  the name behind it with ANS."**
- **DID / SPIFFE / JWS** — the cryptographic primitives the trust layer leans on (`did:web`,
  SPIFFE SVIDs, detached JWS signatures).

## The layered mental model

```
Connectors (Claude Skill / MCP connector, Gemini Gem / CLI)   ← user-facing wiring
        │
Agent Finder (GitHub, Hugging Face, Cisco, Google Cloud …)    ← the product layer
        │
ARD (urn:air: IDs, REST /search /explore /agents, federation) ← discovery protocol
        │
ai-catalog (data model + progressive trust + verification)    ← base standard
        │
MCP / A2A / Skills / APIs  +  ANS (naming)                    ← execution + naming
```
