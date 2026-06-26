# ARD Specification — Core Reference

Normative reference for the Agentic Resource Discovery Specification, v0.9 (Draft).
Distilled from `ards-project/ard-spec` `spec/ard.md` + `spec/schemas/`. The repo is the
single source of truth; where the docs site disagrees, the repo wins.

> **Always use the current normative forms:** `urn:air:` (not `urn:ai:`) and
> `application/mcp-server-card+json` (not `application/mcp-server+json`). See §Media Types.

## Table of contents

1. [What ARD is and isn't](#1-what-ard-is-and-isnt)
2. [Core design principles](#2-core-design-principles)
3. [The data model — ai-catalog.json](#3-the-data-model--ai-catalogjson)
4. [Catalog Entry object](#4-catalog-entry-object)
5. [The urn:air: identifier](#5-the-urnair-identifier)
6. [Host Info object](#6-host-info-object)
7. [Media types](#7-media-types)
8. [Identity & Trust — trustManifest](#8-identity--trust--trustmanifest)
9. [Discovery mechanisms](#9-discovery-mechanisms)
10. [The Registry REST API](#10-the-registry-rest-api)
11. [Federation](#11-federation)
12. [End-to-end integration example](#12-end-to-end-integration-example)
13. [Formal schemas & conformance](#13-formal-schemas--conformance)
14. [Error codes](#14-error-codes)

---

## 1. What ARD is and isn't

**Is:** an open, federated standard defining how agentic resources (MCP tools, A2A
agents, Skills, APIs, datasets, registries) are **cataloged, discovered, and searched**
across networks of discovery services. It moves capability *selection* out of the LLM
context window into a dedicated search service.

**Is not:**
- **Not an execution runtime.** It does not replace MCP, A2A, APIs, or Skills. It works
  **entirely before invocation** — discover, then connect via the resource's *native* protocol.
- **Not a centralized catalog.** Federated: many independent registries index different
  slices and apply their own trust/ranking policies.
- **Auth is delegated** to the native artifact protocol; **physical distribution** (OCI,
  npm) is backend infrastructure, not part of the discovery record.

**The problem it solves:** the "discovery bottleneck." Today agents are pre-installed or
hardcoded (app-store model); that breaks at scale and forces every tool description into
the context window. ARD answers one question — *"what agentic resource can help with this
task?"* — and stops there.

## 2. Core design principles

- **3.1 Search-first discovery** — agents discovered dynamically via search, not pre-installed.
- **3.2 Scalability beyond context windows** — selection happens in a search service using
  IR techniques, not by injecting all descriptions into the LLM.
- **3.3 Artifact-agnostic envelope** — ARD never defines the internal schema of MCP/A2A/etc.
  A `type` field (an IANA media type) says *what* an artifact is; the artifact protocol owns
  the details.
- **3.4 Strict value-or-reference** — an entry carries **exactly one** of `url` (remote ref)
  or `data` (inline document). Enforced via JSON Schema `oneOf`.
- **3.5 Universal baseline for federation** — a registry **MUST** expose a standard HTTP REST
  search interface so any HTTP client can participate.
- **3.6 Separation of concerns** — authentication is delegated to the artifact protocol;
  distribution is infrastructure.

## 3. The data model — ai-catalog.json

The capability manifest hosted at `/.well-known/ai-catalog.json`:

```json
{
  "specVersion": "1.0",
  "host": {
    "displayName": "Acme Enterprise AI",
    "identifier": "did:web:acme.com"
  },
  "entries": [ /* catalog entries */ ]
}
```

- `specVersion` — `"1.0"` (required).
- `host` — Host Info object (see §6); optional in CDDL, present in practice.
- `entries` — array of one or more Catalog Entry objects (required).

Entries can be **nested**: an entry of type `application/ai-catalog+json` can embed a
sub-catalog via `data` (a bundle) or point to one via `url`. An entry of type
`application/ai-registry+json` points to a dynamic search endpoint (this is how registries
are discovered within a static manifest). The base ai-catalog standard also defines a
root-level `collections` field for references to related sub-catalogs.

## 4. Catalog Entry object

**Required** in every entry:

| Field | Type | Description |
| :-- | :-- | :-- |
| `identifier` | String | Globally unique logical ID. MUST be a domain-anchored URN: `urn:air:<publisher>:<namespace>:<name>` (see §5). |
| `displayName` | String | Human-readable name. |
| `type` | String | IANA media type of the artifact (see §7). |

**Exactly one of** (the value-or-reference rule, §3.4):

| Field | Type | Description |
| :-- | :-- | :-- |
| `url` | String | URL to retrieve the full artifact document. |
| `data` | Object | The complete artifact document inline. |

**Optional:**

| Field | Type | Description |
| :-- | :-- | :-- |
| `description` | String | Short description. |
| `tags` | Array | Keywords for filtering. |
| `capabilities` | Array | Strings naming specific skills/tools (e.g. `["WeatherTool"]`) for fast DB filtering without fetching the full artifact. |
| `representativeQueries` | Array | 2–5 sample NL queries (e.g. `["find me a flight booking agent"]`); registries build semantic embeddings from these. SHOULD be 2–5; JSON Schema enforces `minItems: 2, maxItems: 5`. |
| `version` | String | Artifact version. |
| `updatedAt` | String | ISO 8601 timestamp. |
| `metadata` | Map | Custom key-value pairs. |
| `trustManifest` | Object | Verifiable identity/trust metadata (see §8). |

Entries MAY also use Schema.org vocabulary in descriptive fields; any such structured
markup (pricing, geographic coverage, languages, certifications) becomes a filter dimension
in the Search API (§4.5 of the spec).

## 5. The urn:air: identifier

```
urn:air:<publisher>:<namespace>:<agent-name>
```

- `urn` — mandatory prefix (RFC 8141).
- `air` — the Namespace Identifier (NID); designates the AI artifact/agent discovery
  ecosystem. (Changed from `ai` because RFC 8141 requires NID ≥ 3 chars — ADR-0009.)
- `<publisher>` — the NSS root. **MUST be a fully qualified domain name (FQDN)** representing
  the publisher (e.g. `acme.com`, `github.com`). Acts as the trust anchor and MUST be
  verifiable against `trustManifest.identity`.
- `<namespace>` — **optional**, hierarchical segments separated by `:` (e.g. `finance:trading`).
- `<agent-name>` — mandatory terminal short name (e.g. `assistant`, `pptx-creator`).

**JSON Schema pattern:** `^urn:air:[a-zA-Z0-9.-]+(:[a-zA-Z0-9._-]+)+$` — flexible: allows
zero or many namespace segments and underscores (ADR-0007).

**Why a URN and not a URL (Appendix C — the architectural heart):**
1. **Nomenclature stability** — a URL conflates logical identity with physical location;
   migrate clouds and it breaks. The URN is a permanent "noun"; location lives in `url`/`data`.
2. **Separation of concerns** — discovery needs a stable index key; zero-trust execution
   needs dynamic crypto tokens (SPIFFE/DID/X.509). Don't force one URI to do both.
3. **Decentralized trust binding** — because `<publisher>` is an FQDN, a registry extracts
   the domain and cross-checks it against `trustManifest.identity`. Nobody can publish
   `urn:air:google.com:tax-agent` without proving control of `google.com`. No central
   naming committee required.
4. **Ergonomics** — supports the `Assistant@Acme` resolution/display pattern.
5. **Cross-network uniqueness** — DNS already guarantees global uniqueness, so catalogs merge
   safely across federated registries.

## 6. Host Info object

| Field | Type | Description |
| :-- | :-- | :-- |
| `displayName` | String | Human-readable host name. |
| `identifier` | String | Optional. Verifiable identifier (DID or domain), e.g. `did:web:acme.com`. |
| `documentationUrl` | String | Optional. |
| `logoUrl` | String | Optional. |
| `trustManifest` | Object | Optional. Trust metadata for the host. |

## 7. Media types

The `type` field is an IANA media type identifying the artifact (the discovery *card*,
not the live runtime). Common values:

| Media type | Means |
| :-- | :-- |
| `application/mcp-server-card+json` | MCP server discovery card. **Renamed from `application/mcp-server+json`** (ADR-0008). |
| `application/a2a-agent-card+json` | A2A agent card. |
| `application/ai-skill` / `application/ai-skill+md` | A Skill. |
| `application/ai-catalog+json` | A nested catalog / bundle (inline `data` or referenced `url`). |
| `application/ai-registry+json` | A dynamic registry search endpoint (how registries are advertised). |
| `application/parquet`, etc. | Arbitrary data artifacts (e.g. datasets). |

> **IANA status:** `a2a-agent-card+json` and `mcp-server-card+json` are de-facto community
> standards tracking toward formal registration; well-known path directories (e.g.
> `/.well-known/agent-card.json`) are registered, but full type registrations are pending.
> Intermediaries should omit strict verification of these types meanwhile.

## 8. Identity & Trust — trustManifest

Optional object alongside an entry's content, kept separate so simple cases stay lightweight.
Defined by the ai-catalog spec; ARD consumes it.

**trustManifest:**

| Field | Type | Description |
| :-- | :-- | :-- |
| `identity` | String | **Required.** Globally unique crypto workload identifier (SPIFFE ID, DID, or HTTPS FQDN URI). Decoupled from the discovery `identifier`. Its trust domain MUST align with the URN's publisher domain. |
| `identityType` | String | Optional hint: `"spiffe"`, `"did"`, `"https"`, `"other"`. |
| `attestations` | Array | Optional. Verifiable claims (see below). |
| `provenance` | Array | Optional. Lineage links (see below). |
| `signature` | String | Optional. Detached JWS over the trust manifest content. |

**Attestation:** `type` (required, e.g. `"SOC2-Type2"`, `"HIPAA-Audit"`, `"GDPR"`),
`uri` (required, location of the doc), `digest` (optional integrity hash). (CDDL also lists
`mediaType`.)

**Provenance Link:** `relation` (required: `"derivedFrom"` / `"publishedFrom"` /
`"copiedFrom"`), `sourceId` (required), `sourceDigest` (optional).

Full verification procedures (signature checking, key resolution) live in the core
ai-catalog spec. **Trust philosophy:** ARD *carries* claims; the registry curates and the
client verifies. The protocol never computes safety.

**Example (enterprise entry with trust):**
```json
{
  "identifier": "urn:air:acme.com:travel:concierge",
  "displayName": "Travel Concierge",
  "type": "application/a2a-agent-card+json",
  "url": "https://api.acme.com/travel/concierge.json",
  "trustManifest": {
    "identity": "spiffe://acme.com/travel/concierge",
    "identityType": "spiffe",
    "attestations": [
      { "type": "SPIFFE-X509", "uri": "https://acme.com/.well-known/spiffe/jwks" },
      { "type": "SOC2-Type2", "uri": "https://trust.acme.com/reports/soc2.pdf" },
      { "type": "GDPR", "uri": "https://trust.acme.com/compliance/gdpr" }
    ]
  }
}
```

## 9. Discovery mechanisms

Publishers advertise their manifest via any of:

- **Well-Known URI** — `https://{domain}/.well-known/ai-catalog.json` (primary).
- **Agentmap directive** — a line in `robots.txt`: `Agentmap: https://example.com/catalog.json`.
- **HTML link tag** — `<link rel="ai-catalog" href="...">` in the document `<head>`.
- **DNS Service Binding records** — TXT `_catalog._agents.example.com` → static manifest URL;
  SRV `_search._agents.example.com` → dynamic registry search endpoint. Useful for S3 /
  GitHub Pages hosting.

**Ingestion pipelines:** registries MUST support **web ingestion** (crawling discovered
`ai-catalog.json` files); MAY additionally scan git, npm, or OCI registries.

## 10. The Registry REST API

A registry **MUST** expose a REST search interface. Its base URL is found by locating a
manifest entry of type `application/ai-registry+json`. All endpoints share a common `query`
object with `text` (NL) and `filter` (structured) members.

**Shared query model:**
```json
{
  "query": {
    "text": "find me a flight booking agent",
    "filter": {
      "type": ["application/a2a-agent-card+json"],
      "tags": ["finance"],
      "trustManifest.attestations.type": ["SOC2-Type2"]
    }
  }
}
```
- `text` + `filter` **compose**: an entry matches if it satisfies `text` relevance (when
  present) AND every `filter` constraint (when present).
- **Filter semantics:** keys are dot-paths into the entry; within one key values OR; across
  keys they AND; when the value at a path is an array, a constraint matches if any element does.
- **Extensibility:** any entry attribute is filterable — standard fields, nested
  `trustManifest.*`/`host.*`, custom `metadata.*`, and Schema.org fields. `publisher` is
  **derived** from the URN's `<publisher>` segment, not stored. A registry MAY reject an
  unsupported filter path with `400`.

### POST /search (required)
NL search returning entries ranked by relevance. `text` **required**, `filter` optional.
Root-level params (siblings of `query`, per ADR-0006): `federation` (`auto` default /
`referrals` / `none`), `pageSize` (default 10, max 100), `pageToken`.

Response: `results[]` (catalog entries plus `score` and `source`), optional `referrals[]`,
optional `pageToken`.

- **`score`** is semantic **relevance only**, 0–100. It **MUST NOT** be read as a trust,
  compliance, or safety rating — trust is fully decoupled (the trustManifest layer).
- **`source`** is the registry base URL that produced the result.

```json
{
  "results": [
    { "identifier": "urn:air:acme.com:agent:assistant", "displayName": "Corporate Assistant (A2A)",
      "type": "application/a2a-agent-card+json", "url": "https://api.acme.com/agents/assistant.json",
      "score": 95, "source": "https://registry.acme.com/api/v1/" }
  ],
  "referrals": [
    { "identifier": "urn:air:nlweb.ai:registry:public", "displayName": "Public Agent Finder",
      "type": "application/ai-registry+json", "url": "https://finder.nlweb.ai/search" }
  ],
  "pageToken": "eyJwYWdlIjogMn0="
}
```

*(Informative)* implementations may resolve NL queries via LLM interpretation + vector
embeddings, and route globally via federated DHTs (e.g. IPFS Kademlia) or DNS-AID.

### POST /explore (optional)
Returns an **aggregation** (facets) over the matched set rather than ranked entries — for
introspection ("which media types exist?"). Both `text` and `filter` optional (empty query
= whole registry = telemetry). Requires `resultType` (only defined shape: `facets`, each
with `field`, optional `limit` default 20, optional `minCount`).

Response: `resultType: "facets"` and `facets` keyed by field, each with `buckets`
(`value` + `count`) and `otherCount`. Facets cover the **full matched set**, not a page.
For text queries a registry-defined relevance cutoff applies (same cutoff governs Search and
Explore). **Explore does not federate.** Unimplemented → `501 Not Implemented`.

### GET /agents (optional)
Deterministic, cacheable browse for developer portals. No relevance scores. Params:
`filter` (EBNF expression — see below), `orderBy` (e.g. `name`, `created_at DESC`),
`pageSize` (default 20, max 100), `pageToken`. EBNF filter fields: `displayName`, `type`,
`publisherId`, `createdAfter`, `updatedAfter` (AND across params, OR within comma-separated
values). EBNF + sorting live *only* here, never in `/search` (ADR-0004).

### Protocol wrappers (optional)
A registry MAY additionally expose its search natively as an **MCP tool** or **A2A skill**.
The response MUST be the same catalog-entry format; request shape may vary (pending definition).

## 11. Federation

Because REST is mandated, registry-to-registry routing is plain HTTP, controlled by the
client via the root-level `federation` param on `/search`:

- **`auto`** — the registry queries upstreams, merges their results with its own, returns one
  unified set.
- **`referrals`** — the registry returns its own results **plus** referral entries (other
  registries) the client may follow itself. Client controls topology.
- **`none`** — local index only.

`/explore` deliberately does not federate (protects facet maps from comparative skew, ADR-0006).

## 12. End-to-end integration example

User: *"Book me a flight to Tokyo and file the travel expense report."*
1. Orchestrator queries the enterprise registry with `federation: "referrals"`.
2. Registry returns an internal expense agent + referrals to other registries.
3. Orchestrator follows a referral to a public registry, searches for flight-booking agents.
4. Orchestrator now has both capabilities and invokes each via its native protocol (A2A for
   booking, MCP for expense filing).

## 13. Formal schemas & conformance

Three machine-readable schemas, by role (Appendix D):
- **CDDL** — `spec/schemas/ard.cddl` (RFC 8610): authoritative abstract grammar, JSON + CBOR.
- **JSON Schema** (Draft 2020-12) — `spec/schemas/ai-catalog.schema.json`: runtime validation.
  Enforces the URN pattern, the `oneOf` value-or-reference rule, SPIFFE/DID struct checks,
  and `representativeQueries` 2–5 sizing.
- **OpenAPI 3.1** — `spec/schemas/ard.openapi.yaml`: the REST contract for codegen.

**Validation:**
```bash
# JSON Schema via AJV
npx ajv-cli validate -s spec/schemas/ai-catalog.schema.json -d path/to/ai-catalog.json

# Repo conformance CLI (zero-dependency Python)
./conformance/bin/conformance-test manifest path/to/ai-catalog.json
./conformance/bin/conformance-test manifest https://example.com/.well-known/ai-catalog.json
./conformance/bin/conformance-test registry http://localhost:9010/api
./conformance/bin/run-conformance-demo   # spins up a mock registry + runs the suite
```
The CLI has a **manifest** mode (JSON Schema + semantic checks: URN format, value-or-reference,
representativeQueries sizing) and a **registry** mode (probes `POST /search` and `GET /agents`,
validates status codes, pagination envelopes, scores, entry structure).

## 14. Error codes

| HTTP | Error code | Meaning |
| :-- | :-- | :-- |
| 400 | INVALID_ARGUMENT | Malformed query or invalid filter syntax. |
| 401 | UNAUTHENTICATED | Invalid/missing credentials. |
| 404 | NOT_FOUND | Non-existent agent or registry. |
| 429 | RATE_LIMIT_EXCEEDED | Too many requests. |
| 500 | INTERNAL_ERROR | Internal server failure. |
| 501 | (Not Implemented) | Returned by `/explore` when unsupported. |
