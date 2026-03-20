# AGENTS.md

## Cursor Cloud specific instructions

### Overview

AnythingLLM is an all-in-one AI chat application with three tightly-coupled services:

| Service | Directory | Dev Port | Command |
|---------|-----------|----------|---------|
| Server (API + backend) | `server/` | 3001 | `yarn dev:server` |
| Frontend (React/Vite) | `frontend/` | 3000 | `yarn dev:frontend` |
| Collector (document ingestion) | `collector/` | 8888 | `yarn dev:collector` |

All three can be started together with `yarn dev:all` from the repo root, or individually.

### Development commands

All standard commands are documented in the root `package.json` scripts and `CONTRIBUTING.md`. Key commands:

- **Setup**: `yarn setup` (installs deps for all services, copies `.env` files, runs Prisma migrations)
- **Dev**: `yarn dev:all` or individual `yarn dev:server`, `yarn dev:frontend`, `yarn dev:collector`
- **Lint**: `yarn lint` (auto-fix) or `yarn lint:ci` (check only, CI-friendly)
- **Test**: `yarn test` (runs Jest tests across server + collector)
- **Build frontend**: `yarn prod:frontend`

### Non-obvious caveats

- **Puppeteer/Chromium in collector**: The collector depends on `puppeteer ~21.5.2` which downloads Chromium during `yarn install`. This can take several minutes and may appear to hang. Setting `PUPPETEER_SKIP_DOWNLOAD=true` skips the download if Chromium is already cached in `~/.cache/puppeteer/`. In the Cloud VM, Chromium is pre-cached after initial setup.
- **Database**: SQLite is the default (embedded, no external service). The DB file lives at `server/storage/anythingllm.db`. Prisma migrations run automatically during `yarn setup`.
- **Vector DB**: LanceDB is the default (embedded, file-based). No external vector database needed.
- **Embedding engine**: Default is `native` (uses `@xenova/transformers` locally). No API key needed for embeddings.
- **LLM provider**: No LLM provider is configured by default. The app boots and the UI is fully functional, but chatting requires configuring an LLM provider (e.g., OpenAI, Ollama) via the Settings > AI Providers > LLM page or environment variables.
- **Env files**: Server uses `.env.development` (not `.env`). Frontend and collector use `.env`. These are created from `.env.example` files by `yarn setup:envs`.
- **No root lockfile**: Each service (`server/`, `frontend/`, `collector/`) has its own `yarn.lock`. The root `package.json` only has dev dependencies (`concurrently`, `jest`).
- **Node.js version**: Requires Node.js >= 18. The project works with Node.js 22.
