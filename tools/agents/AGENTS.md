<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Containerized AI Agents Agent Context Router (`@elo-tools/agents`)

Package context router (Layer 3) for `@elo-tools/agents`, deploying containerized AI development terminals (Google Antigravity CLI and GitHub Copilot CLI) for reproducible developer environments.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-tools/agents agents:up
pnpm --filter @elo-tools/agents agents:down
pnpm --filter @elo-tools/agents antigravity:auth
pnpm --filter @elo-tools/agents copilot:auth
```

## Architectural Boundaries & Ubiquitous Language

- **Shared Bridge Topology**: Agent containers (`agent-antigravity`, `agent-copilot`) run on the private `elo-agents-net` bridge network and connect to the unified MCP gateway (`elo.internal.tools.mcp:3005`).
- **Bind-Mounted Runtime Config**: Settings, skills, and MCP endpoints are injected via read-only/read-write bind mounts rather than baked into image layers.
- **OAuth Volume Persistence**: Authentication tokens and session caches persist on the host under `data/antigravity/` (`/root/.gemini/`) and `data/copilot/` (`/root/.copilot/`).

## Navigation Table

|   Layer   | Structural Unit                       | Context Router           | Documentation                                                                    | Responsibility                                                    |
| :-------: | :------------------------------------ | :----------------------- | :------------------------------------------------------------------------------- | :---------------------------------------------------------------- |
|  **L3**   | **Agents Root (`@elo-tools/agents`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)                                                         | Containerized agent architecture, mounts, and OAuth flows.        |
| **Infra** | **Docker Compose**                    | _(package scope)_        | [infrastructure/docker/compose.yaml](./infrastructure/docker/compose.yaml)       | Orchestration for `antigravity` and `copilot` services.           |
| **Infra** | **Environment Template**              | _(package scope)_        | [infrastructure/docker/.env.example](./infrastructure/docker/.env.example)       | Baseline environment variable contract for agent containers.      |
| **Infra** | **MCP Client Config**                 | _(package scope)_        | [infrastructure/config/mcp.config.json](./infrastructure/config/mcp.config.json) | Shared MCP endpoint mapping mounted into agent containers.        |
|  **Svc**  | **Antigravity Dockerfile**            | _(package scope)_        | [services/antigravity/Dockerfile](./services/antigravity/Dockerfile)             | Image definition baking Google Antigravity CLI and dependencies.  |
|  **Svc**  | **Copilot Dockerfile**                | _(package scope)_        | [services/copilot/Dockerfile](./services/copilot/Dockerfile)                     | Image definition baking Node 22, pnpm 11, and GitHub Copilot CLI. |

## Operational & Security Guardrails

- **Docker-out-of-Docker (DooD)**: `/var/run/docker.sock` is mounted inside containers; verify all Docker commands target intended host resources safely.
- **Mount Path Parity**: Keep host and container workspace mappings aligned to avoid broken file-link resolution during builds.
- **Session Hygiene**: Never commit `data/` session caches or OAuth credentials to Git.

## Required Skills

- `router-architect`
- `infisical-vault-operator`
- `github-flow-operator`
