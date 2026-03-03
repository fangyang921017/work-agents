# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **Bun monorepo** for **Work Agents**, a Claude Code-like AI agent desktop app (Electron + React). See `CLAUDE.md` for full architecture docs and command reference.

### Running the App

- **Dev mode (Vite HMR):** `bun run electron:dev` — starts esbuild watchers + Vite dev server + Electron. On headless Linux VMs this may hit Chromium `ERR_INSUFFICIENT_RESOURCES` due to Vite serving many individual modules. If that happens, use the pre-built approach below.
- **Pre-built mode:** `bun run electron:build && DISPLAY=:1 npx electron apps/electron` — builds all components first, then runs from bundled files. More reliable on resource-constrained or headless environments.
- Electron requires `DISPLAY=:1` (or whatever the VM's X display is) to render its GUI window.
- The GPU process will fail on headless VMs (expected); the app still renders via software fallback.
- D-Bus errors in the log are harmless on headless Linux.

### Lint / Test / Typecheck

Standard commands from `CLAUDE.md` and `package.json`:
- `bun run lint` — ESLint across electron + shared packages
- `bun test` — Bun test runner (2595+ tests across 135 files)
- `bun run typecheck:all` — TypeScript `--noEmit` for core + shared

There are some pre-existing lint errors, test failures (~10), and typecheck errors in the shared package. These are not caused by environment setup.

### Key Gotchas

- **Bun version:** CI uses **v1.3.5**. Install via `curl -fsSL https://bun.sh/install | bash -s "bun-v1.3.5"`.
- The app requires an LLM API key (Anthropic, OpenAI, or GitHub Copilot) to proceed past onboarding. Without a key, the UI stops at the API configuration screen.
- Config data is stored under `~/.workagent/` (file-based, no database).
- No Docker or external services are required for development.
