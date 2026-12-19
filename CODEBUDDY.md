# CODEBUDDY.md

This file provides guidance to CodeBuddy Code when working with code in this repository.

## What this is

Utopia is an offline-deployable enterprise knowledge base: a bitemporal knowledge graph with an editable ontology, review gates, and an agent/MCP layer. It ships as **one Rust binary plus one Postgres (pgvector)** — full-text search is embedded (Tantivy + jieba), vectors live in pgvector, the job queue is a table. Docs are ingested as PDF/DOCX/PPTX/XLSX/HTML/Markdown/etc., and an OpenAI-compatible chat/embedding endpoint (DeepSeek, Qwen, GLM, Ollama, vLLM) can be configured, so the whole system runs air-gapped.

## Prerequisites

Docker; for local development also Rust **1.85+**, Node **20+**, pnpm **10.2.1** (from `web/package.json` `packageManager`). PDF fallback extraction needs Poppler + CJK CMap data (`poppler-utils poppler-data` on Debian; included in the Docker image).

## Common commands

### Run locally

```bash
docker compose up -d db                 # Postgres + pgvector, host port 1517 (not 5432)
cargo run -p utopia-server              # backend on :1516, runs migrations on startup
cd web && pnpm install && pnpm dev      # frontend on :5173, proxies /api to :1516
```

Full stack via Docker: `docker compose --profile app up -d` (prebuilt image) or
`docker compose -f docker-compose.yml -f docker-compose.build.yml --profile app up -d --build` (build from source).

Apply migrations to a fresh DB without starting the server: `cargo run -p utopia-store --example migrate` with `UTOPIA_DATABASE_URL` set. Config is all `UTOPIA_`-prefixed env vars — see `.env.example`. Migrations roll forward only, never backward.

### Pre-push / CI checks (run these; green locally means green in CI)

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cd web && pnpm install --frozen-lockfile && pnpm build   # build includes tsc --noEmit
```

CI additionally runs `pnpm test` (vitest) and `node --test scripts/bench/lib.test.mjs`. The `backend` branch-protection check is an aggregate of lint + test + build; the `web` job covers frontend. Workflows must declare their own `permissions:` block (repo default is read-write).

### Tests — important: DB-backed tests **skip** silently

Many tests start with `let Some(url) = utopia_store::test_db::url() else { return Ok(()) };`. `test_db::url()` reads `UTOPIA_DATABASE_URL`; when `UTOPIA_TEST_REQUIRE_DB=1` is also set, a missing DB is a failure instead of a skip. Always use this helper in new DB tests, never read the env var directly. A green `cargo test --workspace` without a DB does **not** mean everything ran.

```bash
# host port is 1517; inside compose the app uses db:5432
export UTOPIA_DATABASE_URL=postgres://utopia:utopia@localhost:1517/utopia
export UTOPIA_TEST_REQUIRE_DB=1
cargo test --workspace
```

Single test / single crate:

```bash
cargo test -p utopia-store <test_name>          # one Rust test by name
cargo test -p utopia-store --test <target>      # one integration-test target
cargo test --workspace -- --nocapture           # show output
```

The `human_phrase_materialization_delivery` and busy-lock regressions are `#[ignore]`d. The first starts the real queue worker and kills child processes at commit boundaries; run both **only** against a dedicated idle DB, separately from the workspace suite (exact commands in `CONTRIBUTING.md`).

Frontend: `pnpm test` runs all vitest tests; `pnpm exec vitest run <file>` runs one file. `pnpm typecheck`, `pnpm build` (includes a style guard via `web/scripts/style-guard.mjs`), `pnpm guard`.

### Benchmarks

`scripts/bench/` is a rerunnable measurement bench that requires a **fresh database per run** (reusing a DB invalidates conclusions). Needs a running `utopia-server` with chat/embedding models configured.

```bash
node scripts/bench/run.mjs --corpus pharma --label seeds-only
node --test scripts/bench/lib.test.mjs       # scoring tests, no deps
```

## Architecture

### Workspace crates (`crates/`)

| Crate | Role |
|---|---|
| `utopia-core` | Domain models, `AppError`/`AppResult`, config (`figment`), secrets sealing (AES-256-GCM), text helpers. No DB. |
| `utopia-store` | sqlx repositories and migrations (`migrations/`), task queue, review/governance/ledger/graph access. All queries are runtime (`query`), not compile-time macros — builds need no DB. |
| `utopia-ingest` | Format parsers (PDF/DOCX/PPTX/XLSX/HTML/Markdown/CSV/…), chunking (~1200 chars, 150 overlap), OCR/transcription adapters, RDF/OWL parse. |
| `utopia-llm` | Thin OpenAI-compatible client (chat, embeddings, streaming, tool calls) for DeepSeek/Qwen/GLM/Ollama/vLLM. |
| `utopia-extract` | Extraction contract and prompts. `open` is the single extraction contract: the model writes statements in the document's own words, without reading the ontology or computing dates. Also entity adjudication, time/quantity reading, phrase alignment. |
| `utopia-search` | Embedded Tantivy full-text index (jieba Chinese tokenization), single index filtering by `kb_id`; chunk text stays in Postgres. RRF fusion with pgvector. |
| `utopia-reason` | Pure logic: consistency checks (R0) and forward-chaining derivation (R1). **Touches no DB and never writes `facts`** — axioms compiled from the ontology, derived facts go to a separate table. |
| `utopia-server` | The binary (`utopia-server`). HTTP API (axum), auth, pipeline orchestration, background queue workers, MCP server, mounted-database query engines. |
| `utopia-cli` | Operator CLI binary `utopia` (backup implemented; restore currently stubbed). |

The workspace has two binaries: `utopia-server` and `utopia-cli`; the remaining seven crates are libraries.

### Server layout (`crates/utopia-server/src/`)

- `main.rs` — module declarations, `AppState` wiring, worker startup, migrations on boot.
- `api/` — one file per route group (`documents_routes.rs`, `graph_routes.rs`, `chat.rs`, `sources_routes.rs`, `mcp.rs`, `ontology_routes.rs`, `review_routes.rs`, `query_engine`-backed datasource routes, …). `mod.rs` mounts them. Many `*_tests.rs` files are in-crate integration tests.
- `query_engine/` — mounted-database adapters: `postgres`, `mysql`, `clickhouse`, `trino`, `databricks`, `snowflake`, plus connection handling. Uses the Ontology2SQL method for text-to-SQL.
- Top-level orchestration modules: `pipeline.rs`, `extraction.rs`/`extraction_open.rs`, `retrieval.rs`, `adjudication.rs`, `governance.rs`, `mappings.rs`, `time_resolution.rs`, `type_resolution.rs`, `ontology_packs.rs`, `owl_import.rs`, source connectors (`ingest_sources.rs`, `github_issues.rs`, `jira_issues.rs`, `notion.rs`, `webdav.rs`, `rss_full_content.rs`, `object_storage.rs`).
- `state.rs` holds shared state; `readers/` contains the Ark OCR reader.

### Frontend (`web/src/`)

React 19 + TypeScript + Vite 6 + Tailwind 4 + shadcn/radix + TanStack Router/Query. Sigma/graphology render the graph browser. `api.ts` is the generated-style typed API client; `router.tsx` defines routes; `pages/` are screens (Chat, Graph, Library, Ontology, Review, Settings, Sources, Mappings, Search, …); `i18n/{en,zh}.ts` hold all UI strings; `styles.css` / `typeset.css` hold global styles. User-facing docs live in `web/src/docs/` (`mcp.md`, `ingest.md`).

### Data flow — the pipeline (see `docs/pipeline.md`)

```
upload / source sync → parse → chunk → embed → "document ready" (searchable & askable)
                                          └→ extract (one LLM call per chunk, open contract)
                                               → entity resolution (equality + containment recall)
                                               → adjudication (batched LLM) → merge / keep apart
                                               → open statements / facts with evidence
                                               → ontology growth proposals
                                               → graph + review queues
                                               → consistency check (read-only) + opt-in inference
```

The two-phase split is deliberate: a document is `ready` as soon as embedding finishes, so search and Q&A work immediately while extraction queues in the background. The ontology feeds back into extraction (growth loop); low-confidence/suspected-duplicate/cardinality cases go to a human Review queue, and human decisions tune the agent.

Key domain concepts you will meet repeatedly: **bitemporal graph** (world time vs. record time; corrections close the old fact and link the new one rather than overwriting), **ontology** (editable classes/relations/attributes + axioms; packs seed a new KB), **decision ledger** (append-only who/when/what记录), **review gates**, and **reified edges** (edges carry their own attributes). A fact with an undecided type or an unnamed predicate stays empty rather than guessing (ADRs 0009/0010).

### Where to read more

- `docs/design/README.md` — index of **current** design per domain (ontology, extraction, identity, time, ledger, governance, rules, sources, lakehouse, access, interface, chat/MCP). Read this first.
- `docs/decisions/` — ADRs explaining **why**, each written once and never rewritten; changed minds are dated revision notes or superseding records. Cite as `[0022]`, issues/PRs as `#725`.
- `docs/pipeline.md` — end-to-end walkthrough with the drop points at each stage. Note: it still describes the pre-0044 typed extraction path and awaits a rewrite around the open graph.
- `README.md` / `README.zh-CN.md` — features, quick start, status. `CONTRIBUTING.md` — the rules below.

## Repository conventions (not generic)

- **Branch model:** PRs target `dev`, never `main`. `main` is stable, merged from `dev` by maintainers only. Branch off `dev`. Two branches are protected (PR + CI `backend` and `web` + no force push).
- **DCO:** every commit must be signed off (`git commit -s`), no CLA.
- **ADR before code** for data-model / ontology-contract / public-API changes; also open an issue first for new features and dependency changes. Bug fixes, docs, i18n, tests go straight to a PR.
- **Migration numbers must not collide** — `migrations/` rolls forward by number; CI checks for duplicate prefixes. Check the latest number on `main` before adding one.
- **Tests must run in CI** — no `#[ignore]` or bespoke-DB tests without a strong reason agreed in the issue. One test per behaviour the change adds/fixes, and it must fail without the change.
- **UI strings go in both** `web/src/i18n/en.ts` and `zh.ts`; no hard-coded strings in components.
- **Comments explain why**, not what — this repo deliberately records traps and dead ends. A comment restating the code will be asked to go.
- **Commit messages:** one English sentence stating the motivation, no long body.
- **PR size:** >500 lines of code + tests must justify why it can't be split. A `docs/decisions/` ADR outlives the code and records why this and not that.
- **Scope of a change:** keep one PR to one reviewable change; don't add tests for inputs the code never receives or re-prove untouched behaviour.
