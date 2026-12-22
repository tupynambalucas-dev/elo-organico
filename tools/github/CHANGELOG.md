# Changelog

## [0.2.0](https://github.com/tupynambalucas-dev/elo-organico/compare/github-v0.1.0...github-v0.2.0) (2026-12-22)


### Features & Capabilities

* add @changesets/cli for versioning and changelog generation ([d1a8ad1](https://github.com/tupynambalucas-dev/elo-organico/commit/d1a8ad1d4b8dbadadc08eec3edd1a0fbef54e6c1))
* add GitHub Actions workflows for ESLint and security variable synchronization ([a285225](https://github.com/tupynambalucas-dev/elo-organico/commit/a285225aaddafd37000c1ee017f8b0e39d1f2532))
* add GitHub and MCP tooling ecosystem with containerized environments ([bc600d0](https://github.com/tupynambalucas-dev/elo-organico/commit/bc600d02bbcdf7c7968d69881dce4101af351c3b))
* add infrastructure orchestration and deployment documentation in Portuguese ([bdaba57](https://github.com/tupynambalucas-dev/elo-organico/commit/bdaba57b16ba03e928bb4283920f91373d9bb182))
* add new assets and Docker configurations for Penpot services ([9d65bb9](https://github.com/tupynambalucas-dev/elo-organico/commit/9d65bb90f812adf9d31ce6ae96611af892cb7797))
* add scripts for generating changelog and roadmap ([d1a8ad1](https://github.com/tupynambalucas-dev/elo-organico/commit/d1a8ad1d4b8dbadadc08eec3edd1a0fbef54e6c1))
* **github:** add .env.example for environment variable configuration ([b01acad](https://github.com/tupynambalucas-dev/elo-organico/commit/b01acad3367db2ae7eb869a92789ee9ee1b2685a))
* implement bucket-loader for asset path resolution in knowledge base ([d1a8ad1](https://github.com/tupynambalucas-dev/elo-organico/commit/d1a8ad1d4b8dbadadc08eec3edd1a0fbef54e6c1))
* refactor documentation generation scripts and update pre-commit hooks ([c6864b5](https://github.com/tupynambalucas-dev/elo-organico/commit/c6864b58a8799a2b53720b61cd0d5eddd0c13352))
* update GitHub CLI service scripts and configuration for environment variable management ([58e2ea6](https://github.com/tupynambalucas-dev/elo-organico/commit/58e2ea64e1c15ce075016f5473c806476088d227))
* update package.json files with descriptions and licenses; refactor pre-commit typecheck script location ([9d5fab2](https://github.com/tupynambalucas-dev/elo-organico/commit/9d5fab21ebe081d9ca4f293db15cc54d01ea6313))


### Bug Fixes & Corrections

* update changelog and roadmap files to use correct MDX file extensions ([59894de](https://github.com/tupynambalucas-dev/elo-organico/commit/59894de1de59621cd63a1a22008bc9a2994b9a92))
* update tsconfig to include new script and test directories ([d1a8ad1](https://github.com/tupynambalucas-dev/elo-organico/commit/d1a8ad1d4b8dbadadc08eec3edd1a0fbef54e6c1))


### Refactoring & Internal Architecture

* **github:** align tools/github directory structure perfectly with SOLID blueprint ([af4ab06](https://github.com/tupynambalucas-dev/elo-organico/commit/af4ab068b81c3c74e365743560e467b8c7e5946e))
* **github:** clean up templates and finalize compose integration ([be74f47](https://github.com/tupynambalucas-dev/elo-organico/commit/be74f476880a12577e8dd309eb642b21200c5477))
* **github:** load local .env.gh in gh-secrets for correct target resolution ([9c2d268](https://github.com/tupynambalucas-dev/elo-organico/commit/9c2d2686a9fb8f8b4e8123b40662fc8ff90cadc0))
* **github:** restructure tools/github layout based on SOLID principles ([008ef8a](https://github.com/tupynambalucas-dev/elo-organico/commit/008ef8addcb9bd1d5a7d997afad325c44f123738))
* **github:** simplify service names from gh-cli and git-agent to gh and git ([20e7515](https://github.com/tupynambalucas-dev/elo-organico/commit/20e75158b9d52a9265d0b752e9d4073cd8e4c8d9))
* rename knowledge-base to docs and update references ([893c586](https://github.com/tupynambalucas-dev/elo-organico/commit/893c586379e941a777cd93f52baeeb4b7c02058f))


### Documentation & Specifications

* **agents:** standardize 17 elo-organico AGENTS.md routers ([#32](https://github.com/tupynambalucas-dev/elo-organico/issues/32)) ([516b1ae](https://github.com/tupynambalucas-dev/elo-organico/commit/516b1aec801019e676085aab5570fd70134919b3))
* create README and config for changesets ([d1a8ad1](https://github.com/tupynambalucas-dev/elo-organico/commit/d1a8ad1d4b8dbadadc08eec3edd1a0fbef54e6c1))


### Maintenance

* add GitHub Actions workflow for managing version bumps and releases ([d1a8ad1](https://github.com/tupynambalucas-dev/elo-organico/commit/d1a8ad1d4b8dbadadc08eec3edd1a0fbef54e6c1))
* **elo-organico:** remove migrated docs/ and sanitize secrets.env.json ([#33](https://github.com/tupynambalucas-dev/elo-organico/issues/33)) ([db95c2a](https://github.com/tupynambalucas-dev/elo-organico/commit/db95c2a6eb06508bcfedf8421de5ec71d946e78f))
* update Dockerfile to include git-flow for enhanced git operations ([d1a8ad1](https://github.com/tupynambalucas-dev/elo-organico/commit/d1a8ad1d4b8dbadadc08eec3edd1a0fbef54e6c1))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @elo-shared/config bumped to 1.1.0
