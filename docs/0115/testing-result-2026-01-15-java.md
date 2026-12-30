# Testing Result - Java (2026-01-15)

## Command
- `node wizard.js --java --docker --name test-java-0115 --user alexIslander --db`

## Results
- Generate project: Partial success. No Nx generator configured for Java; wizard fell back to minimal scaffold.
- Devbox build: Success (`nx build test-java-0115`).
- Devbox dev: Timed out after 15s while running (`nx serve test-java-0115`), server logged `Listening on port 8080` and `DB env not set`.
- Docker Compose: Success (`docker compose up -d --build`, containers `test-java-0115-app-1` and `test-java-0115-db-1` Up with ports 8081 and 5432, `docker compose down`).

## Notes
- Devbox warned about legacy `devbox.json` format.
