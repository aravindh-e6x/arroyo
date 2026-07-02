# AGENTS.md

## Cursor Cloud specific instructions

Arroyo is a Rust distributed stream-processing engine plus a React/TypeScript web console
(`webui/`). The whole backend compiles into a single binary (`crates/arroyo`) whose CLI
subcommands select which service to run. For local development everything runs together via
`arroyo cluster` (API + controller + compiler + a process-scheduler that spawns workers).

Standard commands live in `docker/Dockerfile`, `.github/workflows/ci.yml`, `webui/package.json`,
and the [dev-setup guide](https://doc.arroyo.dev/developing/dev-setup); prefer those. The notes
below are the non-obvious caveats discovered while setting up the cloud environment (system
dependencies and the Rust toolchain are already baked into the VM snapshot; the startup script
only refreshes `webui` node deps).

### Services

| Service | Command | Port | Required |
| --- | --- | --- | --- |
| Full cluster (API + UI + controller + compiler + workers) | `target/debug/arroyo cluster` | 5115 (UI/API), 5114 admin, 5116 controller, 5117 compiler | Yes |
| Web console dev server (hot reload) | `pnpm --dir webui dev` | 5173 (proxies `/api` → :5115) | For UI dev |
| Postgres | `sudo pg_ctlcluster 16 main start` | 5432 | **Build-time only** (see below) |

Default runtime metadata DB is **SQLite** (`~/.config/arroyo/config.sqlite`, auto-created), so the
running cluster does NOT need Postgres.

### Build-time gotchas (important)

- **Postgres must be running before `cargo build`.** `crates/arroyo-api/build.rs` and
  `crates/arroyo-controller/build.rs` use cornucopia, which connects to a live Postgres
  (db/user/password all `arroyo` on `localhost:5432`, or `DATABASE_URL`) and validates every SQL
  query against the real schema. Start it and apply migrations first:
  ```bash
  sudo pg_ctlcluster 16 main start
  refinery migrate -c docker/refinery.toml -p crates/arroyo-api/migrations
  ```
  Without an up-to-date schema the build fails with errors like `relation "api_keys" does not exist`.
- **Build the web UI before building/running the API.** `crates/arroyo-api` embeds
  `../../webui/dist` via `rust-embed`, so `pnpm --dir webui build` must have produced `webui/dist`
  or the Rust build fails. The snapshot already contains a built `dist`; rebuild it after changing
  webui source.
- **`cc`/`c++` default to clang here.** librdkafka (via `rdkafka-sys`, built with cmake) needs
  `libstdc++-14-dev` (clang selects gcc-14). It is already installed in the snapshot; if you hit
  `cannot find -lstdc++`, `apt-get install libstdc++-14-dev`.
- Rust toolchain is pinned to **1.88.0** (matches CI); `protoc` is required for `arroyo-rpc`.

### Build / run / lint / test

```bash
# Build the main binary (needs Postgres up + migrated + webui/dist present)
cargo build --package arroyo

# Run the full local cluster, then open http://localhost:5115
target/debug/arroyo cluster

# Front-end dev server with hot reload (needs a cluster on :5115), open http://localhost:5173
pnpm --dir webui dev

# Lint
cargo fmt --all --check
pnpm --dir webui check                       # prettier + eslint
cargo clippy --all-features --all-targets --workspace -- -D warnings

# Tests (full lib run matches CI; it is heavy — scope with -p for quick iteration)
cargo nextest run -E 'kind(lib)' --all-features
cargo test -p arroyo-types --lib
```

A quick end-to-end smoke test with no external dependencies: create a pipeline that reads from the
built-in `nexmark` synthetic source, e.g. via the UI or
`POST /api/v1/pipelines` with query
`CREATE TABLE nexmark WITH (connector = 'nexmark', event_rate = '10'); SELECT bid.auction, count(*) FROM nexmark WHERE bid IS NOT NULL GROUP BY bid.auction, hop(interval '2 seconds', interval '10 seconds');`
