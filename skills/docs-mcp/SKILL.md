---
name: docs-mcp
description: Build and ship a hosted documentation MCP server so AI coding clients can search and read a company's docs over Streamable HTTP. Use when someone asks for an MCP server for their documentation, a docs MCP, an agent-readable docs endpoint, or wants Cursor, Claude Code, VS Code, or Codex to answer from their current docs instead of guessing.
license: MIT
compatibility: Requires an existing documentation source (Markdown, MDX, or a rendered site with a search index), Node 20+ or Python 3.11+, and a host that serves an HTTPS endpoint.
---

# Docs MCP

A docs MCP is the smallest useful MCP server: two read-only tools over the
documentation a company already writes. It is not a chatbot and not a retrieval
service. The agent does the reasoning; the server returns pages and excerpts.

Build it in this order: inventory the docs, fix the tool contract, write the
handler, deploy beside the docs site, verify with a real MCP client. Do not start
from a framework template; start from where the docs already live.

## 1. Inventory the docs before writing code

Answer these four questions with file paths, not guesses:

1. **What is canonical?** The Markdown or MDX files, or the rendered HTML? Use the
   Markdown source. HTML scraping loses structure and the first heading of every
   page.
2. **What is the permalink scheme?** The exact path a reader sees, for example
   `/docs/get-started` or `/docs/api/router`. `get_doc` must accept exactly
   these paths, because the agent will copy them out of `search_docs` results and
   link them back to the user.
3. **Is there a search index already?** A docs site usually has one (Fumadocs
   uses Orama, Docusaurus uses Algolia, Mintlify and GitBook expose their own).
   Reuse it. A second index built for MCP drifts from the one readers use.
4. **Is there a markdown-for-LLM renderer?** If the site can already emit clean
   Markdown per page (many can), `get_doc` is a wrapper around it, not a
   renderer you write.

If the docs are scattered across a wiki and a marketing site, stop and choose one
source before building. Two sources means the tool contract needs to explain
which one answered, and agents handle that badly.

## 2. Freeze the tool contract

Two tools, no more. Every extra tool splits the agent's choice and measurably
lowers tool-selection quality.

### search_docs

| Field | Type | Notes |
|---|---|---|
| `query` | string, required | The search string, passed to the site's index |
| `limit` | number, optional | Default 5, cap it |

Description, verbatim pattern: "Search <product> documentation. Returns matching
pages with titles, URLs, and content excerpts. Use this to find relevant docs
before reading a specific page."

Return one text block per result: the title, the absolute URL path, and the
excerpt. Join results with a visible separator such as `---` so the model can
tell where one page ends.

### get_doc

| Field | Type | Notes |
|---|---|---|
| `path` | string, required | A docs path, for example `/docs/quickstart` |

Description, verbatim pattern: "Retrieve the full content of a specific
<product> documentation page. Pass the URL path (for example `/docs/quickstart`).
Returns markdown."

Return the full page as Markdown. When the path does not exist, throw an error
that names the path and suggests calling `search_docs` first; an empty result
teaches the agent nothing.

Both tools are read-only. There is no write tool, no telemetry, no authentication
for public docs, and no user data. Say so in the README, because that is the
reason a team can approve the server.

## 3. Write the handler

The server is one HTTP route that speaks Streamable HTTP at a fixed path, plus an
optional metadata route at the domain root.

```
mcp.<domain>/        -> { name, version, mcp_endpoint }   (humans only)
mcp.<domain>/mcp     -> MCP protocol handler               (clients)
mcp.<domain>/*       -> 404
```

Rules that make it safe to run unattended:

- **Stateless handler.** Each request is independent, so serverless and
  horizontal scaling work without sticky sessions.
- **Host and Origin validation.** Accept only your own domains. When no Origin
  header is present, allow the request: server-to-server CLI clients legitimately
  omit it.
- **No session memory.** Never store a conversation between calls.
- **One process, no caches you cannot invalidate.** Read pages from the same
  source the site builds from, so a docs commit updates the MCP server on the
  next deploy with no second pipeline.

A TypeScript skeleton using the official SDK, a Python alternative, and the
middleware rewrite are in
[references/implementation.md](references/implementation.md).

## 4. Deploy beside the docs

Serve the endpoint on its own hostname (`mcp.company.com`) from the same
deployment as the docs site. That gives you TLS, the same release process, and
the same content source, with no second service to page.

Do not put the endpoint behind the marketing site's bot protection, and do not
require an API key for public documentation. If the docs are private, the server
needs real auth, and that is a different design: state it explicitly rather than
shipping an open endpoint.

## 5. Verify with a real client

```bash
npx @modelcontextprotocol/inspector
```

Then check, in this order:

1. `initialize` succeeds over HTTPS with no credentials.
2. `tools/list` returns exactly two tools with the descriptions above.
3. `search_docs` for a term you know exists returns a path.
4. `get_doc` on that path returns markdown, and the path in the result is the
   same string a browser would use.
5. `get_doc` on a nonsense path returns an actionable error.
6. A tools call with a missing required argument fails validation cleanly.

Also fetch the endpoint from a machine that is not yours. Host allowlists are
the most common production-only failure.

## 6. Failure modes and their fixes

| Symptom | Cause | Fix |
|---|---|---|
| Agent reads stale pages | Snapshot index built at release time | Render from the docs source at request time |
| Agent links 404 URLs | Tool returns internal slugs instead of public paths | Return the permalink the site serves |
| Agent calls `get_doc` with a page title | Description does not show the path shape | Add a concrete example path to the description |
| Tool selection is erratic | Three or more tools | Merge or delete until there are two |
| Server works locally, not in production | Host allowlist missing the deployed hostname | Validate against the exact production host and test from outside |
| Tool descriptions score poorly | They describe the input, not the outcome | State what it does, what it returns, and when to use it |

## 7. Hand off to distribution

A docs MCP is a hosted endpoint, so it is a Glama **connector**, not a server
listing, and the official registry name is namespaced by the company domain.
Use the `mcp-listing` skill, and publish the registry manifest before submitting
anything else: Glama creates the connector listing from the registry entry.

Ship the docs server first, but treat it as half the job. The other half is the
local project server, covered in `project-mcp`, which is what makes an agent
useful inside a repository rather than only in prose.
