<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
  <system-instruction>
    AGENT: You are operating in portal/services/web. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Local Guardrails: Portal Web Client

This file dictates the rules for modifying the `@elo-portal/web` client application.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-portal/web typecheck
pnpm --filter @elo-portal/web build
```

---

## Architectural Rules

1. **Strict Core Dependency**: All shared types, payload definitions, and API response structures MUST be imported from `@elo-portal/core`.
2. **Context Isolation**: You MUST NEVER import components, hooks, or stores from `instance/` or `@elo-instance/core`.
3. **State Segregation**: Zustand stores must strictly separate state properties from action methods. Export atomic selectors instead of returning the entire store object.

## Component Standards

- Keep components modular and reusable.
- Apply semantic HTML and avoid generic `div` soup.
- Ensure all asynchronous interactions (like API calls) are properly awaited or caught.
