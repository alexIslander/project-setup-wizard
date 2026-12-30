# Nx Generator Plan

## Scope
This plan focuses on Nx-based projects first, then defers non-Nx changes. It aims to generate real framework scaffolds using Nx generators and to make Docker Compose database services conditional for backend presets only.

## Current Gaps
- Non-Nx project scaffolds are still minimal and need finalization.
- Nx generator coverage for Vue/Node/TypeScript has not been re-verified recently.
- Java preset uses Maven run-commands (no Nx generator) due to missing `@nx/java`.

## Nx Generator-Driven Scaffolding (Phase 1)

### Goal
When `useNx = true`, create applications by running the Nx generator for the selected preset, instead of writing a minimal `main.ts` scaffold.

### Generators (by preset)
- TypeScript: https://nx.dev/docs/technologies/typescript/generators
- Angular: https://nx.dev/docs/technologies/angular/generators
- React: https://nx.dev/docs/technologies/react/generators
- Vue: https://nx.dev/docs/technologies/vue/generators
- Node: https://nx.dev/docs/technologies/node/generators
- Java: https://nx.dev/docs/technologies/java/generators
- .NET: https://nx.dev/docs/technologies/dotnet/generators

### Implementation Approach
- Add a generator path inside `generateNxSetup`:
  - Install Nx core and preset plugins (already present in `devDependencies`).
  - Run `pnpm exec nx g <preset-generator> <app-name> ...` to create the app scaffold.
  - Skip manual `project.json`/`targets`/`createLanguageScaffold` when generator succeeds.
- Define minimal, consistent default flags per preset (to be agreed) and keep them centralized.
- If generator fails, fall back to current minimal scaffolding and emit a warning.

### Expected Outcomes
- Angular/React/Vue/Node/TypeScript generate full framework structure, not just `main.ts`.
- Nx targets match the generator output and standard Nx expectations.

## Docker Compose DB Conditionality (Phase 2)

### Goal
Only include a default database service for backend presets (Node, Java, .NET) and only when explicitly enabled.

### Implementation Approach
- Add a prompt to include a DB service (default: no).
- Generate `docker-compose.yml` without `db` unless the user opts in.
- Keep Postgres as the default DB when enabled.

## Non-Nx Projects (Deferred)
- Keep current simple scaffolding for now.
- Revisit later for language-specific templates or external generators.

## Status
- Confirmed: Angular project generation works.
- Confirmed: React project generation works.
- Confirmed: Java Nx-based project generation works.
- Confirmed: Docker Compose generation works (including optional DB for backend presets).

## Acceptance Checks
- [x] Angular/React projects include framework-specific files (`src/app`, `index.html`, etc.).
- [ ] Vue/Node/TypeScript projects include framework-specific files (not re-verified yet).
- [x] `nx` targets and configurations align with generator output for tested presets.
- [x] Docker Compose includes a DB only when explicitly enabled for backend presets.

## Documentation Updates
- `docs/how-wizard-works.md` updated to describe Nx generator output and the conditional DB option.
