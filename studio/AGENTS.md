<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Studio Bounded Context Agent Context Router

Subsystem context router (Layer 2) for the **Studio Bounded Context** (`studio/`), centralizing brand visual identity tokens, SVG icon wrappers, Cloudflare R2 asset synchronization, and self-hosted Penpot collaborative design services.

## Verification Commands (Commands-First)

```bash
pnpm studio:typecheck
pnpm studio:lint
pnpm studio:bucket
```

## Architectural Boundaries & Ubiquitous Language

- **Design Token SSOT**: Canonical color variables, typography mappings, and React SVG icon wrappers reside in `studio/assets/` and are consumed by both `instance/` and `portal/`.
- **Bidirectional R2 Asset Sync**: `@elo-studio/assets` synchronizes web-ready assets, 3D vectors, and raw source archives with Cloudflare R2 via `assets-manifest.json`.
- **Self-Hosted Collaborative Design**: `@elo-studio/penpot` orchestrates the self-hosted Penpot stack (PostgreSQL, Redis, S3 storage, and Penpot AI assistant `aide`) on host port `9005`.

## Bounded Context Navigation

| Layer  | Structural Unit                          | Context Router                         | Documentation                          | Responsibility                                                      |
| :----: | :--------------------------------------- | :------------------------------------- | :------------------------------------- | :------------------------------------------------------------------ |
| **L2** | **Studio Root (`studio/`)**              | [AGENTS.md](./AGENTS.md)               | [README.md](./README.md)               | Brand identity hub, token governance, and Penpot/R2 operations.     |
| **L3** | **Studio Assets (`@elo-studio/assets`)** | [assets/AGENTS.md](./assets/AGENTS.md) | [assets/README.md](./assets/README.md) | Design tokens, SVG icons, and Cloudflare R2 asset synchronizer CLI. |
| **L3** | **Studio Penpot (`@elo-studio/penpot`)** | [penpot/AGENTS.md](./penpot/AGENTS.md) | [penpot/README.md](./penpot/README.md) | Self-hosted Penpot Docker Compose stack and AI assistant (`aide`).  |

## Operational & Security Guardrails

- **Token Invariance**: Maintain all brand CSS color variables in `studio/`; never define hardcoded hex values inside application CSS Modules.
- **No Binary Bloat in Git**: Never commit heavy binary design backups (`.penpot`, `.ai`, `.psd`) to Git; synchronize raw archives through the R2 bucket CLI instead.
- **Secret Hygiene**: Keep Cloudflare R2 keys and Penpot database/S3 credentials in untracked local `.env*` files or Infisical.

## Architectural Plans & Dual-Storage Matrix

- Store `pt-BR` plans under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and mirror identically in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `router-architect`
- `readme-architect`
- `infisical-vault-operator`
- `github-flow-operator`
