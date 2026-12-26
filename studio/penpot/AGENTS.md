<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Studio Penpot Design Hub Agent Context Router (`@elo-studio/penpot`)

Package context router (Layer 3) for `@elo-studio/penpot`, orchestrating the self-hosted Penpot collaborative design platform and AI assistant (`aide`) via Docker Compose.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-studio/penpot penpot:up
pnpm --filter @elo-studio/penpot penpot:down
pnpm --filter @elo-studio/penpot aide:up
```

## Architectural Boundaries & Ubiquitous Language

- **Self-Hosted Collaborative Stack**: Bundles Penpot backend, frontend, PostgreSQL database, Redis cache, and the optional Penpot AI assistant (`aide`).
- **Fixed Local Port**: Penpot exposes host port `9005` (`http://localhost:9005`) by default for consistent local developer routing.
- **S3 Asset Persistence**: Uploaded design assets persist in S3-compatible object storage configured through environment variables (`PENPOT_BUCKET_NAME` and access keys).

## Navigation Table

|   Layer   | Structural Unit                        | Context Router           | Documentation                        | Responsibility                                            |
| :-------: | :------------------------------------- | :----------------------- | :----------------------------------- | :-------------------------------------------------------- |
|  **L3**   | **Penpot Root (`@elo-studio/penpot`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)             | Self-hosted Penpot setup, ports, and lifecycle scripts.   |
| **Infra** | **Docker Infrastructure**              | _(package scope)_        | [infrastructure/](./infrastructure/) | Docker Compose orchestration and environment templates.   |
|  **Svc**  | **Penpot Services**                    | _(package scope)_        | [services/](./services/)             | Service-specific configuration and assistant definitions. |

## Operational & Security Guardrails

- **Volume Persistence**: Always verify PostgreSQL and session volume bindings before container updates or resets to prevent design data loss.
- **Port Stability**: Never alter host port `9005` in development Compose definitions.
- **Secret Hygiene**: Never commit `PENPOT_SECRET_KEY`, database passwords, or S3 bucket keys; inject via untracked `.env` files or Infisical.

## Required Skills

- `router-architect`
- `infisical-vault-operator`
- `github-flow-operator`
