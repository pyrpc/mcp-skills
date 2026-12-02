---
name: project-mcp
description: Build a local stdio MCP server that gives coding agents ground truth about a project's own API surface. It introspects the live registry, validates hypothetical calls without executing them, and regenerates client code as a dry run. Use when agents guess at a schema, call a procedure with the wrong arguments, or hand-edit generated types, and when someone asks for a project MCP, a local MCP server, or agent tooling that reads their code.
license: MIT
compatibility: Requires a runtime that can import the project (Python 3.11+, Node 20+, or any language with an MCP SDK), a registry or schema source, and no network access at runtime.
---

# Project MCP

A docs MCP explains the product. A project MCP explains one repository. It runs
as a stdio subprocess inside the project, imports the same code the server runs,
and answers from the live registry instead of a generated snapshot.

The design rule that decides everything else: **there is no execution tool.**
An agent can inspect, validate, and regenerate. It cannot run a procedure. Every
side effect in the product stays behind the product's own interface.

## 1. Choose the ground truth

| Source | Use it when | Do not use it when |
|---|---|---|
| The live registry (decorators, route table, schema objects already in memory) | The app can be imported in a subprocess | Import triggers migrations, paid calls, or a network bind |
| A committed schema artifact | Import is unsafe | It can be stale relative to the code |
| Static parsing | Nothing else is possible | Ever, if the runtime is available |

Import the shallowest module that registers everything, usually the same entry
point the dev server uses, for example `app.main:app` or `src/server.ts`. If
registration is spread across modules that only get imported by a URL conf, name
that module explicitly in configuration; do not infer it.

If importing has side effects, gate them in the application (an environment
check is normal) rather than parsing the code, because parsing will be wrong the
first time a decorator is nested or aliased.

## 2. Exactly three tools

More tools means worse selection. Three is enough for the loop an agent actually
runs: understand, check, regenerate.

### introspect_project

No arguments, or optional filters (`query`, `kind`). Returns:

- framework, entry point, types module, and configured clients;
- every procedure with its name, kind (query or mutation), parameters with
  types, requiredness, defaults and docstrings;
- full input and output JSON Schemas, from the same schema source codegen uses.

Agents read this once at the start of a task. Keep it complete; truncation makes
them guess, which is the problem you are solving.

### check_call

Arguments: `procedure` (string) and `arguments` (object). Returns either
`{ valid: true, bound: ... }` or a structured error per parameter: the parameter
name, the received value, the expected type, and the reason. It must never
execute the procedure.

The implementation detail that matters: extract bind-and-validate from the
runtime's own request path into one function that both paths call. A second
validator written for MCP will disagree with the server within one release.

### run_codegen

Arguments: optional `dry_run` (default `true`), optional `client` filter.
Returns, per target, one of `up to date`, `would update`, `would create`, plus
the list of files that would change. When `dry_run` is false it writes only the
generated files; it does not touch tsconfig, bundler config, or lockfiles.

Dry run first is not a detail. It is what makes the tool safe to call
speculatively and cheap to trust.

Declare annotations honestly:

```json
{
  "readOnlyHint": false,
  "destructiveHint": false,
  "idempotentHint": true,
  "openWorldHint": false
}
```

`introspect_project` and `check_call` are `readOnlyHint: true` and
`openWorldHint: false`.

## 3. Reserve stdout for the protocol

stdio MCP means stdout is the wire. One `print` or `console.log` corrupts the
session, and the failure looks like a client bug.

- Disable the app's own logging startup banner before serving.
- Send every diagnostic to stderr through the logging system, never stdout.
- Add a test that reads every stdout line from a real subprocess and parses it as
  JSON-RPC. Anything else fails the test.
- Keep the process single-purpose: no background workers, no open browser, no
  update checks.

## 4. Package it so production pays nothing

The MCP SDK is not free: it pulls transport, crypto, and telemetry packages. If
the product is a library that users install in production, ship the server as an
optional extra and keep the base install lean.

```bash
# Python
uv add "your-package[mcp]"

# npm
npx your-cli mcp
```

When the extra is missing, detect it and print the exact install command on
stderr, then exit nonzero. Do not degrade into a half-working server, and do not
make the import eager in the CLI's hot path.

## 5. Verify

Four tests cover the design:

1. **Contract test.** An in-memory MCP client connects, calls `tools/list`, and
   asserts exactly three tools with non-empty descriptions.
2. **Purity test.** Register a procedure that writes a sentinel file, call
   `check_call` with valid arguments, and assert the file does not exist. This is
   the test that proves the security claim.
3. **Wire test.** Launch the real subprocess, speak JSON-RPC to it, and assert
   every stdout line parses. This catches stray prints.
4. **Immutability test.** Call `run_codegen` with defaults and assert the working
   tree is unchanged, then with `dry_run: false` and assert only generated files
   changed.

Run one manual check with a real client:

```bash
npx @modelcontextprotocol/inspector <your stdio command>
```

## 6. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Client hangs after first call | A stray stdout write | Route logs to stderr; add the wire test |
| `check_call` accepts what the server rejects | Second validator | Share one bind-and-validate function |
| Tool returns stale procedures | Static or cached schema | Import the live registry per process |
| Agent edits `__pyrpc.ts` or equivalent by hand | Codegen tool missing or unclear | Provide dry-run-first `run_codegen` and say so in the description |
| Production installs got heavier | SDK in base dependencies | Move it to an optional extra |
| Import runs migrations during introspection | Entry point does too much | Gate side effects by environment, or configure a safer module |

## 7. Hand off to distribution

A local server is a Glama **server** listing, named `owner/repo`, and it needs
the score badge plus a backlink from the project README. Use the `mcp-listing`
skill. Do not reuse the docs connector badge for the local server; they point at
different listings.

The full tool schemas, error shapes, and a Python skeleton are in
[references/tool-contract.md](references/tool-contract.md).
