# ARD Architecture Decision Records & Version History

The `adr/` directory in `ards-project/ard-spec` records *why* design choices were made. Read this
when asked about rationale or how the spec evolved. ADRs are summarized below in number order.

## ADR-0001 — Registry introspection via `POST /explore` *(Superseded by ADR-0005)*
Need: let clients query a registry's capabilities (supported media types, protocols, federation)
and telemetry (counts, breakdowns) before deep searches. Chose a **dynamic `POST /explore`** over a
static `GET /stats`, because explore is a *superset*: an empty query yields global telemetry, while a
filtered query yields faceted navigation. Keeps `/agents` focused on records.

## ADR-0002 — Search pagination *(Accepted)*
`POST /search` can match huge subsets; unbounded responses risk latency, serialization cost, and
client crashes, and waste CPU scoring records nobody reads. Mandated root-level **`pageSize`**
(default 10, max 100) and **`pageToken`** (base64 cursor), aligned with `GET /agents` paging.

## ADR-0003 — URN placeholder alignment with RFC 2606 *(Accepted)*
Local-dev placeholders like `local.dev` / `local.internal` are invalid: `.dev` is a live Google
gTLD (DNS conflict) and invented TLDs violate RFC 2606/6761. **Decision:** use reserved testing
domains — `agent.localhost` (recommended for sandboxes; maps to loopback) and `example.com` (docs).

## ADR-0004 — Exclude EBNF filters & sorting from `/search` *(Accepted)*
Generic EBNF Boolean strings + custom `orderBy` inside semantic search would (1) fight relevance
ranking, (2) be error-prone for LLMs to generate, (3) add heavy per-query cost. **Decision:**
`POST /search` = relevance-driven with simple flat/structured filters; `GET /agents` = deterministic
browse and the *only* home of EBNF `filter` + `orderBy`.

## ADR-0005 — Shared query model + `POST /explore` *(Accepted, v0.5.0)*
Unified the `query` envelope (`text` + wrapped `filter`) across `/search` and `/explore`, protecting
reserved keywords (`text`, `federation`) from collision with dynamic filter values. Retained
backwards-compatible flat shorthand keys (`type`, `compliance`, `publisher`) alongside dot-notation
paths for Schema.org / `metadata.*`. Formally introduced the optional `/explore` facet endpoint.

## ADR-0006 — Federation parameter at root level *(Accepted, v0.5.0)*
`federation` controls *how/where* a query routes, not *what* it searches — so it was moved out of the
nested `query` block to the **root** of the `POST /search` payload (sibling to `query`, `pageSize`,
`pageToken`). Also keeps federation out of the shared query model, so `/explore` (which must not
federate, to protect facet maps from skew) stays clean.

## ADR-0007 — URN pattern flexibility & underscore support *(Accepted)*
The original pattern required exactly three segments, used an unsafe `.-:` character range (matched
illegal `/`), and disallowed underscores. **Decision:** RFC 8141-compliant flexible pattern
`^urn:air:[a-zA-Z0-9.-]+(:[a-zA-Z0-9._-]+)+$` — allows no namespace (`urn:air:acme.com:assistant`),
multi-segment hierarchy (`urn:air:acme.com:finance:trading:trader`), and underscores
(`tax_agent`).

## ADR-0008 — Rename MCP media type to `application/mcp-server-card+json` *(Accepted)*
The catalog entry is a **discovery card** (descriptors, capabilities, trust), not the live MCP
socket/stdio stream. Renamed `application/mcp-server+json` → **`application/mcp-server-card+json`** for
parallelism with `application/a2a-agent-card+json` and to avoid IANA-registration confusion about
governing the operational stream.

## ADR-0009 — URN NID `ai` → `air` *(Accepted)*
RFC 8141 requires a URN NID longer than two characters; `ai` (2 chars) is invalid. Changed the prefix
from `urn:ai:` to **`urn:air:`** across schemas, OpenAPI, CDDL, and mock data, also aligning with
ai-catalog. Implementers must update identifier schemas accordingly.

## Net effect of the ADRs on current normative forms
- Identifier: `urn:air:<publisher>:<namespace>:<name>` (ADR-0007, ADR-0009).
- MCP media type: `application/mcp-server-card+json` (ADR-0008).
- `/search`: relevance + simple filters, root-level `federation`/`pageSize`/`pageToken` (ADR-0002,
  0004, 0006); shared query envelope with `/explore` (ADR-0005).
- `/explore`: optional facet/telemetry endpoint, non-federating (ADR-0001→0005).
- Local-dev URNs: `agent.localhost` / `example.com` placeholders (ADR-0003).

## Version timeline (from ADRs + spec header)
- **v0.4 / v0.4.2** — early design: federation nested in query; pagination + EBNF-exclusion decided.
- **v0.5.0** — shared query model, `/explore`, federation moved to root.
- **v0.9 (Draft)** — current spec (`spec/ard.md`, dated May 28 2026); media-type-driven, REST-mandated.
- **June 17 2026** — public announcement by Google.
