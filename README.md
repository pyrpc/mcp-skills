# mcp-skills

Agent skills for building MCP servers that people can actually use.

These are the procedures behind pyRPC's two shipped MCP servers, written so any
team can apply them to its own product:

- a **hosted documentation server** that lets an AI client search and read a
  company's docs at `mcp.<domain>/mcp`, over Streamable HTTP, with no install;
- a **local project server** that launches over stdio inside a repository, reads
  the live API surface, validates hypothetical calls without executing them, and
  regenerates client types as a dry run by default;
- the **distribution playbook** that takes either server from "works on my
  machine" to the official MCP Registry, Glama, and the awesome lists.

## Install

```bash
# all three skills
npx skills add pyrpc/mcp-skills

# one skill
npx skills add pyrpc/mcp-skills --skill docs-mcp

# see what a repository contains without installing
npx skills add pyrpc/mcp-skills --list
```

The CLI copies each skill into `.agents/skills/` in the current project and
symlinks it into the agent folders it knows (`.claude/skills/`, and dozens of
others), so one install covers Claude Code, Cursor, Codex, Gemini CLI, and any
other client that reads the open Agent Skills format.

## What is inside

| Skill | Produces | Use when |
|---|---|---|
| [`docs-mcp`](skills/docs-mcp/SKILL.md) | A hosted docs MCP server with exactly two tools, `search_docs` and `get_doc` | Someone asks for an MCP server for their documentation, an agent-readable docs endpoint, or wants their AI client to answer from current docs |
| [`project-mcp`](skills/project-mcp/SKILL.md) | A local stdio server exposing `introspect_project`, `check_call`, and dry-run `run_codegen` | A product has a registry, schema, or type surface that agents guess at and get wrong |
| [`mcp-listing`](skills/mcp-listing/SKILL.md) | A published registry manifest, verified Glama listing, backlinks, and list entries | A server works and nobody can find it |

Each skill is a `SKILL.md` with YAML frontmatter plus a `references/` directory.
The body is the decision procedure; the references hold the copy-paste
implementation and the exact commands.

```
skills/
  docs-mcp/
    SKILL.md
    references/implementation.md
  project-mcp/
    SKILL.md
    references/tool-contract.md
  mcp-listing/
    SKILL.md
    references/publishing.md
```

## Where the content comes from

Every rule here was paid for:

- `docs-mcp` encodes `docs/app/api/mcp/route.ts` from the pyRPC site: two tools
  over the docs site's own search index, rendered markdown from the same source
  that builds the pages, stateless handler, host and origin validation.
- `project-mcp` encodes `packages/pyrpc-core/src/pyrpc_core/mcp_server.py`: no
  execution tool at all, validation shared with the runtime so the two cannot
  drift, stdout reserved for protocol frames, the SDK behind an optional extra.
- `mcp-listing` encodes the listing work: the DNS proof for an organization
  namespace, the badge title check that actually proves a Glama listing exists,
  the organization claim file, and the backlink ordering that decides whether a
  list PR merges this week or sits for a month.

The pyRPC servers themselves are the reference implementations. The skills are
deliberately framework-neutral: the same contract holds for a Next.js docs site,
a Docusaurus site, a FastAPI service, or a Go binary.

## Verify a skill before you trust it

```bash
# the format is valid and discoverable
npx skills add pyrpc/mcp-skills --list

# the server you built actually speaks MCP
npx @modelcontextprotocol/inspector
```

Point the inspector at the stdio command or the HTTPS URL, then confirm that
`tools/list` returns exactly the tools the skill names, that every tool
description states what it does, what it returns, and when to use it, and that
the error path returns a message an agent can act on.

## License

MIT. See [LICENSE](LICENSE).

Built and maintained by [pyRPC](https://pyrpc.com). The two servers these skills
describe are documented at
[pyrpc.com/docs/ai-resources/mcp](https://www.pyrpc.com/docs/ai-resources/mcp).
