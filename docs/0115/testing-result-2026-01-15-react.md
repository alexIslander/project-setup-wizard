# Testing Result - React (2026-01-15)

## Command
- `node wizard.js --react --docker --name test-react-0115 --user alexIslander`

## Results
- Generate project: Success.
- Devbox build: Success (`nx build test-react-0115`).
- Devbox dev: Timed out after 15s while running (`nx serve test-react-0115`), dev server listening on `http://localhost:3000`.
- Docker Compose: Success (`docker compose up -d --build`, container `test-react-0115-app-1` Up with port 3001, `docker compose down`).

## Notes
- Devbox warned about legacy `devbox.json` format and ignored some build scripts (pnpm approve-builds).
- Docker build added a `packageManager` field via Corepack inside the image.
