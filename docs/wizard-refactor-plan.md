# Wizard Refactoring Plan

## Context
`wizard.js` currently holds prompt flow, answer normalization, and generation logic in one large class. The behavior is correct but the file mixes concerns, repeats language checks, and relies on scattered string parsing. The plan below keeps the single-file constraint while making structure clearer, behavior more predictable, and future extensions safer.

## Goals
- Reduce duplication in language checks, prompt parsing, and generator branches.
- Make generation steps data-driven where practical (devbox, docker, AI config, scripts).
- Keep behavior identical for existing flows and defaults.
- Improve readability without splitting into new files unless strictly needed.

## Non-goals
- No change to user-facing prompts or default values in this refactor.
- No new features or output formats.
- No test framework setup (still a stub).

## Phased Plan

### Phase 0: Baseline and Guardrails
- Inventory key outputs for representative flows (Nx vs non-Nx, each language, AI assistants on/off).
- Capture a small checklist of expected files and key content strings (manual checklist only).
- Add lightweight internal notes about required invariants (comments near helper setup if needed).

Checkpoint: A short manual checklist exists for 3-5 representative flows.

### Phase 1: Input Normalization Helpers
- Add helpers for:
  - Parsing menu input (numeric selection vs free text).
  - Normalizing yes/no answers.
  - Normalizing and trimming comma-separated lists.
- Replace repeated parsing logic in prompt sections with these helpers.

Checkpoint: Prompt section reads cleanly, and input parsing is centralized.

### Phase 2: Language Profile Map
- Create a language profile map (js/ts, python, rust, java, dotnet, other) with:
  - isJsTs, isPython, isRust, isJava, isDotnet
  - default scripts and test framework
  - docker base image rules
- Replace scattered `includes` checks with profile flags.

Checkpoint: All language-specific branches reference the profile map.

### Phase 3: Config Builders (Pure Functions)
- Refactor generators into pure builder functions that return objects/strings:
  - Devbox config
  - Dockerfile, docker-compose, dockerignore
  - AI assistant config objects
  - README content
- Keep file writes in a single place per artifact to reduce side effects.

Checkpoint: Each artifact has a dedicated `buildX` helper and a single writer call.

### Phase 4: Script and Nx Setup Consolidation
- Consolidate script generation into a single function that consumes the language profile and Nx settings.
- Flatten Nx setup flow into smaller helpers (nx config, package.json, workspace, project.json, scaffolds).
- Ensure preset-derived data is computed once and passed through.

Checkpoint: Nx generation uses a single preset object and minimal branching.

### Phase 5: Error Handling and Validation
- Add validation for required answers before generation (repo name, preset selection).
- Normalize derived values (slug, package name, project name) in one place.
- Keep current try/catch structure but provide clearer error context for each phase.

Checkpoint: Generation errors mention which phase failed and why.

## Risks and Mitigations
- Risk: Behavior drift in edge cases due to normalization changes.
  - Mitigation: Keep defaults unchanged and verify against the Phase 0 checklist.
- Risk: Over-structuring within a single file.
  - Mitigation: Limit helpers to clear groups and avoid deep nesting.

## Validation
- Manual smoke for 3-5 flows from Phase 0 checklist.
- Run `node wizard.js` and verify outputs match expected files and content snippets.

## Status
- Refactor phases not started yet; `wizard.js` changes since this plan focus on feature work (CLI shortcuts, Nx generators, Docker/Java fixes).
- Non-Nx scaffolding refinements are still pending outside this refactor plan.

## Optional Follow-ups (Post-Refactor)
- Add a small set of scriptable snapshots for output verification.
- Extract templates to separate constants or docs if file size grows further.
