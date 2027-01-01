# AGENTS.md — Working on `tofu`

`tofu` (鹅血 / E Xie — goose blood tofu, an homage to `pressly/goose`) is a pure-Blood (`0.0.30`, pinned in `workspace.blood`) SQL schema migration library, CLI runner, offline linter, and zero-FS Blood embedder (`namespace tofu`).

## Commands

- Type-check: `blood check`
- Lint (must stay at 0 findings): `blood lint`
- Test suite (`sql.sqlite.Memory`, `sql.Recorder`, temp-dir CLI & embed tests): `blood test`
- Build CLI binary: `blood build tofu.main -o target/tofu`

## Module Layout (`src/`)

- `src/types.blood` — `Error`, `Migration`, `Options`, `Config`, and JSON-deriving report structs (`StatusReport`, `PlanReport`, `RunReport`, `VerifyReport`, `LintReport`, `EmbedReport`).
- `src/split.blood` — Dialect-aware SQL statement splitter (quotes, `E'...'`, backticks, `[brackets]`, `--` / nested `/* */` comments, Postgres `$tag$` dollar quotes, SQLite triggers, `StatementBegin`/`StatementEnd`).
- `src/parse.blood` — `<version>_<name>.sql` filename parser, `tofu`/`goose`/`dbmate`/raw SQL directive parser, and directory loader.
- `src/lock.blood` — Portable single-row migration lock (`tofu_migrations_lock`) with TTL stale reclamation and `force_unlock`.
- `src/engine.blood` — Database-agnostic engine (`needs { sql.Db }`): `status`, `plan_up`, `plan_down`, `up`, `down`, `redo`, `verify`, `mark_clean`, `force_version`.
- `src/lint.blood` — Offline static safety analyzer (`TOFU001`–`TOFU011`).
- `src/embed.blood` & `src/manifest.blood` — Zero-FS `.blood` generator (escaping `$` as `$$` for Blood strings) + `tofu.manifest` SHA-256 drift verification.
- `src/config.blood` — `tofu.toml` (`pkg/toml`) + `TOFU_*` env var loader.
- `src/main.blood` — CLI parser, `run_cli` (in-process testable), and `sqlite://` / `postgres://` driver dispatcher.

## Coding Laws

- Pure Blood, zero FFI, minimal capabilities.
- `//` and `///` comments only (never `/* */` in Blood source).
- Escape literal `$` as `$$` inside non-raw Blood string literals.
- Keep `status`, `plan_up`, `plan_down`, and `verify` strictly read-only (must pass under `sql.ReadOnly`).
- Always verify `blood check`, `blood lint`, `blood test`, and `blood build tofu.main -o target/tofu` pass with zero errors and zero lint findings.
