# Testing Result - Node (2026-01-15)

## Command
- `node wizard.js --node --docker --name test-node-0115 --user alexIslander --db`

## Results
- Generate project: Success.
- Devbox build: Success (`nx build test-node-0115`).
- Devbox dev: Timed out after 15s while running (`nx serve test-node-0115`), watch mode active.
- Docker Compose: Success (`docker compose up -d --build`, containers `test-node-0115-app-1` and `test-node-0115-db-1` Up with ports 3001 and 5432, `docker compose down`).

## Notes
- Devbox warned about legacy `devbox.json` format and ignored some build scripts (pnpm approve-builds).
- Docker build added a `packageManager` field via Corepack inside the image.
