<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Portal Web Client Agent Context Router (`@elo-portal/web`)

Package context router (Layer 3) for `@elo-portal/web`, the React 19 + Vite Single Page Application serving the global Portal Dashboard for tenant management and logistics administration.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-portal/web typecheck
pnpm --filter @elo-portal/web lint
pnpm --filter @elo-portal/web build
```

## Architectural Boundaries & Ubiquitous Language

- **Strict Core Dependency**: Import all shared types, payload definitions, and API response structures exclusively from `@elo-portal/core`.
- **State Segregation**: Zustand stores MUST strictly separate state properties from action methods and expose atomic selector hooks rather than returning full store objects.
- **Component Modularity**: Compose semantic HTML components cleanly without generic `div` soup and integrate with `@elo-portal/api` via Axios.

## Navigation Table

|  Layer  | Structural Unit                  | Context Router           | Documentation                  | Responsibility                                         |
| :-----: | :------------------------------- | :----------------------- | :----------------------------- | :----------------------------------------------------- |
| **L3**  | **Web Root (`@elo-portal/web`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)       | Vite SPA overview, developer guide, and build scripts. |
| **Pkg** | **Package Manifest**             | _(package scope)_        | [package.json](./package.json) | Workspace dependencies and frontend build pipeline.    |

## Operational & Security Guardrails

- **Context Isolation**: Never import components, hooks, stores, or schemas from `instance/` or `@elo-instance/core`.
- **Async Error Handling**: Properly await and handle errors for all asynchronous API interactions.
- **Catalog Discipline**: Maintain dependency versions via `pnpm-workspace.yaml` catalogs.

## Required Skills

- `router-architect`
- `modern-web-guidance`
- `github-flow-operator`
