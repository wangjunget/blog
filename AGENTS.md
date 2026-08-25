# AGENTS.md

## Cursor Cloud specific instructions

This repo is a **VuePress 1.x** static blog/docs site (`blog-vuepress`). Content lives in `docs/`,
site config in `docs/.vuepress/config.js`. There is no test suite.

### Node version (important)
VuePress 1.x (webpack 4) does **not** work on the VM's default `Node 22` (`/exec-daemon/node`).
The environment is set up to use **Node 16** (`v16.20.2`, OpenSSL 1.1.1 — no `--openssl-legacy-provider` needed).

- The update script installs Node 16 via `nvm` and runs `npm install`.
- Interactive/login shells already prepend Node 16 to `PATH` via `~/.bashrc`, so `node -v` reports `v16.20.2`.
- If a non-login shell picks up Node 22 instead, prepend Node 16 manually before running any npm command:
  ```bash
  export PATH="$HOME/.nvm/versions/node/v16.20.2/bin:$PATH"
  ```

### Run / build
Commands are defined in `package.json`:
- Dev server: `npm run docs:dev` — serves at `http://localhost:8080/` (long-running; run in a tmux terminal).
- Production build: `npm run docs:build` — outputs to `docs/.vuepress/dist/`.

### Lint
There is an `.eslintrc.js` but **no lint script** in `package.json` and no `.eslintignore`. Running eslint
directly lints vendored/generated files and reports many pre-existing style errors in committed code; treat
lint as not wired into the workflow.

### Notes
- Most article markdown files under `docs/` are intentionally near-empty (frontmatter + heading only), so
  article bodies render blank — this is source content, not a bug. The homepage statistics chart, top-nav,
  and search all render and work.
