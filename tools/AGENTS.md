<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Tools & Automation Agent Context Router

Subsystem context router (Layer 2) for the **Tools Bounded Context** (`tools/`), orchestrating containerized Model Context Protocol (MCP) gateways, Docker-out-of-Docker AI agent shells, GitHub CLI tooling, and the self-hosted Turborepo Remote Cache.

## Verification Commands (Commands-First)

```bash
pnpm tools:typecheck
pnpm tools:lint
pnpm mcp:up
pnpm agents:up
```

## Architectural Boundaries & Ubiquitous Language

- **Automation-Only Boundary**: Houses developer infrastructure, containerized CLIs, and MCP transport layers; contains zero business domain logic.
- **Unified MCP Gateway (`tools/mcp`)**: Fastify v5 proxy routing SSE traffic on port `3005` to isolated downstream CLI adapters over `elo-mcp-net`.
- **Session Containers (`tools/agents`)**: Long-running Docker services hosting Google Antigravity CLI and GitHub Copilot CLI with persistent host-mounted OAuth caches.
- **GitHub Tooling (`tools/github`)**: Isolated `gh` and `git` containers plus TypeScript automation under `automation/`.
- **Remote Build Cache (`tools/turborepo`)**: Self-hosted `ducktors/turborepo-remote-cache` server accelerating local and CI builds.

## Bounded Context Navigation

| Layer  | Structural Unit                              | Context Router                               | Documentation                                | Responsibility                                                |
| :----: | :------------------------------------------- | :------------------------------------------- | :------------------------------------------- | :------------------------------------------------------------ |
| **L2** | **Tools Root (`tools/`)**                    | [AGENTS.md](./AGENTS.md)                     | [README.md](./README.md)                     | Developer automation hub and container lifecycle overview.    |
| **L3** | **AI Agents (`@elo-tools/agents`)**          | [agents/AGENTS.md](./agents/AGENTS.md)       | [agents/README.md](./agents/README.md)       | Containerized Antigravity and Copilot CLI terminals (DooD).   |
| **L3** | **GitHub Tooling (`@elo-tools/github`)**     | [github/AGENTS.md](./github/AGENTS.md)       | [github/README.md](./github/README.md)       | Containerized `gh`/`git` CLI services and automation scripts. |
| **L3** | **MCP Ecosystem (`@elo-tools/mcp`)**         | [mcp/AGENTS.md](./mcp/AGENTS.md)             | [mcp/README.md](./mcp/README.md)             | Fastify SSE proxy gateway and downstream MCP adapters.        |
| **L3** | **Turborepo Cache (`@elo-tools/turborepo`)** | [turborepo/AGENTS.md](./turborepo/AGENTS.md) | [turborepo/README.md](./turborepo/README.md) | Self-hosted Turborepo Remote Cache server and Docker volumes. |

## Operational & Security Guardrails

- **Domain Isolation**: Never import business models, schemas, or UI code from `instance/` or `portal/`.
- **DooD Safety**: When mounting `/var/run/docker.sock`, align container user permissions and mount paths strictly to prevent host file ownership drift.
- **Secret Hygiene**: Inject API keys (`GITHUB_PERSONAL_ACCESS_TOKEN`, `CONTEXT7_API_KEY`, `TURBO_TOKEN`, `GH_TOKEN`) strictly via untracked `.env*` files or Infisical.

## Architectural Plans & Dual-Storage Matrix

- Store `pt-BR` plans under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and mirror identically in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `router-architect`
- `readme-architect`
- `infisical-vault-operator`
- `github-flow-operator`
