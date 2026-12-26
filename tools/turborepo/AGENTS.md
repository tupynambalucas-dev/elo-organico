<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Turborepo Remote Cache Agent Context Router (`@elo-tools/turborepo`)

Package context router (Layer 3) for `@elo-tools/turborepo`, orchestrating the self-hosted `ducktors/turborepo-remote-cache` Docker service for monorepo build artifact caching.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-tools/turborepo cache:up
pnpm --filter @elo-tools/turborepo cache:logs
pnpm --filter @elo-tools/turborepo cache:down
```

## Architectural Boundaries & Ubiquitous Language

- **Infrastructure-Only Package**: Contains solely Docker orchestration and cache server containerization; contains zero application code.
- **Local Filesystem Volume Storage**: Stores Turborepo build artifacts in the persistent Docker volume `turbo-cache-data` rather than requiring external S3 buckets during local development.
- **Custom Image Extension Point**: `services/cache/Dockerfile` provides a clean extension point for custom cache server configurations.

## Navigation Table

|   Layer   | Structural Unit                             | Context Router           | Documentation                                                          | Responsibility                                                         |
| :-------: | :------------------------------------------ | :----------------------- | :--------------------------------------------------------------------- | :--------------------------------------------------------------------- |
|  **L3**   | **Turborepo Root (`@elo-tools/turborepo`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)                                               | Remote cache architecture, environment variables, and lifecycle guide. |
| **Infra** | **Docker Compose**                          | _(package scope)_        | [architecture/docker/compose.yaml](./architecture/docker/compose.yaml) | Container definition, port mappings, and `turbo-cache-data` volume.    |
|  **Svc**  | **Cache Service**                           | _(package scope)_        | [services/cache/](./services/cache/)                                   | Self-hosted Turborepo Remote Cache Dockerfile.                         |

## Operational & Security Guardrails

- **Persistent Volume Binding**: Always preserve the `turbo-cache-data` Docker volume mapping in `compose.yaml` to avoid losing cached build artifacts on restart.
- **Secret Hygiene**: Provide `TURBO_TOKEN` and `TURBO_TEAM` strictly through untracked `.env` files or Infisical; never hardcode tokens in Dockerfiles or Compose files.

## Required Skills

- `router-architect`
- `infisical-vault-operator`
- `github-flow-operator`
