<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Portal Core Library Agent Context Router (`@elo-portal/core`)

Package context router (Layer 3) for `@elo-portal/core`, the Single Source of Truth (SSOT) for Zod schemas, SaaS DTOs, and pure domain types shared across the Portal bounded context.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-portal/core typecheck
pnpm --filter @elo-portal/core lint
pnpm --filter @elo-portal/core build
```

## Architectural Boundaries & Ubiquitous Language

- **Framework-Agnostic SSOT**: Strictly limited to Zod schemas, TypeScript types, and pure domain logic. Never import Fastify, React, Mongoose, or infrastructure libraries.
- **Schema-First Type Derivation**: Always declare Zod schemas first and export derived TypeScript types via `z.infer<typeof ...Schema>`.
- **Single Barrel Entrypoint**: Export all public schemas and types from `src/index.ts`.

## Navigation Table

|  Layer  | Structural Unit                       | Context Router           | Documentation                  | Responsibility                                                 |
| :-----: | :------------------------------------ | :----------------------- | :----------------------------- | :------------------------------------------------------------- |
| **L3**  | **Package Root (`@elo-portal/core`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)       | Package contract governance, build scripts, and usage guide.   |
| **Pkg** | **Package Manifest**                  | _(package scope)_        | [package.json](./package.json) | Workspace dependencies, exports, and TypeScript build scripts. |

## Operational & Security Guardrails

- **Absolute Context Isolation**: Never import from `@elo-instance/core` or any `instance/` path.
- **Separated Type Imports**: Downstream consumers MUST import types via `import type` separate from runtime schema imports.
- **Catalog Discipline**: Maintain dependency versions through `pnpm-workspace.yaml` catalogs.

## Required Skills

- `router-architect`
- `tsconfig-project-refs`
- `github-flow-operator`
