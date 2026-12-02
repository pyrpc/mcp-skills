---
name: mcp-listing
description: Get an MCP server found by publishing the official registry manifest, creating and claiming Glama listings, landing backlinks, and opening awesome-list entries in the order that avoids rejections. Use when an MCP server works but nobody can find it, when asked to list or distribute an MCP server, or when a directory PR is waiting on a backlink or a badge.
license: MIT
compatibility: Requires a public repository, a terminal with curl and git, a GitHub account with permission to open pull requests, and a domain whose DNS you control if the registry name must be namespaced.
---

# MCP listing

Distribution is a sequence, not a marketing task. Registry first, because it is
the machine-readable source of truth and directories read it. Listing second,
because directories are where people and agents look. Backlinks third, because
the lists verify them. List entries last, because every earlier step is a
prerequisite. Run it out of order and you get a mergeable pull request that sits
for a month.

## 1. Know which artifact you are listing

| Kind | What it is | Where it lives |
|---|---|---|
| Registry | Canonical machine-readable record of a server or a remote endpoint | `registry.modelcontextprotocol.io`, built from `server.json` |
| Glama connector | A listing for a hosted URL, created from the registry entry | `glama.ai/mcp/connectors/<namespace>/<name>` |
| Glama server | A listing for a repository you install and run, created by submission and crawl | `glama.ai/mcp/servers/<owner>/<repo>` |
| Awesome lists | Human-curated entry lists with their own CI and backlink rules | `punkpeye/awesome-remote-mcp-servers`, `punkpeye/awesome-mcp-servers` |

A project that ships both a hosted endpoint and a local server needs both kinds
of Glama listing, and each list entry must use the matching badge.

## 2. The registry, and the namespace proof

Add `server.json` at the repository root. Minimum useful fields: `name`,
`description`, `version`, `repository.url`, `repository.source`, and one
`remotes` or `packages` entry. Keep the description short; long ones are
rejected.

Names are namespaced by domain or by GitHub owner. `com.acme/thing` belongs to
whoever proves control of `acme.com`. For a personal repository, `mcp-publisher
login github` is enough. For an organization or a custom domain, use DNS:

1. Generate an Ed25519 key pair, keep it at mode 600, outside the repository.
2. Publish a TXT record at the domain apex:
   `v=MCPv1; k=ed25519; p=<base64 raw public key>`.
3. `mcp-publisher login dns --domain <domain> --private-key <hex key>`.
4. `mcp-publisher validate` then `mcp-publisher publish`.

Two rules that are not negotiable: a published version is immutable, so every
release bumps `version` and publishes again; and the private key never enters the
repository or a chat message.

Verify by querying the registry API for the name and checking the version and
remote URL come back. Do this before Glama: publishing the registry entry is what
makes Glama create the connector listing for a hosted endpoint.

## 3. Glama

For a hosted endpoint, wait. The connector listing appears from the registry
entry with no form.

For a repository you run, submit manually:

1. Signed in, open `glama.ai/mcp/servers`, choose **Add Server**.
2. Choose **Runs from source**.
3. Fill in name, a one-sentence description, and the repository URL.
4. Wait for the approval email, then wait again. Approval queues checks; the
   listing goes live separately. Glama may ask for a Dockerfile so its checks can
   start the server and call `initialize` and `tools/list`.

There is no write API: the directory API is read-only plus usage telemetry, and
the submission form requires a signed-in GitHub session. This step is a human
clicking.

**Verify a listing by the badge title, never by status code.** The badge URL
returns HTTP 200 before the listing exists.

```bash
curl -s https://glama.ai/mcp/servers/<owner>/<repo>/badges/score.svg \
  | grep -o '<title>[^<]*</title>'
```

Before listing it says the server is not listed. After listing it says
`<name> on Glama`.

### Claiming an organization listing

Clicking **Claim** after GitHub sign-in works for a repository under a personal
account. For an organization, add `glama.json` at the repository root:

```json
{
  "$schema": "glama.ai/mcp/schemas/server.json",
  "maintainers": ["github-username"]
}
```

Keep it minimal: `maintainers` is the only required property, and the username
casing must match GitHub exactly. Merging the file is half the step; run the
claim flow again afterwards so Glama re-reads it. Claiming unlocks editing the
listing name and description, setting the Docker image, usage reports, and review
notifications.

## 4. Backlinks before list entries

A backlink is a real link from a page you control to the listing, and each list
decides where it may live.

- The remote list accepts hosted endpoints only, and merges only when the
  author's **website** links the Glama connector. A README does not count.
- The local list accepts repositories, and requires the Glama score badge plus a
  backlink from the project README.

Merge the backlink change first. The lists check it before a human merges the
entry. Existing PRs can be repaired by editing the description to cite the merged
commit and the exact anchor, which also re-runs the checks without a new commit.

## 5. The list entries

Both lists use a fixed three-line entry: a link to the repository or docs page,
the correct Glama badge, then marker emojis and one sentence ending in a period.

- Alphabetical by `owner/repo` inside the category.
- Primary link must be a `github.com` URL for the local list.
- The name must be the full `owner/repo` string.
- At least one permitted marker emoji.
- Badge must point at the listing that matches the kind: connector for the remote
  list, server for the local list.

Fork, branch from **upstream main** (not the fork's main), add one line, push, and
open the PR with the listing URL and the backlink URL in the description. Read
the bot comment when a label is unexpected: `has-glama`, `has-emoji`,
`valid-name` mean the automated part passed and a human still verifies the
backlink.

## 6. Verify everything

```bash
# is the Glama server listing real? read the SVG title
curl -s https://glama.ai/mcp/servers/<owner>/<repo>/badges/score.svg \
  | grep -o '<title>[^<]*</title>'

# is the backlink live on main?
curl -s https://raw.githubusercontent.com/<owner>/<repo>/main/README.md \
  | grep -c 'glama.ai/mcp/servers/<owner>/<repo>'

# is the PR mergeable, and what do its labels say?
gh pr view <n> --repo <owner>/<repo> \
  --json state,mergeable,labels \
  -q '".\(.state) \(.mergeable) labels=\([.labels[].name]|join(","))"'

# did the manifest publish reach the registry?
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=<name>"
```

Rules for reading results: a 200 on a badge or a page does not mean listed; only
the badge title does. `pending` is pending, never passing. A PR is not merged
because it is mergeable.

The exact commands, a complete `server.json`, and the eleven pitfalls are in
[references/publishing.md](references/publishing.md).
