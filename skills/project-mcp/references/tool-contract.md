# Project MCP tool contract

Exact shapes for the three tools, plus a Python skeleton.

## Tool list

`tools/list` returns exactly these three, in this order.

### 1. introspect_project

```json
{
  "name": "introspect_project",
  "title": "Introspect the project",
  "description": "Return the framework, entry point, types module, configured clients, and every registered procedure with kind, parameters, types, defaults, docstrings, and full input and output JSON Schemas. Use this before writing a call or editing client code.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": { "type": "string", "description": "Optional substring filter on procedure names" },
      "kind": { "type": "string", "enum": ["query", "mutation"], "description": "Optional filter by procedure kind" }
    }
  },
  "annotations": { "readOnlyHint": true, "openWorldHint": false }
}
```

Response (trimmed):

```json
{
  "framework": "fastapi",
  "entrypoint": "app.main:app",
  "types_module": "app.views",
  "clients": [{ "framework": "next", "root": "web" }],
  "procedures": [
    {
      "name": "users.get",
      "kind": "query",
      "parameters": [
        { "name": "user_id", "type": "int", "required": true, "default": null }
      ],
      "docstring": "Fetch one user by id.",
      "input_schema": { "type": "object", "properties": { "user_id": { "type": "integer" } }, "required": ["user_id"] },
      "output_schema": { "type": "object", "properties": { "id": { "type": "integer" }, "email": { "type": "string" } } }
    }
  ]
}
```

### 2. check_call

```json
{
  "name": "check_call",
  "title": "Validate a procedure call",
  "description": "Validate arguments for a procedure against the live schema without executing it. Returns either valid with the bound arguments, or one structured error per failing parameter. Use this before asking a user to run a call.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "procedure": { "type": "string", "description": "Procedure name, for example users.get" },
      "arguments": { "type": "object", "description": "Candidate arguments as JSON" }
    },
    "required": ["procedure", "arguments"]
  },
  "annotations": { "readOnlyHint": true, "openWorldHint": false }
}
```

Success:

```json
{ "valid": true, "bound": { "user_id": 42 } }
```

Failure, one entry per parameter, never a traceback:

```json
{
  "valid": false,
  "errors": [
    {
      "parameter": "user_id",
      "received": "\"42\"",
      "expected": "integer",
      "reason": "String is not coerced to int for this validator."
    }
  ]
}
```

Unknown procedure:

```json
{
  "valid": false,
  "errors": [{ "parameter": null, "received": "users.gett", "expected": "a registered procedure", "reason": "No procedure named users.gett. Call introspect_project for the list." }]
}
```

### 3. run_codegen

```json
{
  "name": "run_codegen",
  "title": "Regenerate the typed client",
  "description": "Regenerate each configured client's generated types. dry_run defaults to true and only reports targets as up to date, would update, or would create. Set dry_run to false to write the generated files. Never edits tsconfig or bundler configuration.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "dry_run": { "type": "boolean", "default": true },
      "client": { "type": "string", "description": "Optional client root to limit the run" }
    }
  },
  "annotations": { "readOnlyHint": false, "destructiveHint": false, "idempotentHint": true, "openWorldHint": false }
}
```

Response:

```json
{
  "dry_run": true,
  "targets": [
    { "client": "web", "file": "web/__pyrpc.ts", "status": "up to date" },
    { "client": "admin", "file": "admin/__pyrpc.ts", "status": "would update" }
  ]
}
```

## Python skeleton

Uses the official Python SDK. Swap `registry` for the project's own schema
source.

```python
import logging
import sys
from mcp.server.fastmcp import FastMCP

logging.basicConfig(stream=sys.stderr, level=logging.INFO)

mcp = FastMCP("project-mcp")


def bind_and_validate(procedure, arguments):
    """The same function the RPC hot path calls. Never a copy."""
    return procedure.validate_args(arguments)


@mcp.tool()
def introspect_project(query: str | None = None, kind: str | None = None) -> dict:
    """Return the framework, entry point, types module, configured clients, and
    every registered procedure with kinds, parameters, schemas and docstrings."""
    return serialize_registry(registry, query=query, kind=kind)


@mcp.tool()
def check_call(procedure: str, arguments: dict) -> dict:
    """Validate arguments for a procedure against the live schema without
    executing it. Returns valid with bound arguments, or one error per
    failing parameter."""
    target = registry.get(procedure)
    if target is None:
        return {
            "valid": False,
            "errors": [{
                "parameter": None,
                "received": procedure,
                "expected": "a registered procedure",
                "reason": f"No procedure named {procedure}. Call introspect_project.",
            }],
        }
    try:
        bound = bind_and_validate(target, arguments)
    except ValidationFailure as exc:
        return {"valid": False, "errors": exc.as_dicts()}
    return {"valid": True, "bound": bound}


@mcp.tool()
def run_codegen(dry_run: bool = True, client: str | None = None) -> dict:
    """Regenerate each configured client's generated types. dry_run defaults to
    true. Never edits tsconfig or bundler configuration."""
    return codegen(registry, dry_run=dry_run, client=client)


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

## Sentinel test

```python
def test_check_call_never_executes(tmp_path, monkeypatch):
    sentinel = tmp_path / "ran"
    registry.register(Procedure(
        name="io.write",
        fn=lambda: sentinel.write_text("ran"),
    ))

    result = check_call("io.write", {})

    assert result["valid"] is True
    assert not sentinel.exists()
```

If that test can ever pass while the file exists, the security claim is false.
