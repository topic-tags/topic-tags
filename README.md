# topic-tags

**One place for everything you've tagged across the internet - grouped by topic.**

topic-tags is a local-first desktop app that pulls the tags, labels, and categories
you've already created across the services you use, and brings them together into a
single, unified, tag-first view. Tag an article in Raindrop, star a repo on GitHub,
label an email in Gmail, file a note in Obsidian - topic-tags gathers them all and
groups them by topic, so "machine-learning" or "tax-2026" shows you *everything* you
filed under it, no matter where it lives.

> ⚠️ Status: early planning. This README defines the scope we're building toward.

## Why

Your knowledge is scattered. Every service has its own tagging system, and the only way
to answer *"what have I saved about X?"* is to search each app one at a time. topic-tags
inverts that: your tags become the primary index, and your services become just sources
feeding into it.

## Principles

- **Tag-first.** The tag is the primary unit of navigation, not the service or the item.
- **Pull-only.** topic-tags only ever *reads* from your services. They need no plugin, no
  webhook, no awareness that topic-tags exists. You provide read-only credentials; we know
  how to fetch and interpret each service's tags.
- **Local-first & private.** Everything - credentials and your aggregated index - stays on
  your machine. No topic-tags servers, no telemetry, no cloud. By default credentials live in
  your OS keychain, or you can point topic-tags at the secrets manager you already use
  (1Password, Bitwarden, KeePass); the index is a local SQLite database you own.
- **Read-only by design.** topic-tags never modifies, deletes, or writes back to your
  source services. It's a lens, not an editor.
- **Pluggable.** Every integration is a self-contained connector behind a common interface,
  so new services can be added without touching the core.

## How it works

```text
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│  Obsidian   │   │   GitHub    │   │   Gmail     │
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘
       │                 │                 │
       ▼                 ▼                 ▼
┌───────────────────────────────────────────────────┐
│  Connectors → normalize into a common TaggedItem  │
└──────────────────────┬────────────────────────────┘
                       ▼
┌───────────────────────────────────────────────────┐
│  Local tag index (SQLite) - merges tags across    │
│  every source into one unified topic graph        │
└──────────────────────┬────────────────────────────┘
                       ▼
┌───────────────────────────────────────────────────┐
│  Desktop UI - browse by tag, filter, search       │
└───────────────────────────────────────────────────┘
```

1. **Connect** a service by entering read-only credentials (API token / OAuth). Stored never
   in plaintext - in your OS keychain by default, or in your chosen secrets manager.
2. **Sync** - topic-tags pulls your tagged items on a schedule (and on demand), incrementally.
3. **Normalize** - each item becomes a common `TaggedItem` regardless of where it came from.
4. **Group** - items are indexed by tag; the same tag across services collapses into one topic.
5. **Browse** - open a tag and see everything under it, from every source, in one list.

## The tag model

The core challenge is that everyone's tags are messy and inconsistent across services.
topic-tags addresses this with:

- **Normalization.** Case-folding and whitespace/separator normalization so `Machine Learning`,
  `machine-learning`, and `machine_learning` group together.
- **Aliases / synonyms.** Optional user-defined rules to merge tags that mean the same thing
  (e.g. `js` → `javascript`).
- **Source namespacing.** Each tag remembers which source(s) it came from, so you can view a
  merged topic *or* drill into "just the GitHub ones." Nothing is silently lost.
- **Mapping categories & labels to tags.** Services that use "labels", "categories", or
  "folders" instead of "tags" are mapped into the same tag model by their connector.

A unified `TaggedItem` looks roughly like:

```ts
interface TaggedItem {
  id: string;          // stable id within topic-tags
  source: string;      // e.g. "raindrop", "github"
  type: string;        // "article" | "repo" | "note" | "email" | "video" | ...
  title: string;
  url?: string;        // link back to the item in its source
  snippet?: string;    // optional preview/description
  tags: string[];      // normalized tags
  rawTags: string[];   // original tags as the source stored them
  createdAt?: string;
  updatedAt?: string;
}
```

## Features (v1 scope)

- **Connect services** via a guided "Add a source" flow with read-only credentials.
- **Pluggable credential storage** - OS keychain by default, or an external secrets manager
  (1Password, Bitwarden, KeePass) of your choice.
- **Scheduled + manual sync**, incremental where the source API allows.
- **Unified tag browser** - a sidebar of all tags with counts; click to see all items.
- **Cross-source grouping** with normalization and user-defined aliases.
- **Filtering** by source, item type, and date; **full-text search** across titles/snippets.
- **Tag management** - rename, alias/merge, hide, and pin tags (within topic-tags only;
  never written back to sources).
- **Open in source** - every item links back to its original location.
- **Offline browsing** - the local index is fully usable without a network connection.

## Supported integrations

Connectors are added incrementally. v1 targets a flagship connector for developer tools,
notes, and communication. **Read-later / bookmarks is intentionally deferred** while we settle
how it should work (see note below).

| Category               | v1 target connectors                         | Candidates / later                            |
| ---------------------- | -------------------------------------------- | --------------------------------------------- |
| Read-later / bookmarks | *Deferred - under design*                    | Raindrop.io, Pinboard, Instapaper, bookmarks  |
| Developer tools        | **GitHub** (starred repos + labelled issues) | GitLab, Stack Overflow saves                  |
| Notes & knowledge      | **Obsidian** (local vault - no auth needed)  | Notion, Evernote, Joplin                      |
| Communication tools    | **Gmail** (labels)                           | Slack, Google Chat, Discord, Teams            |
| Social media           | *Later*                                      | Reddit, Mastodon, Bluesky, Instagram, Threads |
| Media                  | *Later*                                      | YouTube, Spotify, Letterboxd, podcast apps    |

> Obsidian (a local folder of Markdown with `#tags` / frontmatter) is a great local-first
> flagship: it needs no credentials and exercises the connector pipeline end-to-end.

**On read-later / bookmarks:** this is the most obvious use case but also the least settled.
The space is in flux (e.g. Pocket shut down in 2025), services model "tags" very differently,
and some have no usable read API. We're deferring it until we've decided which services are
worth supporting and how their tags map into the model - rather than shipping a connector we'd
have to rework. Raindrop.io remains the most likely first read-later connector.

## Privacy & security

- 100% local. No topic-tags backend exists; your data never leaves your device.
- Credentials stored via a pluggable **credential store**: the OS keychain by default
  (Keychain / Credential Vault / libsecret, via Electron's `safeStorage`), or an external
  secrets manager you already trust - **1Password**, **Bitwarden**, or **KeePass**.
- topic-tags reads secrets from the store on demand and holds them only in memory for the
  duration of a sync - never persisted to the SQLite index or written to disk in plaintext.
- Only read-only scopes are requested; topic-tags can never write to your services.
- The local SQLite index lives in your app data directory and can be deleted at any time.
- No analytics, no telemetry, no phone-home.

## Tech stack

- **Electron** desktop shell (cross-platform: macOS, Windows, Linux).
- **TypeScript** end to end.
- **Node** main process for connectors, sync, and the local index.
- **SQLite** (`better-sqlite3`) for the local tag index; full-text search via SQLite FTS5.
  ([why SQLite, and alternatives considered](docs/ARCHITECTURE.md#storage-why-sqlite-for-the-index))
- **React** (or Svelte) renderer for the UI.
- **Pluggable credential stores** for secrets: OS keychain (Electron `safeStorage` / `keytar`)
  by default, plus 1Password (`op` CLI / Connect), Bitwarden (`bw` CLI / Secrets Manager), and
  KeePass (`.kdbx` via a library such as `kdbxweb`).

## Connector SDK (extensibility)

Every integration implements a single interface so new services are self-contained:

```ts
interface Connector {
  id: string;
  displayName: string;
  auth: AuthSpec;                       // what credentials it needs
  testConnection(creds): Promise<boolean>;
  listTaggedItems(opts: { since?: string }): AsyncIterable<TaggedItem>;
}
```

Adding a service = writing one connector. The core handles storage, scheduling,
normalization, and UI generically.

## Credential stores

Where secrets live is itself pluggable, behind a small interface - so the OS keychain and
external secrets managers are interchangeable backends:

```ts
interface CredentialStore {
  id: string;                                   // "keychain" | "1password" | "bitwarden" | "keepass"
  displayName: string;
  isAvailable(): Promise<boolean>;              // e.g. is the `op` CLI installed and unlocked?
  get(ref: string): Promise<string>;            // resolve a secret for a connector
  set(ref: string, secret: string): Promise<void>;
  delete(ref: string): Promise<void>;
}
```

topic-tags never copies secrets between stores: it holds a *reference* (e.g. an `op://` path,
a Bitwarden item id, a KeePass entry path, or a keychain account) and resolves it on demand at
sync time. v1 backends: **OS keychain** (default), **1Password**, **Bitwarden**, **KeePass**.

## Roadmap

- **v0 - Foundations:** Electron shell, connector interface, credential-store interface,
  SQLite index, OS-keychain storage, tag browser UI.
- **v1 - First connectors:** GitHub, Obsidian, Gmail; external credential stores
  (1Password, Bitwarden, KeePass); sync scheduling; aliases.
- **v1.x - More connectors:** read-later (once designed - likely Raindrop), Notion, Slack,
  social media (Reddit, Mastodon, Bluesky), and media (YouTube, Spotify, Letterboxd).
- **Later:** smart tag suggestions, saved tag-views/smart-folders, export, optional encrypted
  cross-device sync (still user-controlled).

## Non-goals

- Not a read-later/notes app itself - it never replaces your services, only indexes them.
- No write-back, editing, or syncing changes *to* your sources.
- No hosted/cloud service and no multi-user accounts (at least initially).

## Getting started

> Not yet runnable - under active planning. Build/run instructions will land with v0.

## Contributing

Connector contributions welcome once the interface stabilizes. See
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for design rationale and (in progress) the
connector authoring guide.

## License

TBD.
