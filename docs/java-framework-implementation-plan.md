# Java Framework Scaffolding Plan

## Goals
- Add explicit Java framework selection for Spring Boot and Quarkus.
- Keep the current basic Java scaffold as the fallback.
- Include Swagger/OpenAPI, logging, and a simple DB write example when DB is enabled.
- Update devbox scripts, Docker behavior, and README output accordingly.
- Extend test-flow guidance and validate CLI behavior.

## Implementation Steps
1. Add CLI flags (`--spring-boot`, `--quarkus`) and normalize Java framework selection in the wizard.
2. Update defaults so Java includes Postgres by default when Docker is enabled; preserve `--no-db` override.
3. Implement Spring Boot scaffold (Maven, REST controller, Swagger UI, optional JPA + Postgres example).
4. Implement Quarkus scaffold (Maven, REST endpoints, Swagger UI, optional Panache + Postgres example).
5. Adjust devbox scripts, Nx run commands, and Docker runtime paths for the new Java outputs.
6. Enhance README generation with framework-specific API docs, DB example, and reference links.
7. Update `docs/testing-flow-plan.md` with the new flags and test cases.
8. Run non-interactive wizard checks for Spring Boot and Quarkus outputs.

## Deliverables
- Updated `wizard.js` with framework-specific scaffolds and CLI flags.
- Updated `docs/testing-flow-plan.md` entries for new Java frameworks.
- This plan document stored under `docs/`.

## Validation
- Generate Spring Boot and Quarkus projects in non-interactive mode.
- Confirm expected files: `pom.xml`, `src/main/java`, `src/main/resources/application.properties`.
- Verify Docker and devbox scripts resolve correct run/build commands.
- Ensure README includes framework references and Swagger endpoints.
