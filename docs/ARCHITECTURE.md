# Architecture notes

Design rationale and decisions for topic-tags. The [README](../README.md) is the
scope/feature source of truth; this document records the *why* behind key technical choices
for whoever builds and maintains the app.

> Status: living document, grown alongside the build. Sections marked *(planned)* are
> placeholders for detail that lands with the relevant milestone.

## Storage: why SQLite for the index

**Decision:** the local tag index is a single SQLite database (`better-sqlite3`), with
full-text search via the built-in **FTS5** extension. This is a committed default.

### Why it fits

The index has a specific shape that happens to be SQLite's sweet spot:

- **It's relational.** Items ↔ tags is a many-to-many join, plus filters on source, type, and
  date. A relational engine with indexes does this best; document/KV stores make you hand-roll
  it.
- **Full-text search is built in.** FTS5 covers search over titles/snippets with no extra
  dependency. Most alternatives need a bolted-on search library.
- **Embedded, single-file, zero-server.** Matches the local-first promise — your data is a
  file you own and can delete at any time. No sidecar process to run or supervise.
- **Fast, synchronous writes.** `better-sqlite3` is synchronous in the Electron main process;
  bulk-upserting a sync batch of thousands of rows in one transaction is trivial and quick.
- **Headroom.** Comfortable into the hundreds-of-thousands to millions of rows. The realistic
  ceiling (tens of thousands of tagged items per user) doesn't stress it.
- **Maturity.** The most widely deployed database in the world — backups, tooling, and
  debugging are all easy.

### What it doesn't give us for free

- **Reactive / live queries.** We emit change events after each sync and let the UI refresh,
  rather than relying on the store to push updates.
- **Cross-device sync.** Added later as an explicit layer (see roadmap) rather than a built-in
  database feature.

Neither is a blocker, and neither paints us into a corner (see "Future-proofing" below).

### Alternatives considered

| Option | Category | Why not (for now) |
| --- | --- | --- |
| **DuckDB** | Embedded columnar/analytical | Built for big aggregations, weaker at frequent small upserts. Overkill for a tag-and-filter workload. |
| **PGlite** (Postgres in WASM) | Embedded relational | Full Postgres in-process — JSONB, richer FTS, `pgvector`. Capable but heavier and newer than SQLite; no advantage we need yet. |
| **RxDB** | Reactive document DB | The strongest alternative: live queries + a replication layer that maps onto "optional cross-device sync." Trade-off: weaker join/FTS ergonomics, more app-level indexing. Revisit if reactivity/sync become central. |
| **PouchDB** | Document DB (CouchDB sync) | Similar sync story, older; same join/FTS caveats. |
| **LevelDB / RocksDB** | Embedded key-value | Maximum write throughput, but every index and search is hand-built. Too low-level for this app. |
| **LokiJS / NeDB** | In-memory JSON store | Fine for a prototype, risky as a foundation — NeDB is unmaintained; LokiJS holds everything in RAM. |
| **Orama / FlexSearch / MiniSearch** | In-memory search engine (JS) | Excellent search (Orama also does vectors), but a search index, not a store. Would pair *with* a database, not replace one. |
| **MeiliSearch / Typesense** | Search server | Great search, but a separate server process — breaks the single-binary, local-first ideal. |

### Future-proofing (we can stay on SQLite)

- **Reactive UI:** emit change events on sync; optionally adopt a thin live-query layer over
  SQLite later.
- **Cross-device sync:** add via SQLite-level replication (e.g. Litestream) or an
  export/import layer — without changing the store.
- **Semantic features** (roadmap's "smart tag suggestions"): the **`sqlite-vec`** extension
  adds vector search in-process, so we stay on SQLite even for embeddings. (PGlite + `pgvector`
  or Orama are the fallbacks if vectors ever became central.)

## Data model *(planned)*

`TaggedItem` schema, the items/tags/sources tables, the tag-normalization and alias model, and
FTS configuration. See the README's "The tag model" section for the conceptual overview.

## Connector SDK *(planned)*

Authoring guide for the `Connector` interface — auth specs, incremental sync, pagination, and
mapping a service's labels/categories/folders into the common tag model.

## Credential stores *(planned)*

The `CredentialStore` interface and the reference-resolution model (store a reference, resolve
the secret on demand at sync time) across the OS keychain, 1Password, Bitwarden, and KeePass.
