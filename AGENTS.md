<!-- markdownlint-disable MD013 -->

# AGENTS.md — @hackariens/prestashop

Dev-environment template for PrestaShop 8.0.1 (infra/tooling repo, not app source). App source is downloaded into `apps/` (gitignored) at runtime.

## Prerequisites

- Node 24 (`.nvmrc`), `task` (go-task), Docker + Compose.
- Clone with submodules: `git clone --recurse-submodules`. `taskfiles/` is a submodule (`koromerzhin/taskfiles`); `lampy/` (koromerzhin/lampy, CI pins `6.1.1`) must be checked out alongside for DB/proxy and is not part of this repo.
- Copy `.env.example` → `.env` (and `lampy/.env.example` → `lampy/.env`). `SERVERNAME` defaults to `prestashop.traefik.me`.

## Commands

- Install: `npm install`
- Git hooks: `task hooks:install` (sets `core.hooksPath=.githooks`; pre-commit runs `task lint:all`, commit-msg enforces Conventional Commits).
- Lint all: `task lint:all` (yml, md, action, docker). md/yml lint ignore `taskfiles`, `apps`. `release-it` runs this in `before:init`.
- Download app: `task create:apps` (PrestaShop 8.0.1 zip → `apps/`).
- Full launch: `task exec` (= copysql → create:apps → pull images → apache conf → deploy → wait → ls).
- CI sequence instead: `task copysql`; `cd lampy && task exec`; then `task getpull-image`, `task create:apps`, `task getapacheconf`, `task deploy`, `task waiting`.
- Shell in container: `task shell`; run a command: `task cmd COMMAND="..."`.
- Composer (in container): `task composer:install`, `task composer:update`, `task composer:validate`, etc.
- E2E: `npx cypress run` (config loads `.env` via dotenv). Requires stack running; visits `https://${SERVERNAME}`.

## Gotchas

- README's `npm run create:apps` / `npm run exec` are wrong; use `task ...` targets above.
- `apps/`, `.env`, `node_modules/`, `conf/apache2/`, `docker-compose-*.yml` (except `docker-compose-lampy.yml`) are gitignored — don't commit.
- Default branch is `develop`; CI runs on `main`/`develop`; `release-it` requires `main`.
- Submodule updates flow through dependabot; bump `taskfiles` via submodule pointer, not edits here.
- Git hooks live in `.githooks/` (versionnés). Active-les avec `task hooks:install` (définit `core.hooksPath`). pre-commit lance `task lint:all`, commit-msg impose le format Conventional Commits.
