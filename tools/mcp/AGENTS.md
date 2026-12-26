<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Model Context Protocol Ecosystem Agent Context Router (`@elo-tools/mcp`)

Package context router (Layer 3) for `@elo-tools/mcp`, implementing the Fastify v5 unified MCP proxy gateway and Server-Sent Events (SSE) adapters for downstream developer tools.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-tools/mcp mcp:up
pnpm --filter @elo-tools/mcp mcp:down
pnpm --filter @elo-tools/mcp mcp:reset
```

## Architectural Boundaries & Ubiquitous Language

- **Unified Proxy Gateway**: `gateway/server.ts` exposes port `3005` on the host, handles CORS preflight, and proxies path prefixes (`/github`, `/context7`, `/browser`, `/dockerhub`, `/firecrawl`) via `@fastify/http-proxy`.
- **Downstream SSE Adapters**: `services/common/sse-adapter.ts` wraps stdio CLI binaries into Fastify v5 SSE endpoints and injects per-service `instructions.md` context during the `InitializeResult` handshake.
- **Isolated Bridge Network**: Downstream adapters communicate exclusively over `elo-mcp-net`; only gateway port `3005` is exposed to the host.

## Navigation Table

|   Layer   | Structural Unit                 | Context Router           | Documentation                                                              | Responsibility                                                         |
| :-------: | :------------------------------ | :----------------------- | :------------------------------------------------------------------------- | :--------------------------------------------------------------------- |
|  **L3**   | **MCP Root (`@elo-tools/mcp`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)                                                   | Gateway topology, client config mapping, and setup guide.              |
|  **Src**  | **Proxy Gateway**               | _(package scope)_        | [gateway/server.ts](./gateway/server.ts)                                   | Fastify v5 proxy routing client SSE connections to adapters.           |
|  **Src**  | **Shared SSE Adapter**          | _(package scope)_        | [services/common/sse-adapter.ts](./services/common/sse-adapter.ts)         | Reusable stdio-to-SSE bridge and handshake context injector.           |
|  **Svc**  | **Downstream Servers**          | _(package scope)_        | [services/](./services/)                                                   | Per-server Dockerfiles, `.env.*.example` files, and `instructions.md`. |
| **Infra** | **Docker Compose**              | _(package scope)_        | [infrastructure/docker/compose.yaml](./infrastructure/docker/compose.yaml) | Compose network (`elo-mcp-net`), volumes, and container definitions.   |

## Operational & Security Guardrails

- **Fastify 5 SSE Lifecycle**: Use native Fastify v5 hooks with clean timeout and disconnect handlers to prevent orphaned stdio subprocesses when clients drop.
- **Explicit Tool Schemas**: Every exposed MCP tool and prompt MUST declare explicit JSON Schema input contracts.
- **Secret Hygiene**: Inject external API keys (`GITHUB_PERSONAL_ACCESS_TOKEN`, `CONTEXT7_API_KEY`, `HUB_PAT_TOKEN`) strictly from untracked `.env*` files or Infisical; never log or hardcode credentials.

## Required Skills

- `router-architect`
- `infisical-vault-operator`
- `github-flow-operator`
