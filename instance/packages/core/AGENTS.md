<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Instance Core Package Agent Context Router (`@elo-instance/core`)

Package context router (Layer 3) for `@elo-instance/core`, the Single Source of Truth (SSOT) for Zod validation schemas, DTOs, and TypeScript contracts shared across the community instance stack.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-instance/core typecheck
pnpm --filter @elo-instance/core lint
pnpm --filter @elo-instance/core build
```

## Architectural Boundaries & Ubiquitous Language

- **Core-First Contract Flow**: Declare all new Zod schemas, request/response DTOs, and domain constants in `@elo-instance/core` before consuming them in `@elo-instance/api` or `@elo-instance/web`.
- **Platform-Agnostic Library**: Never import database drivers (Mongoose), HTTP servers (Fastify), UI libraries (React), or runtime environment readers into this package.
- **Schema-Derived Types**: Define Zod schemas first and derive TypeScript types via `z.infer<typeof ...Schema>`.

## Navigation Table

|  Layer  | Structural Unit                         | Context Router           | Documentation                  | Responsibility                                                    |
| :-----: | :-------------------------------------- | :----------------------- | :----------------------------- | :---------------------------------------------------------------- |
| **L3**  | **Package Root (`@elo-instance/core`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)       | Package manifest, build pipeline, and contract governance.        |
| **Src** | **Public Entrypoint**                   | _(package scope)_        | [src/index.ts](./src/index.ts) | Exports all public schemas, inferred types, and domain constants. |
| **Src** | **Validation Schemas**                  | _(package scope)_        | [src/schemas/](./src/schemas/) | Zod schemas for `user`, `product`, `cycle`, and `auth` contracts. |

## Operational & Security Guardrails

- **Schema Naming Convention**: Every Zod validation schema MUST end with the `Schema` suffix (e.g., `UserDTOSchema`, `RegisterDTOSchema`).
- **Explicit Return Types**: All exported functions and public APIs MUST declare explicit TypeScript return types.
- **Separated Type Imports**: Downstream consumers MUST use `import type` separately from value imports.
- **Context Isolation**: Never import from `portal/` or `@elo-portal/*`.

## Required Skills

- `router-architect`
- `tsconfig-project-refs`
- `github-flow-operator`
