# Docs MCP implementation

Two reference implementations of the same contract. Copy the one that matches
the docs stack, then delete the parts you do not need.

## TypeScript, Next.js App Router

This is the shape of the pyRPC docs server. It uses the site's own search index
and its own markdown renderer, so there is exactly one source of truth.

```ts
// app/api/mcp/route.ts
import { source, getLLMText } from '@/lib/source';
import { createFromSource } from 'fumadocs-core/search/server';
import {
  createMcpHandler,
  McpServer,
  hostHeaderValidationResponse,
  originValidationResponse,
} from '@modelcontextprotocol/server';
import { z } from 'zod/v4';

const searchAPI = createFromSource(source, { language: 'english' });

const server = new McpServer({ name: 'acme-docs', version: '1.0.0' });

server.registerTool(
  'search_docs',
  {
    description:
      'Search Acme documentation. Returns matching pages with titles, URLs, and content excerpts. Use this to find relevant docs before reading a specific page.',
    inputSchema: {
      query: z.string().describe('Search query string'),
      limit: z.number().optional().describe('Maximum results (default 5)'),
    },
  },
  async ({ query, limit }) => {
    const results = await searchAPI.search(query, { limit: limit ?? 5 });
    const text = results
      .map((r) => `## ${r.id}\nURL: ${r.url}\n${r.content ?? ''}`)
      .join('\n\n---\n\n');
    return { content: [{ type: 'text', text: text || 'No results found.' }] };
  },
);

server.registerTool(
  'get_doc',
  {
    description:
      'Retrieve the full content of a specific Acme documentation page. Pass the URL path (for example "/docs/quickstart"). Returns markdown.',
    inputSchema: {
      path: z.string().describe('Documentation page path, e.g. "/docs/quickstart"'),
    },
  },
  async ({ path }) => {
    const slug = path.replace(/^\//, '').split('/').filter(Boolean);
    const page = source.getPage(slug);
    if (!page) {
      throw new Error(`Documentation page not found: ${path}. Call search_docs first.`);
    }
    const content = await getLLMText(page);
    return { content: [{ type: 'text', text: content }] };
  },
);

const ALLOWED_HOSTS = ['mcp.acme.com', 'acme.com'];
const ALLOWED_ORIGINS = ['mcp.acme.com', 'acme.com'];

const handler = createMcpHandler(() => server, { legacy: 'stateless' });

function validate(request: Request): Response | undefined {
  return (
    hostHeaderValidationResponse(request, ALLOWED_HOSTS) ??
    originValidationResponse(request, ALLOWED_ORIGINS)
  );
}

export async function GET(request: Request) {
  return validate(request) ?? handler.fetch(request);
}

export async function POST(request: Request) {
  return validate(request) ?? handler.fetch(request);
}
```

The metadata route, for humans who want to check that the server is alive:

```ts
// app/api/mcp-metadata/route.ts
export function GET() {
  return Response.json({
    name: 'acme-docs',
    version: '1.0.0',
    mcp_endpoint: 'https://mcp.acme.com/mcp',
  });
}
```

The rewrite that keeps the MCP route off the docs site, in `middleware.ts`:

```ts
export function middleware(request: NextRequest) {
  const host = request.headers.get('host') ?? '';
  if (host === 'mcp.acme.com') {
    const url = request.nextUrl.clone();
    url.pathname = url.pathname === '/' ? '/api/mcp-metadata' : '/api/mcp';
    return NextResponse.rewrite(url);
  }
}
```

## Python, any ASGI framework

The same two tools with the official Python SDK. The search function is whatever
the docs already use.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("acme-docs")


@mcp.tool()
def search_docs(query: str, limit: int = 5) -> str:
    """Search Acme documentation. Returns matching pages with titles, URLs, and
    content excerpts. Use this to find relevant docs before reading a page."""
    hits = docs_index.search(query, limit=min(limit, 10))
    if not hits:
        return "No results found."
    return "\n\n---\n\n".join(
        f"## {hit.title}\nURL: {hit.path}\n{hit.excerpt}" for hit in hits
    )


@mcp.tool()
def get_doc(path: str) -> str:
    """Retrieve the full content of a specific Acme documentation page. Pass the
    URL path (for example "/docs/quickstart"). Returns markdown."""
    page = docs_source.get(path.strip("/"))
    if page is None:
        raise ValueError(f"Documentation page not found: {path}. Call search_docs first.")
    return page.to_markdown()


if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

Mount it at `/mcp` in the same service that serves the docs, put it behind the
same TLS terminator, and keep the stateless setting on.

## Framework notes

| Docs stack | Search | Markdown per page |
|---|---|---|
| Fumadocs (Next.js) | `createFromSource(source)` | `getLLMText(page)` |
| Docusaurus | Algolia index or local index | render from the MDX source |
| Mintlify, GitBook | hosted search API | the page's markdown export |
| Docs in a plain repo | `ripgrep` over a prebuilt JSON index | the file itself |

Anything that can return a title, a public path, and an excerpt can back
`search_docs`. The contract is the contract; the storage is an implementation
detail.
