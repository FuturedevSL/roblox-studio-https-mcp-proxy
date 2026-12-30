# roblox-studio-https-mcp-proxy

Reaches Roblox Studio's local stdio MCP server over authenticated HTTPS.

## Commands
- Install: `npm ci`
- Run locally: `npm start` (gateway), `npm run bridge` (bridge)
- Quick checks (before commit): `bash .github/scripts/ci.sh quick`
- Full CI (same as the `ci` job): `bash .github/scripts/ci.sh full`

## Structure
- `src/`: gateway and bridge
- `test/`: `node --test` suites
- `windows/`: Windows installer and launcher

## Git workflow
- Forge: GitHub.
- Branches: `feat/*` and `fix/*` from `development`, PR into `development`; `hotfix/*` from `main`, PR into `main`; release = PR `development` → `main`, merge commit only.
- `main` and `development` are protected: no direct commits, no force push, no deletion; required check: `ci`.
- Versions are bumped only by `.github/workflows/version.yml`; files with the version: see `.github/version-files`.
- No packages.
- Hooks in `.claude/` block commits when quick CI fails or the branch name is wrong, block pushes to protected branches and run full CI before finishing.
