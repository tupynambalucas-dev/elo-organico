<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Instance Web Client Agent Context Router (`@elo-instance/web`)

Package context router (Layer 3) for `@elo-instance/web`, the React 19 + Vite Single Page Application serving the community storefront and local administration dashboard.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-instance/web typecheck
pnpm --filter @elo-instance/web lint
pnpm --filter @elo-instance/web build
```

## Architectural Boundaries & Ubiquitous Language

- **Hybrid DDD / FSD Layout**: Business state and API clients live under `src/domains/` (`auth`, `product`, `cycle`), isolated user workflows live under `src/features/` (`admin`, `shop`, `auth`, `landing`), and domain-agnostic primitives live under `src/shared/ui/`.
- **Zustand Atomic Selectors**: Stores MUST separate state properties from an `actions` object and expose atomic selector hooks (e.g., `useAuthUser`, `useAuthActions`) to prevent redundant re-renders.
- **Fluid CSS Modules**: Use `.module.css` with relative units (`rem`, `em`, `vw`/`vh`, `%`) and fluid functions (`clamp()`, `calc()`, `min()`, `max()`). Hardcoded `px` values are forbidden except `1px` for hairline borders. Tailwind `@apply` is permitted inside CSS Modules.
- **Contract-Driven Client**: Import shared payloads, DTOs, and validation schemas exclusively from `@elo-instance/core`.

## Navigation Table

|  Layer  | Structural Unit                    | Context Router           | Documentation                      | Responsibility                                                    |
| :-----: | :--------------------------------- | :----------------------- | :--------------------------------- | :---------------------------------------------------------------- |
| **L3**  | **Web Root (`@elo-instance/web`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)           | Vite SPA manifest, environment variables, and build scripts.      |
| **Src** | **Domains**                        | _(package scope)_        | [src/domains/](./src/domains/)     | Business API adapters, Zustand stores, and atomic selector hooks. |
| **Src** | **Features**                       | _(package scope)_        | [src/features/](./src/features/)   | Isolated user workflows (`admin/`, `shop/`, `auth/`, `landing/`). |
| **Src** | **Shared UI**                      | _(package scope)_        | [src/shared/ui/](./src/shared/ui/) | Reusable, domain-agnostic UI primitives.                          |

## Operational & Security Guardrails

- **Explicit JSX Conditionals**: Always use explicit comparisons (`{isValid === true && <Modal />}`, `{items.length > 0 && <List />}`) instead of implicit truthiness.
- **No `console.log` in Production**: Any `console.log` fails production builds; use `console.info`, `console.warn`, or `console.error`.
- **React 19 Discipline**: Prefer native `use()` for promises/context and never read or mutate `ref.current` during render.
- **No Cross-Context Imports**: Never import from `portal/` or `@elo-portal/*`.

## Required Skills

- `router-architect`
- `modern-web-guidance`
- `turnstile-spin`
- `github-flow-operator`
