# Publishing an MCP server

Copy-paste commands and the pitfalls that cost time.

## server.json

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "com.acme/acme-docs",
  "title": "Acme Docs",
  "description": "Search and read the Acme documentation.",
  "version": "1.0.0",
  "websiteUrl": "https://acme.com/docs",
  "repository": {
    "url": "https://github.com/acme/acme",
    "source": "github"
  },
  "remotes": [
    {
      "type": "streamable-http",
      "url": "https://mcp.acme.com/mcp"
    }
  ]
}
```

For a local server, replace `remotes` with a `packages` entry that names the
registry and the install or run command. The description is length-limited; if
validation rejects it, shorten before changing anything else.

## Key pair and DNS proof

```bash
# one time: generate the key, keep it out of the repository
openssl genpkey -algorithm Ed25519 -out key.pem
chmod 600 key.pem

# one time: the TXT record value
openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64
# pyrpc.com. IN TXT "v=MCPv1; k=ed25519; p=<base64 output>"
```

Publish that TXT record at the domain apex (`@`), then confirm it from two public
resolvers. A stale cached answer makes login fail with no useful message.

```bash
# one time: authenticate with the DNS method
mcp-publisher login dns --domain acme.com \
  --private-key "$(openssl pkey -in key.pem -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"

# every release
mcp-publisher validate
mcp-publisher publish
```

`mcp-publisher` installs as a release binary. Put its directory on `PATH`.

## Verification

```bash
# registry
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=com.acme/acme-docs"

# Glama server listing: the title, not the status
curl -s https://glama.ai/mcp/servers/<owner>/<repo>/badges/score.svg \
  | grep -o '<title>[^<]*</title>'

# Glama connector listing
curl -s https://glama.ai/mcp/connectors/<namespace>/<name>/badges/score.svg \
  | grep -o '<title>[^<]*</title>'

# page exists
curl -s -o /dev/null -w '%{http_code}\n' https://glama.ai/mcp/servers/<owner>/<repo>

# backlink live on main
curl -s https://raw.githubusercontent.com/<owner>/<repo>/main/README.md \
  | grep -c 'glama.ai/mcp/servers/<owner>/<repo>'

# pull request state and labels
gh pr view <n> --repo <owner>/<repo> \
  --json state,mergeable,labels \
  -q '".\(.state) \(.mergeable) labels=\([.labels[].name]|join(","))"'

# checks
gh pr checks <n> --repo <owner>/<repo>
```

## Entry formats

Remote list, hosted endpoint:

```markdown
- [Acme Docs](https://acme.com/docs) `https://mcp.acme.com/mcp`
  [![Acme Docs MCP connector](https://glama.ai/mcp/connectors/com.acme/acme-docs/badges/score.svg)](https://glama.ai/mcp/connectors/com.acme/acme-docs)
  🔓 - Search and read the Acme documentation with two read-only tools.
```

Local list, repository:

```markdown
- [acme/acme](https://github.com/acme/acme) [![acme/acme MCP server](https://glama.ai/mcp/servers/acme/acme/badges/score.svg)](https://glama.ai/mcp/servers/acme/acme) 🐍 🏠 - Introspect the Acme registry and validate calls against the live schema.
```

Marker emojis, name formats, and allowed links are enforced by each list's CI.
Read the bot comment for the exact expected value.

## Eleven pitfalls

1. Verifying a badge by status code. The URL is 200 before the listing exists.
2. Assuming approval indexes the server. Approval queues checks; listing is separate.
3. Signing in to Glama from a browser profile that is signed out of GitHub.
4. Looking for a Glama write API. There is none; submissions are UI work.
5. Opening the list PR before the backlink merges.
6. Branching a list PR from your fork's `main` instead of `upstream/main`.
7. Using the connector badge in the local list, or the server badge in the remote list.
8. Forgetting that registry versions are immutable.
9. Ignoring DNS caching when registry login fails.
10. Committing the registry private key.
11. Force pushing a PR branch after someone merged `main` into it; rebase and push instead.
