# Building ARD Clients & Connecting Chatbots

Two audiences: developers **building an ARD client** (the discovery → verify → connect flow),
and users **connecting a chatbot** (Claude / Gemini) to an existing Agent Finder.

> Code samples on the docs site still use the old `urn:ai:` / `application/mcp-server+json`
> forms; use the current `urn:air:` / `application/mcp-server-card+json` forms (see
> specification.md §7). The connector endpoints below are quoted as published.

---

## Part A — Building an ARD client (6-step flow)

1. **Configure trusted discovery endpoints.** Keep an operator-controlled list of registries
   (public / vendor / internal) rather than hardcoding resource locations.

2. **Send a search request** — `POST /search`:
   ```json
   {
     "query": {
       "text": "natural language task description",
       "filter": { "type": ["application/mcp-server-card+json"] }
     },
     "federation": "referrals",
     "pageSize": 3
   }
   ```
   `query.text` required; `query.filter` optional structured constraints; `federation` =
   `auto`/`referrals`/`none`; `pageSize`/`pageToken` for paging (default 10, max 100).

3. **Parse results.** `results[]` carry `score` (0–100 **relevance only**, not trust/safety) and
   `source`; `referrals[]` point to other registries you may query yourself.

4. **Verify trust yourself** (the protocol carries evidence; the client decides):
   - Extract the domain from the URN (`urn:air:acme.com:…` → `acme.com`).
   - Fetch the trust manifest; confirm `trustManifest.identity` (SPIFFE / `did:web` / HTTPS)
     binds to that domain.
   - Check `attestations` for the compliance you require (SOC2, HIPAA, GDPR).
   - Validate the detached JWS `signature` over the trust manifest (tamper check).

5. **Federate (optional).** With `federation: "referrals"`, reissue the same query to referred
   registries you trust and merge results yourself — you control the topology.

6. **Connect via the resource's native protocol** (discovery ends here):
   - `application/mcp-server-card+json` → fetch artifact (or read inline `data`), speak MCP/JSON-RPC.
   - `application/a2a-agent-card+json` → load the agent card, use A2A.
   - `application/ai-skill` → install/load the Skill.
   - traditional API → call per its OpenAPI/REST docs.

   Load **only the selected resource's schema** into the model context — this is the core
   efficiency win.

**Minimal client one-liner:**
```bash
curl -s https://your-discovery-service/search \
  -H 'content-type: application/json' \
  -d '{"query":{"text":"summarize a PDF"},"pageSize":3}' \
  | jq '.results[] | {displayName, type, url, score}'
```

(For full request/response/filter semantics, see specification.md §10–§11.)

---

## Part B — Connecting Claude

### Option A — Skill (Claude Code)
Recommended via the plugin marketplace:
```
/plugin marketplace add ards-project/connectors
/plugin install agentfinder@ard-connectors
```
Manual install:
```
cp -r connectors/skills/agentfinder ~/.claude/skills/
```
**Usage:** ask naturally — *"Find me an MCP server for querying Postgres"* or *"What skills are
available for making PowerPoint decks?"* On first use Claude shows a menu of Agent Finders
(GitHub Agent Finder, Hugging Face Discover, or your own) and saves the choice to
`~/.agentfinder/finders.json`. Say *"switch agent finder"* to change. Claude lists numbered
results and **never auto-installs**.

### Option B — Remote MCP connector (claude.ai / Desktop / mobile)
1. Settings → Connectors → Add custom connector.
2. Name it "Agent Finder".
3. Paste the remote MCP URL, e.g. `https://agentfinder.github.com/api/v1/mcp`.
4. Complete OAuth if prompted.

Legacy Claude Desktop (`claude_desktop_config.json`) without native remote support:
```json
{
  "mcpServers": {
    "agent-finder": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://agentfinder.github.com/api/v1/mcp"]
    }
  }
}
```

---

## Part C — Connecting Gemini

The consumer Gemini app can't call MCP itself — use a **Gem** paired with Gemini CLI or the API.

### Option A — Gem
1. Create a new Gem in the Gemini UI, name it `agentfinder`.
2. Paste instructions from the connectors repo at `skills/gemini/`.
3. The Gem shows a finder menu, remembers the selection, presents ranked results, and avoids
   auto-installing. Pair it with Gemini CLI or API for actual execution.

**Usage:** *"Find me a tool that summarizes long PDFs."*

### Option B — Remote MCP connector (Gemini CLI)
Add to Gemini CLI `settings.json`:
```json
{
  "mcpServers": {
    "agent-finder": { "httpUrl": "https://agentfinder.github.com/api/v1/mcp" }
  }
}
```
Use `httpUrl` for HTTP-streamable servers, `url` for SSE, or `command`/`args` for local stdio.
Restart the CLI to activate the `search` tool.

---

## Connector endpoints (any compliant ARD service works the same way)

- **GitHub Agent Finder:** base `https://agentfinder.github.com/api/v1`; MCP `…/api/v1/mcp`.
- **Hugging Face Discover:** search `https://huggingface-hf-discover.hf.space/search`;
  MCP `https://huggingface-hf-discover.hf.space/mcp`.

(More implementation detail in `ecosystem.md`.)
