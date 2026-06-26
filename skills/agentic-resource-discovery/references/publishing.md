# Publishing an ARD Catalog

How to make your agentic resources discoverable. Source: the docs "How to publish" guide +
the repo's `spec/urn-naming-guide.md`. Three steps: create the manifest, host it, optionally
add DNS discovery.

## Step 1 — Create `ai-catalog.json`

A static manifest inventorying your resources. Minimal valid shape:

```json
{
  "specVersion": "1.0",
  "host": {
    "displayName": "Acme Enterprise AI",
    "identifier": "did:web:acme.com"
  },
  "entries": [
    {
      "identifier": "urn:air:acme.com:server:weather",
      "displayName": "Weather Data Node",
      "type": "application/mcp-server-card+json",
      "url": "https://api.acme.com/mcp/weather.json",
      "capabilities": ["WeatherTool", "ForecastTool"],
      "description": "Enterprise weather MCP server for live telemetry.",
      "representativeQueries": [
        "what is the current wind speed in Chicago",
        "get the 5-day forecast for Seattle"
      ]
    }
  ]
}
```

Per-entry checklist (full field reference in `specification.md` §4):
- **Required:** `identifier` (a `urn:air:` URN — §5 of specification.md), `displayName`, `type`
  (an IANA media type — see §7), and **exactly one** of `url` or `data`.
- **Strongly recommended:** `description`, `capabilities` (fast filtering), and
  `representativeQueries` (2–5; registries build semantic embeddings from these — they are the
  single biggest lever on search recall).
- **Optional:** `tags`, `version`, `updatedAt`, `metadata`, `trustManifest`.

You can **inline** small artifacts with `data` instead of `url` (e.g. an MCP server card with
its tool schemas), **nest** a sub-catalog/bundle with type `application/ai-catalog+json`, and
advertise a dynamic search service with type `application/ai-registry+json`.

## Step 2 — Host the manifest

Serve it at the well-known path:
```
https://<your-domain>/.well-known/ai-catalog.json
```
Server requirements:
- **HTTPS only.**
- `Content-Type: application/json`.
- `Access-Control-Allow-Origin: *` — **essential** so crawlers can read it.

No central registration is required — full publisher sovereignty. Compliant discovery services
crawl and index your endpoint organically.

## Step 3 — DNS discovery (optional, for non-standard hosting)

If you can't serve `/.well-known/`, point to the manifest via DNS (works for S3, GitHub Pages):

- **Static manifest (TXT):** host `_catalog._agents.yourdomain.com`, type `TXT`,
  value `"url=https://custom-location/ai-catalog.json"`.
- **Dynamic search service (SRV):** service `_search._agents.yourdomain.com`, type `SRV`,
  port `443`, target your search-service domain.

Other advertise mechanisms (see specification.md §9): a `robots.txt` `Agentmap:` line, or an
HTML `<link rel="ai-catalog" href="...">` tag in the page `<head>`.

## URN naming by deployment context

The `<publisher>` segment **must be an FQDN** and must align with the crypto identity in
`trustManifest`. Choose it by context (`spec/urn-naming-guide.md`):

| Context | Publisher FQDN | URN example | Physical `url` | Trust |
| :-- | :-- | :-- | :-- | :-- |
| Enterprise / owns a domain | real corporate domain | `urn:air:acme.com:finance:tax-agent` | `https://api.acme.com/...` | Full (SPIFFE/mTLS/DID) |
| Solo dev, public, no domain | a namespace you control on a public host | `urn:air:gitlab.com:johndoe:weather-tool` | `https://gitlab.com/...` | Basic sigs / web DID |
| Local / private dev | RFC 2606/6761 reserved placeholder | `urn:air:agent.localhost:testing:analyzer` | `http://localhost:8080/...` | None (syntax only) |

**Solo-dev anchors** (domains are globally unique via DNS, so these avoid collisions):
`urn:air:github.com:<user>:<agent>`, `urn:air:gitlab.com:<user>:<agent>`,
`urn:air:npmjs.com:<user>:<agent>`, `urn:air:pypi.org:<user>:<agent>`,
`urn:air:<user>.github.io:<agent>`, `urn:air:<app>.vercel.app:<agent>`,
`urn:air:<site>.netlify.app:<agent>`.

**`localhost` is an anti-pattern in URNs** — it's not publicly resolvable or cryptographically
verifiable (breaks trust), it collides across developers when catalogs merge, and it's a
transient deployment detail (the URN is the permanent contract). For purely local work, use the
RFC 2606/6761 reserved placeholders:
- `urn:air:agent.localhost:<ns>:<name>` — recommended for local sandboxes (reserved TLD maps to
  loopback natively, no `/etc/hosts` edits).
- `urn:air:example.com:<ns>:<name>` — reserved for documentation/static examples.

> **Avoid `.dev` / `.internal` placeholders.** `.dev` is a live Google gTLD; inventing TLDs
> violates RFC 2606/6761 (ADR-0003). The key separation: **URN = stable identity ("noun"),
> `url`/`data` = mutable physical location.** Enterprises keep the *same* URN across local,
> staging, and prod, changing only the `url` — so downstream orchestration never has to be
> rewritten.

## Validate before publishing

```bash
# JSON Schema (Draft 2020-12)
npx ajv-cli validate -s spec/schemas/ai-catalog.schema.json -d path/to/ai-catalog.json

# Repo conformance CLI (zero-dependency Python) — local file or live URL
./conformance/bin/conformance-test manifest path/to/ai-catalog.json
./conformance/bin/conformance-test manifest https://example.com/.well-known/ai-catalog.json
```
The conformance checker validates JSON Schema **and** semantic rules: URN format, the
value-or-reference exclusion, and `representativeQueries` sizing (2–5).
