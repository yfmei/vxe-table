# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

vxe-table is a Vue 3 PC table/form component library. The `packages/` directory contains the library source (TypeScript). The `examples/` directory is a Vue CLI demo app used for development. See `README.md` for full feature list.

### Node version

This project requires **Node.js 16** (matching CI). The system default may be newer; use `nvm use 16` before running any commands. The `@types/node` package floats to latest on fresh install and is incompatible with the project's TypeScript 4.5 — this only affects `npm run lib` (library build), not the dev server or lint.

### Key commands

| Task | Command | Notes |
|------|---------|-------|
| Install deps | `npm install --legacy-peer-deps` | `--legacy-peer-deps` is required |
| Dev server | `npm run serve` | Runs on `http://localhost:8080` |
| Lint | `npm run lint` | Uses vue-cli-service + ESLint |
| Library build | `npm run lib` | `lib:pack` step has pre-existing TS errors due to missing vue-router types and `@types/node` version drift (no lockfile) |
| Format | `npm run format` | ESLint --fix on `examples/` |

### Known issues

- **No lockfile**: The repo has no `package-lock.json`, so `@types/node` resolves to the latest version on each install. This causes TypeScript 4.5 compilation failures in `npm run lib` (gulp build) and `npm run lib:pack` (webpack lib target). The dev server (`npm run serve`) still compiles successfully despite TS warnings.
- **vue-router types**: `vue-router@^4.0.11` does not ship its own `.d.ts` in some versions, causing TS7016 warnings. These are non-blocking for the dev server.

### Architecture notes

- Entry point for the demo app: `examples/main.ts`
- Vue CLI config: `vue.config.js` (pages entry, aliases)
- Gulp build config: `gulpfile.js` (modular ES/CJS build for npm publishing)
- No Docker, no database, no external services required.
