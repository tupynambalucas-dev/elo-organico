<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Portal REST API Agent Context Router (`@elo-portal/api`)

Package context router (Layer 3) for `@elo-portal/api`, the Fastify 5 backend service orchestrating multi-tenant SaaS operations, centralized billing, and global routing.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-portal/api typecheck
pnpm --filter @elo-portal/api lint
pnpm --filter @elo-portal/api build
```

## Architectural Boundaries & Ubiquitous Language

- **Strict Core Dependency**: Import all domain schemas, input validation DTOs, and response types from `@elo-portal/core`. Never define standalone Zod schemas inside the API package.
- **Repository Pattern**: Encapsulate all Mongoose database interactions inside Repository classes; controllers MUST never invoke Mongoose models directly.
- **Typed Fastify Routes**: Type every route handler using Fastify's `ZodTypeProvider` and BullMQ for background orchestration jobs.

## Navigation Table

|  Layer  | Structural Unit                  | Context Router           | Documentation                  | Responsibility                                        |
| :-----: | :------------------------------- | :----------------------- | :----------------------------- | :---------------------------------------------------- |
| **L3**  | **API Root (`@elo-portal/api`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)       | Fastify 5 platform API overview, setup, and scripts.  |
| **Pkg** | **Package Manifest**             | _(package scope)_        | [package.json](./package.json) | Workspace dependencies and service lifecycle scripts. |

## Operational & Security Guardrails

- **Context Isolation**: Never import from `instance/` or `@elo-instance/core`.
- **Async Discipline**: Every asynchronous call MUST be properly awaited; avoid floating promises.
- **Secret Hygiene**: Never commit plaintext credentials or `.env*` files; resolve runtime secrets via Infisical or untracked local templates.

## Required Skills

- `router-architect`
- `infisical-vault-operator`
- `github-flow-operator`
