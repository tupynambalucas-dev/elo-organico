<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# GitHub Tooling Ecosystem Agent Context Router (`@elo-tools/github`)

Package context router (Layer 3) for `@elo-tools/github`, providing containerized `gh` and `git` interactive CLI environments alongside TypeScript repository automation utilities.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-tools/github typecheck
pnpm --filter @elo-tools/github lint
pnpm --filter @elo-tools/github github:services:up
```

## Architectural Boundaries & Ubiquitous Language

- **Containerized CLI Parity**: `gh` and `git` containers mount the monorepo root at `/workspace` so developers and CI run identical CLI versions and extensions.
- **TypeScript Automation (`automation/`)**: Executable TypeScript scripts executed on-the-fly with `tsx` for repository governance and release utilities.
- **Bash Extensions**: Custom shell helpers loaded by the `gh` and `git` container entrypoints.

## Navigation Table

|   Layer   | Structural Unit                       | Context Router           | Documentation                                                              | Responsibility                                                                             |
| :-------: | :------------------------------------ | :----------------------- | :------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
|  **L3**   | **GitHub Root (`@elo-tools/github`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)                                                   | Containerized Git/GitHub CLI setup and environment reference.                              |
| **Infra** | **Docker Compose**                    | _(package scope)_        | [infrastructure/docker/compose.yaml](./infrastructure/docker/compose.yaml) | Orchestration for `gh` and `git` interactive containers.                                   |
|  **Svc**  | **GitHub CLI (`services/gh/`)**       | _(package scope)_        | [services/gh/](./services/gh/)                                             | `gh` container Dockerfile, entrypoint, and shell extensions.                               |
|  **Svc**  | **Git CLI (`services/git/`)**         | _(package scope)_        | [services/git/](./services/git/)                                           | `git` container Dockerfile and entrypoint ([entrypoint.sh](./services/git/entrypoint.sh)). |
|  **Src**  | **Automation (`automation/`)**        | _(package scope)_        | [automation/](./automation/)                                               | TypeScript repository management and automation scripts.                                   |

## Operational & Security Guardrails

- **Absolute Container Paths**: Container entrypoints MUST assume `/workspace` as the monorepo root and address internal paths under `/workspace/tools/github/`.
- **Bash Strict Mode**: Every shell script and extension MUST declare `set -euo pipefail`.
- **Secret Hygiene**: Inject `GH_TOKEN` strictly via untracked local `.env*` files or Infisical; never hardcode tokens in shell extensions or TypeScript scripts.

## Required Skills

- `router-architect`
- `github-flow-operator`
- `infisical-vault-operator`
