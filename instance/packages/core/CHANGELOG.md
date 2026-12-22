# Changelog

## [0.2.0](https://github.com/tupynambalucas-dev/elo-organico/compare/core-v0.1.0...core-v0.2.0) (2026-12-22)


### Features & Capabilities

* Add Dockerfiles for Penpot infrastructure components ([9598f49](https://github.com/tupynambalucas-dev/elo-organico/commit/9598f490fb2be8ebab8fae1d0131ced3113d1bf1))
* add GitHub Actions workflows for ESLint and security variable synchronization ([a285225](https://github.com/tupynambalucas-dev/elo-organico/commit/a285225aaddafd37000c1ee017f8b0e39d1f2532))
* add GitHub and MCP tooling ecosystem with containerized environments ([bc600d0](https://github.com/tupynambalucas-dev/elo-organico/commit/bc600d02bbcdf7c7968d69881dce4101af351c3b))
* add health check endpoint to Fastify API ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* add pre-commit hook for type checking and linting ([ffc1ee5](https://github.com/tupynambalucas-dev/elo-organico/commit/ffc1ee5a51063000eac14befb02f69ca6d52873f))
* add shop feature with styles, i18n support, and user icon selection ([8e621b1](https://github.com/tupynambalucas-dev/elo-organico/commit/8e621b1ff12b25bc453e69399455c44b4b6b505e))
* enhance Nginx configuration for API routing ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* migrate TypeScript configuration to shared config and update dependencies ([65591ec](https://github.com/tupynambalucas-dev/elo-organico/commit/65591ec56f691aceac2bfb4b16890dfd7a65478b))
* **shop:** implement shopping cart and product display features ([781792a](https://github.com/tupynambalucas-dev/elo-organico/commit/781792a3e02fc356e136ebd19c0c399c89ae9337))
* Update environment configuration and documentation for API and Portal stacks ([a5db080](https://github.com/tupynambalucas-dev/elo-organico/commit/a5db08003819a82341f9f61b1c49eff435ebaa16))
* update package.json files with descriptions and licenses; refactor pre-commit typecheck script location ([9d5fab2](https://github.com/tupynambalucas-dev/elo-organico/commit/9d5fab21ebe081d9ca4f293db15cc54d01ea6313))


### Bug Fixes & Corrections

* adjust axios error handling for development environment ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* correct Redis host references in environment configuration files ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* fix formatting and structure in various files ([ffc1ee5](https://github.com/tupynambalucas-dev/elo-organico/commit/ffc1ee5a51063000eac14befb02f69ca6d52873f))


### Refactoring & Internal Architecture

* improve code readability and consistency ([ffc1ee5](https://github.com/tupynambalucas-dev/elo-organico/commit/ffc1ee5a51063000eac14befb02f69ca6d52873f))
* migrate from FontAwesome to react-icons for icon management ([be0ab18](https://github.com/tupynambalucas-dev/elo-organico/commit/be0ab183b73ec9a3c7cfaeea0f4d1bdd4e9b5ea2))
* update service names and configurations in Docker Compose files ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))


### Documentation & Specifications

* **agents:** standardize 17 elo-organico AGENTS.md routers ([#32](https://github.com/tupynambalucas-dev/elo-organico/issues/32)) ([516b1ae](https://github.com/tupynambalucas-dev/elo-organico/commit/516b1aec801019e676085aab5570fd70134919b3))
* update cheat sheet and architecture documentation for new commands ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))


### Maintenance

* add clean script to package.json for web and core packages ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* clean up unused Nginx configuration for MCP gateway ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* enhance server and SSE adapter configurations ([ffc1ee5](https://github.com/tupynambalucas-dev/elo-organico/commit/ffc1ee5a51063000eac14befb02f69ca6d52873f))
* modify MongoDB seed script to reflect new service names ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* remove AGENTS.md file and update documentation across multiple modules ([5e84e6b](https://github.com/tupynambalucas-dev/elo-organico/commit/5e84e6b41c0e3abb33d06aef37098a3ef685d2f9))
* remove legacy Nginx configuration file for MCP gateway ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* streamline build scripts in package.json files ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* update changelog and roadmap generation scripts ([ffc1ee5](https://github.com/tupynambalucas-dev/elo-organico/commit/ffc1ee5a51063000eac14befb02f69ca6d52873f))
* update Dockerfile for API and web applications to improve build process ([94d1cdd](https://github.com/tupynambalucas-dev/elo-organico/commit/94d1cdd737ff71fc22c5c6a1c1dea1fe54f63a0b))
* update pnpm workspace dependencies and add husky with lint-staged ([ffc1ee5](https://github.com/tupynambalucas-dev/elo-organico/commit/ffc1ee5a51063000eac14befb02f69ca6d52873f))


### Dependencies

* The following workspace dependencies were updated
  * devDependencies
    * @elo-shared/config bumped to 1.1.0
