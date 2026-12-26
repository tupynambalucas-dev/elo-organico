<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Instance Bounded Context Agent Context Router

Subsystem context router (Layer 2) for the community-specific **Instance Bounded Context** (`instance/`), encompassing the Community Shop, local Administration Panel, Fastify REST API, and shared domain contracts.

## Verification Commands (Commands-First)

```bash
pnpm instance:typecheck
pnpm instance:lint
pnpm instance:build
pnpm instance:dev
```

## Architectural Boundaries & Ubiquitous Language

- **Single-Instance Mastery**: Manages community-level operations ("Community Shop", sharing cycles, product catalog ingestion, and local admin workflows) with strict domain isolation.
- **Dependency Direction**: `@elo-instance/web` and `@elo-instance/api` depend on `@elo-instance/core` as the Single Source of Truth (SSOT) for Zod schemas and TypeScript contracts.
- **Canonical Database**: Mongoose connection parsing dynamically overrides the target database name to `elodb` across development, staging, and production.
- **Integrated Seeding (`SeedPlugin`)**: Idempotent admin user creation runs inside the Fastify `onReady` lifecycle; local Docker Compose scripts only initialize the MongoDB `rs0` replica set.
- **State & Action Segregation**: Client Zustand stores strictly separate state properties from action methods and expose atomic selector hooks.

## Bounded Context Navigation

| Layer  | Structural Unit                          | Context Router                                       | Documentation                                        | Responsibility                                                            |
| :----: | :--------------------------------------- | :--------------------------------------------------- | :--------------------------------------------------- | :------------------------------------------------------------------------ |
| **L2** | **Instance Root (`instance/`)**          | [AGENTS.md](./AGENTS.md)                             | [README.md](./README.md)                             | Community stack orchestration and local Docker Compose lifecycle.         |
| **L3** | **Instance Core (`@elo-instance/core`)** | [packages/core/AGENTS.md](./packages/core/AGENTS.md) | [packages/core/README.md](./packages/core/README.md) | Shared Zod schemas, DTOs, and platform-agnostic domain types.             |
| **L3** | **Instance API (`@elo-instance/api`)**   | [services/api/AGENTS.md](./services/api/AGENTS.md)   | [services/api/README.md](./services/api/README.md)   | Fastify 5 REST routes, Mongoose models, repositories, and BullMQ workers. |
| **L3** | **Instance Web (`@elo-instance/web`)**   | [services/web/AGENTS.md](./services/web/AGENTS.md)   | [services/web/README.md](./services/web/README.md)   | React 19 SPA, Zustand stores, and fluid CSS Module styling.               |

## Operational & Security Guardrails

- **No Cross-Context Imports**: Never import modules, constants, schemas, or helpers from `portal/` or `@elo-portal/*`.
- **Catalog Integrity**: Declare all dependencies via workspace catalogs (`catalog:web-stack`, `catalog:api-stack`, `catalog:shared-stack`) defined in `pnpm-workspace.yaml`.
- **Local Stack Lifecycle**: Use root commands (`pnpm instance:up`, `pnpm instance:down`, `pnpm instance:reset`, `pnpm instance:staging`, `pnpm instance:prod`) to manage Docker Compose services cleanly.

## Architectural Plans & Dual-Storage Matrix

- Store `pt-BR` plans under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and mirror identically in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `router-architect`
- `pnpm-workspace-architect`
- `readme-architect`
- `github-flow-operator`
- `infisical-vault-operator`
