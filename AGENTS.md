# Elo Organico Platform Agent Context Router

Root context router (Layer 1) for AI agents operating within the `tupynambalucas-dev/elo-organico` commercial monorepo for organic food sharing cycles, community marketplace logistics, and multi-tenant SaaS orchestration.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm lint
pnpm build
pnpm format:check
```

## Architectural Boundaries & Ubiquitous Language

- **Monorepo Engine**: Turborepo with strict pnpm catalogs (`catalogMode: 'strict'` in `pnpm-workspace.yaml`).
- **Domain Separation**:
  - `instance/`: Single-instance Community Shop (React 19 SPA, Fastify 5 API, BullMQ workers, MongoDB `elodb`).
  - `portal/`: Multi-tenant SaaS orchestration hub, platform landing page, and global tenant gateway.
  - `studio/`: Brand design tokens, SVG icon wrappers, self-hosted Penpot services, and Cloudflare R2 asset sync.
  - `tools/`: Containerized MCP gateway, Docker-out-of-Docker AI agent terminals, GitHub tooling, and Turborepo Remote Cache.
  - `shared/`: Shared ESLint, Prettier, TypeScript, and Lefthook configuration presets.
- **Strict Context Isolation**: Never import modules, schemas, or types across `instance/` and `portal/`.

## Bounded Context Navigation

| Layer  | Structural Unit                      | Context Router                             | Documentation                              | Responsibility                                                                |
| :----: | :----------------------------------- | :----------------------------------------- | :----------------------------------------- | :---------------------------------------------------------------------------- |
| **L1** | **Platform Root (`.`)**              | [AGENTS.md](./AGENTS.md)                   | [README.md](./README.md)                   | Monorepo root orchestration, catalogs, and pipeline scripts.                  |
| **L2** | **Community Instance (`instance/`)** | [instance/AGENTS.md](./instance/AGENTS.md) | [instance/README.md](./instance/README.md) | Single-instance community shop, admin panel, Fastify API, and core contracts. |
| **L2** | **Platform Portal (`portal/`)**      | [portal/AGENTS.md](./portal/AGENTS.md)     | [portal/README.md](./portal/README.md)     | Multi-tenant SaaS hub, centralized billing, and tenant orchestration.         |
| **L2** | **Studio (`studio/`)**               | [studio/AGENTS.md](./studio/AGENTS.md)     | [studio/README.md](./studio/README.md)     | Brand design tokens, R2 asset synchronizer, and self-hosted Penpot.           |
| **L2** | **Tools (`tools/`)**                 | [tools/AGENTS.md](./tools/AGENTS.md)       | [tools/README.md](./tools/README.md)       | MCP gateway, containerized agent shells, GitHub tooling, and Turbo cache.     |
| **L2** | **Shared Tooling (`shared/`)**       | _(inherits root)_                          | [shared/README.md](./shared/README.md)     | Shared linter, formatter, and Git hook presets.                               |

## Operational & Security Guardrails

- **Global Invariants**: SSH-signed Conventional Commits (`git commit -S`), Single-Branch GitHub Flow on `main`, Zero-Emoji policy, and `en-US` for code and committed docs.
- **Secret Hygiene**: Never commit plaintext tokens, `.env*`, or `.dev.vars` files. Resolve runtime secrets via Infisical (`infisical run -- ...`) or untracked local `.env*` files derived from `*.example` templates.
- **Catalog Discipline**: Declare dependency versions via workspace catalogs in `pnpm-workspace.yaml` rather than hardcoded semver strings.

## Architectural Plans & Dual-Storage Matrix

- Organize `pt-BR` architectural plans under `.agents/plans/{pending,backlog,completed,superseded}/<slug>/` (never create a root `plans/` folder).
- Mirror every plan suite identically in `<appDataDir>/brain/<conversation-id>/<slug>/` with `README.md`, numbered modules, `decisions.md`, `manual-actions.md`, `roadmap.md`, and `report.md`.
- Keep `.agents/plans/` ignored in `.gitignore` and un-ignored in `.ignore` and `.rgignore`.

## Required Skills

- `plan-architect`
- `router-architect`
- `pnpm-workspace-architect`
- `readme-architect`
- `readme-auditor`
- `community-health-architect`
- `github-flow-operator`
- `infisical-vault-operator`
