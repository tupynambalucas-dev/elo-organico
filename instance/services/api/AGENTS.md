<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Instance REST API Agent Context Router (`@elo-instance/api`)

Package context router (Layer 3) for `@elo-instance/api`, the Fastify 5 REST API powering community-specific instance operations, Mongoose persistence, and BullMQ background queues.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-instance/api typecheck
pnpm --filter @elo-instance/api lint
pnpm --filter @elo-instance/api build
```

## Architectural Boundaries & Ubiquitous Language

- **Layered Request Pipeline**: Every endpoint workflow MUST follow `Controller (Validation/Routing) -> Service (Business Logic) -> Repository (Persistence) -> Model (Mongoose)`.
- **Mapped Repository Pattern**: Repositories encapsulate all Mongoose queries and MUST receive the Mongoose `Model` via constructor dependency injection; controllers never invoke models directly.
- **Canonical Database Override**: `mongoosePlugin.ts` dynamically parses `MONGO_URI` and overrides the database name to `/elodb` across all environments.
- **Idempotent Seeding**: `seedPlugin.ts` seeds the initial administrative user via Mongoose `$setOnInsert` so server restarts never overwrite existing credentials.
- **Contract-Driven Routes**: Import all request/response schemas and DTO types from `@elo-instance/core` and bind them with `fastify-type-provider-zod`.

## Navigation Table

|  Layer  | Structural Unit                    | Context Router           | Documentation                  | Responsibility                                                             |
| :-----: | :--------------------------------- | :----------------------- | :----------------------------- | :------------------------------------------------------------------------- |
| **L3**  | **API Root (`@elo-instance/api`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)       | Fastify 5 service manifest, environment reference, and scripts.            |
| **Src** | **Domains**                        | _(package scope)_        | [src/domains/](./src/domains/) | Layered `auth/`, `product/`, and `cycle/` domain modules.                  |
| **Src** | **Plugins**                        | _(package scope)_        | [src/plugins/](./src/plugins/) | Fastify decorators (`mongoosePlugin`, `seedPlugin`, `errorHandlerPlugin`). |
| **Src** | **Models**                         | _(package scope)_        | [src/models/](./src/models/)   | Mongoose schemas (`user`, `product`, `cycle`) without business logic.      |
| **Src** | **Config**                         | _(package scope)_        | [src/config/](./src/config/)   | Environment schema validation and BullMQ queue registries.                 |

## Operational & Security Guardrails

- **Turnstile Verification**: Authenticated routes (e.g., `/api/auth/login`) MUST verify Cloudflare Turnstile tokens server-side against the official siteverify endpoint.
- **Anti-User-Enumeration**: Return a generic `INVALID_CREDENTIALS` error code for both unknown-user and bad-password failures, using constant-time password comparisons.
- **No Cross-Context Imports**: Never import from `portal/` or `@elo-portal/*`.
- **Secret Hygiene**: Never commit `.env.dev` or `.env.prod`; derive local files from `.env*.example` templates or Infisical.

## Required Skills

- `router-architect`
- `turnstile-spin`
- `infisical-vault-operator`
- `github-flow-operator`
