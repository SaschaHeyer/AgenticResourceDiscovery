# ARD Glossary & FAQ

## Glossary

- **Agentic resource** — any external capability an AI client can call to perform a task: an
  agent, MCP server, Skill, API, workflow, AI Catalog entry, or similar.
- **AI client** — an orchestrator, agent, or harness (chatbot, IDE assistant, automation) that
  discovers agentic resources through ARD.
- **ARD (Agentic Resource Discovery)** — the open protocol: how resources describe themselves,
  how clients ask for them, and how discovery services answer.
- **AI Catalog** — the base, artifact-agnostic manifest standard ARD builds on; publishers host
  an `ai-catalog.json` describing their resources.
- **Capability manifest** — another term for the `ai-catalog.json` file.
- **Catalog entry** — a single resource description within a manifest: identifier, type, location
  (`url` or inline `data`), and optional metadata.
- **Discovery service / Registry / Agent Registry** — a service that indexes resources and answers
  search queries (`POST /search`) via the standard REST interface.
- **Agent Finder** — a specific discovery-service product built on ARD
  ([github.com/agentfinder](https://github.com/agentfinder)); exemplifies the spec, isn't the spec.
- **Publisher** — whoever hosts an `ai-catalog.json`, typically at
  `https://<domain>/.well-known/ai-catalog.json`.
- **Well-known URI** — the conventional manifest location, `https://<domain>/.well-known/ai-catalog.json`.
- **Media type** — the IANA media type in an entry's `type` field, identifying what an artifact is.
- **URN identifier** — a domain-anchored logical ID, `urn:air:<publisher>:<namespace>:<agent-name>`,
  anchoring identity in DNS. *(The glossary on the docs site still shows `urn:ai:`; the normative
  form is `urn:air:` — ADR-0009.)*
- **Representative queries** — sample NL queries (`representativeQueries`, 2–5 per entry) registries
  use to build semantic search ranking.
- **Relevance score** — the `score` (0–100) on a search result: a semantic relevance ranking, **not**
  a trust or safety metric.
- **Trust manifest** — optional verifiable identity/trust metadata on an entry (`trustManifest`):
  a cryptographic `identity`, `attestations`, `provenance`, and a detached signature.
- **Attestation** — a verifiable claim attached to a `trustManifest` (e.g. SOC2, HIPAA) that
  registries can verify.
- **Referral** — an entry in a search response pointing to another discovery service the client may
  query itself.
- **Federation** — how discovery services collaborate: results can merge upstream data, return
  referrals, or neither (`auto` / `referrals` / `none`).
- **MCP, A2A, Skills** — examples of the execution mechanisms / resource types ARD wraps; each has
  its own invocation mechanism.

## FAQ

**Is ARD only for run-time, open-ended discovery?**
No. ARD doesn't dictate *when* discovery happens or *what* it searches over. It can run at build
time (devs choosing tools) or runtime (agents finding capabilities mid-task), over a curated/closed
corpus (enterprise-approved tools) or the open web. Most enterprises will restrict searches to
governed sets; ARD supports both equally.

**How does discovery reduce context-window usage?**
Traditional tool use places every schema into the system prompt. ARD moves selection to a dedicated
service: the orchestrator sends a NL query and gets back only the top few relevant schemas to inject
— shrinking context from thousands of candidates to a handful.

**Do I need to register on a central directory?**
No. Publishers keep full sovereignty: host `ai-catalog.json` at
`yourdomain.com/.well-known/ai-catalog.json` and compliant services find and index it without
permission or central registration.

**Where does trust come from in ARD?**
*"From the curation of the registry, not from the protocol."* ARD lets publishers assert verifiable
identity/provenance and lets clients verify them. The trust decision lives with the curating
registry and the verifying client — never the spec itself.

**What trust signals can ARD communicate?**
Domain-anchored identity (URNs rooted in DNS); verified publishers (`did:web`, SPIFFE); signed
metadata (detached JWS confirming records are unaltered); provenance (lineage); attestations
(links to SOC2 / HIPAA / GDPR artifacts). The protocol communicates claims; registries and clients
verify them.

**How does ARD relate to the Agent Name Service (ANS)?**
Complementary. ARD = task-based discovery across resource types; ANS = secure naming + PKI-verified
identity. ARD entries can reference ANS identities in their trust manifest. *"Find the resource with
ARD, and trust the name behind it with ANS."*

**What makes a registry trustworthy?**
A registry is *"a trust boundary defined by its curation policy."* It decides what to index, whom to
verify, and what to refuse. Enterprise registries serve only approved internal resources; vendor
registries expose specific ecosystems. Clients choose which registries to query, and registries can
compose answers.

**Does ARD verify that a tool or agent is safe?**
No. ARD does not compute safety. It lets publishers communicate verifiable identity, demonstrate
verified-publisher status, provide signed metadata, and declare provenance. Safety determinations
belong to curated registries and to clients verifying signals before invocation.

**Could ARD make it easier for agents to discover malicious tools?**
Permissiveness depends on the registry consulted — curated/enterprise registries return only vetted
resources, blocking injected entries. ARD also resists impersonation via domain-anchored identity
(manifests must match the claimed domain), signed metadata, and provenance — raising security over
today's ad-hoc tool wiring.

**How can I give feedback?**
Open an issue on GitHub (`github.com/ards-project/docs/issues` for docs; the `ard-spec` issue tracker
for the spec).
