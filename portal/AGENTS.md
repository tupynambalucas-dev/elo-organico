<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Portal Bounded Context Agent Context Router

Subsystem context router (Layer 2) for the platform-wide **Portal Bounded Context** (`portal/`), managing the global SaaS hub, multi-instance orchestration, centralized billing, and geolocation-based discovery.

## Verification Commands (Commands-First)

```bash
pnpm portal:typecheck
pnpm portal:lint
pnpm portal:build
pnpm portal:dev
```

## Architectural Boundaries & Ubiquitous Language

- **Global Platform Hub**: Manages multi-tenant SaaS operations, centralized billing, supplier dashboards, and tenant routing independently from individual community instances.
- **Dependency Direction**: `@elo-portal/web` and `@elo-portal/api` depend exclusively on `@elo-portal/core` as the Single Source of Truth (SSOT) for Zod schemas and TypeScript contracts.
- **Isolated Data Stack**: Runs dedicated local infrastructure containers (MongoDB on port `27018`, Redis on port `6380`) separate from `instance/`.
- **State & Action Segregation**: Client Zustand stores strictly separate state properties from action methods and expose atomic selector hooks.

## Bounded Context Navigation

| Layer  | Structural Unit                      | Context Router                                       | Documentation                                        | Responsibility                                                    |
| :----: | :----------------------------------- | :--------------------------------------------------- | :--------------------------------------------------- | :---------------------------------------------------------------- |
| **L2** | **Portal Root (`portal/`)**          | [AGENTS.md](./AGENTS.md)                             | [README.md](./README.md)                             | Global SaaS hub orchestration and local Docker Compose lifecycle. |
| **L3** | **Portal Core (`@elo-portal/core`)** | [packages/core/AGENTS.md](./packages/core/AGENTS.md) | [packages/core/README.md](./packages/core/README.md) | Platform Zod schemas, SaaS DTOs, and framework-agnostic types.    |
| **L3** | **Portal API (`@elo-portal/api`)**   | [services/api/AGENTS.md](./services/api/AGENTS.md)   | [services/api/README.md](./services/api/README.md)   | Fastify 5 platform API, Mongoose repositories, and BullMQ queues. |
| **L3** | **Portal Web (`@elo-portal/web`)**   | [services/web/AGENTS.md](./services/web/AGENTS.md)   | [services/web/README.md](./services/web/README.md)   | React 19 + Vite SaaS dashboard shell and tenant management UI.    |

## Operational & Security Guardrails

- **No Cross-Context Imports**: Never import modules, constants, schemas, or helpers from `instance/` or `@elo-instance/*`.
- **Catalog Integrity**: Declare all dependencies using workspace catalogs defined in `pnpm-workspace.yaml`.
- **Local Stack Lifecycle**: Use root commands (`pnpm portal:up`, `pnpm portal:down`, `pnpm portal:reset`, `pnpm portal:staging`, `pnpm portal:prod`) to manage Docker Compose services.

## Architectural Plans & Dual-Storage Matrix

- Store `pt-BR` plans under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and mirror identically in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `router-architect`
- `pnpm-workspace-architect`
- `readme-architect`
- `github-flow-operator`
- `infisical-vault-operator`
