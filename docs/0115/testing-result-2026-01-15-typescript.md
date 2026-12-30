# Testing Result - TypeScript (2026-01-15)

## Command
- `node wizard.js --typescript --docker --name test-typescript-0115 --user alexIslander`

## Results
- Generate project: Partial success. Nx generator `@nx/js:application` failed; wizard fell back to minimal scaffold. Git init failed (`fatal: unable to stat '.nx/cache/d/server-process.json'`).
- Devbox build: Success (`nx build test-typescript-0115`).
- Devbox dev: Timed out after 15s while running (`nx serve test-typescript-0115`), watch mode active.
- Docker Compose: Success (`docker compose up -d --build`, container `test-typescript-0115-app-1` Up with port 3001, `docker compose down`).

## Notes
- Devbox warned about legacy `devbox.json` format.
- Docker build added a `packageManager` field via Corepack inside the image.
