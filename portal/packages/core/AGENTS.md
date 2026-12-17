<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
  <system-instruction>
    AGENT: You are operating in portal/packages/core. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Local Guardrails: Portal Core Library

This file defines the strict architectural rules for the `@elo-portal/core` library.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-portal/core typecheck
pnpm --filter @elo-portal/core build
```

---

## Bounded Context Integrity

1. **Absolute Isolation**: You MUST NEVER import from `@elo-instance/core` or any `instance/` path.
2. **Framework Agnostic**: You MUST NEVER import Fastify, React, Mongoose, or any infrastructure-specific libraries. The `core` library is strictly for Zod schemas, TypeScript types, and domain pure logic.

## Type Generation Standards

- ALWAYS declare Zod schemas first, then use `z.infer` to export the matching TypeScript types.
- Export all schemas and types from the main entrypoint (`src/index.ts`).
