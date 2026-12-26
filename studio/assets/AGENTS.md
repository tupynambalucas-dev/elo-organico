<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Studio Assets & R2 Synchronizer Agent Context Router (`@elo-studio/assets`)

Package context router (Layer 3) for `@elo-studio/assets`, housing brand design assets and the TypeScript ESM Cloudflare R2 bidirectional synchronization engine.

## Verification Commands (Commands-First)

```bash
pnpm --filter @elo-studio/assets typecheck
pnpm --filter @elo-studio/assets lint
pnpm --filter @elo-studio/assets bucket
```

## Architectural Boundaries & Ubiquitous Language

- **ESM TypeScript Stack**: Uses `@aws-sdk/client-s3`, `@smithy/node-http-handler` (tuned HTTP/HTTPS connection pooling), `glob` for filesystem scanning, and `dotenv` loading `.env.studio.bucket`.
- **Manifest-Driven Discovery**: All synchronization targets MUST resolve dynamically from `assets-manifest.json`—never hardcode asset directory paths.
- **Direct Root Uploads**: Objects upload directly to bucket root prefixes (`images/...`, `raw/...`) per `assets-manifest.json` rather than nested `studio/` prefixes.

## Navigation Table

|  Layer  | Structural Unit                        | Context Router           | Documentation                                  | Responsibility                                                      |
| :-----: | :------------------------------------- | :----------------------- | :--------------------------------------------- | :------------------------------------------------------------------ |
| **L3**  | **Assets Root (`@elo-studio/assets`)** | [AGENTS.md](./AGENTS.md) | [README.md](./README.md)                       | R2 sync architecture, environment config, and CLI guide.            |
| **Src** | **Sync Engine (`bucket/`)**            | _(package scope)_        | [bucket/](./bucket/)                           | Orchestrator, S3 adapter, glob discovery, and `@clack/prompts` CLI. |
| **Src** | **Asset Manifest**                     | _(package scope)_        | [assets-manifest.json](./assets-manifest.json) | Declarative target paths for push/pull R2 replication.              |
| **Src** | **Source Assets (`src/`)**             | _(package scope)_        | [src/](./src/)                                 | Brand tokens, icons, and web-ready asset definitions.               |

## Operational & Security Guardrails

- **Cloudflare R2 Free-Tier Optimization**: Minimize Class A (1M/mo) and Class B (10M/mo) operations by always comparing local file size and MD5 hash against remote object size and ETag before transferring.
- **Strict Boolean Logic**: Conditionals MUST be explicit (`value === true`, `value !== undefined`); never rely on implicit truthiness.
- **No Floating Promises**: Fully await every asynchronous call; use `void` only for intentionally detached background tasks.
- **Secret Hygiene**: Never commit `.env.studio.bucket` or R2 access keys.

## Required Skills

- `router-architect`
- `infisical-vault-operator`
- `github-flow-operator`
