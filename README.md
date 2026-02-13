# Geisha Courier architecture

Welcome! This repository is where architectural decisions for
[Geisha Courier](https://gitlab.com/geisha.app/courier) are proposed, discussed,
and recorded.

## What is Courier?

Courier is a federated content discovery and curation platform. It brings
together feed aggregation, bookmark management, tab lifecycle, and long-form
reading into a single privacy-first experience — backed by open standards and
end-to-end encryption.

People choose exactly where their data lives. Courier syncs across devices
through multiple backends — the hosted Geisha Courier service, self-hosted
WebDAV servers (Nextcloud, ownCloud, Synology), or Git repositories — with
conflict-free merging and zero-knowledge encryption throughout.

The name reflects its purpose: a courier carries what matters to where it
belongs. Content arrives from feeds, pages, and newsletters; Courier organises,
enriches, and delivers it across every device and context.

## Ecosystem context

Courier operates within the broader Geisha and Naamio ecosystem:

- **Naamio Link Space** provides the federation layer — service discovery via
  `.well-known/naamio-link`, cross-instance content sharing, and encrypted sync
  infrastructure that Courier consumes as a client.

- **Herald** is Courier's audio companion for podcasts and live internet radio.
  Herald shares Courier's sync layer and content timeline, extending the platform
  from text to audio without duplicating infrastructure.

- **Geisha suite** encompasses privacy-first lifestyle applications (Barista,
  Chef, Grocer, Courier, Host, Guide, Aide), all governed by the Omnifi
  Foundation and built on shared Minttu design language.

## What this repository is for

This repository tracks architectural decisions using two complementary
approaches:

- **Decisions** capture internal technical and organisational choices — how
  Courier is built, structured, and maintained.

- **Comments** handle community-facing proposals — changes to public interfaces,
  features, behaviour, and integration patterns that affect how people use
  Courier.

These terms map to well-established practices — decisions are also known as
architecture decision records (ADRs), and comments are also known as requests
for comments (RFCs). We use plainer language to lower the barrier to
contribution.

Both approaches are open to everyone. You don't need to be a maintainer or a
regular contributor to submit a proposal. If you have an idea or see something
that could be improved, you're welcome here.

## How the process works

1. **Create an issue** using one of the issue templates (decision or comment) to
   signal your intent and invite early feedback.
2. **Draft a proposal** using the document templates in `templates/`.
3. **Submit a merge request** with your proposal in `decisions/` or `comments/`.
4. **Discuss** — for decisions, technical leads review over 7–14 days. For
   comments, the community discusses for a minimum of 14 days.
5. **Decision** — once consensus is reached, the proposal is merged and becomes
   part of the project's record.

The full process, including how consensus works, how disagreements are resolved,
and what happens with urgent decisions, is documented in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/).

## Projects in scope

Proposals in this repository may affect any part of the Courier ecosystem:

**Browser extension**
- WebExtensions API abstraction layer (Chrome, Firefox, Safari, Edge, Opera)
- Cross-browser storage interface with quota management
- Service worker lifecycle and messaging infrastructure
- Multi-target TypeScript build pipeline (Deno)
- Extension popup and sidebar with Minttu styling
- Per-browser manifest generation (Manifest V3)
- Feature detection and capability negotiation

**Feed aggregation and content extraction**
- RSS 2.0, Atom (RFC 4287), and JSON Feed 1.1 parsers
- Automatic feed discovery in visited pages
- Feed quality scoring (update frequency, content depth, reliability)
- Article content extraction with readability analysis
- Schema.org, JSON-LD, and Open Graph metadata parsing
- Newsletter-to-feed conversion (email → Atom)
- h-feed microformats extraction for IndieWeb sites
- WebSub (PubSubHubbub) for real-time push updates
- Content deduplication via content hashing

**Bookmark and tab management**
- Hierarchical bookmark collections with tagging and search
- Content-aware tab grouping (articles, tools, references, media)
- Tab lifecycle management (idle detection, archival, session restore)
- Content profiles for independent browsing contexts (work, personal, research)
- Web page archiving and screenshot capture
- Bulk operations (tag, move, export, delete)

**Reading experience**
- Distraction-free reader view (Web Components)
- Typography controls (font, size, line height, margins)
- Dark mode, sepia, and custom theme support
- Highlighting and annotation (W3C Web Annotation compatible)
- Text-to-speech with adjustable speed
- EPUB rendering and OPDS catalog browsing
- Reading progress tracking and sync

**Sync and data sovereignty**
- CRDT-based sync engine (Yjs) for conflict-free merging across devices
- Zero-knowledge end-to-end encryption (AES-GCM, client-side)
- WebDAV + XBEL sync backend (RFC 4918)
- Git-based sync backend (GitHub, GitLab, Gitea)
- OPML import/export for feed list portability
- Multi-backend registration with per-content-type routing
- Privacy dashboard showing data flow across services
- Per-service data residency controls

**Federation and Naamio Link Space**
- Multi-service registration and capability discovery
- Naamio Link Space protocol negotiation via `.well-known/naamio-link`
- Cross-service content aggregation and federated search
- Content sharing with visibility controls (private, federated, public)
- MLS group encryption for shared collections (RFC 9420)

**Progressive web application**
- Deno Fresh application with Islands Architecture at `courier.geisha.app`
- Offline reading via Service Workers and IndexedDB
- View Transitions API for smooth navigation
- Web Share Target API for content capture from other applications
- Platform bridge connecting extension and progressive web application state

**Native daemon**
- `geisha-courier-daemon` in Rust
- High-capacity local storage unconstrained by browser quotas
- System-level notifications and keyboard shortcuts
- Custom protocol handlers (`geisha://`)
- Offline operation queuing for sync
- Native messaging protocol (Chrome, Firefox, Safari)

**Herald audio companion**
- Podcast discovery, subscription, and library management
- Live internet radio streaming
- Playback with chapter markers, variable speed, and skip silence
- Shared Naamio Link Space sync layer with Courier
- Unified content timeline mixing text feeds and audio content

**Intelligence and extensibility**
- On-device content relevance scoring based on reading behaviour
- Smart reading queues (priority ordering, estimated reading time)
- Duplicate and near-duplicate detection across feeds
- Wasm plugin interface for custom filtering, scoring, and enrichment
- ActivityPub integration for fediverse content discovery
- Knowledge management bridges (Obsidian, Logseq, Zotero, W3C Web Annotation)

**Community and curation**
- Curated collections as federated magazines
- Community content ratings and trending signals
- Collaborative collections with role-based permissions
- Enterprise content workflows for team libraries and research
- AT Protocol feed generators for algorithmic transparency

If your proposal spans multiple areas, note all affected projects in your
proposal so the right people can weigh in.

## Governance

Geisha Courier is governed by the
[Omnifi Foundation](https://omnifi.foundation), a community-driven organisation
that stewards open source projects. The architecture decision process — how
proposals are written, reviewed, and decided — is defined in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/)
and applies equally to all contributors.

Decisions are made through consensus. Technical leads facilitate the process but
don't dictate outcomes. Every voice carries weight, and dissenting perspectives
are documented and valued. See the
[governance model](https://handbook.omnifi.foundation/engineering/architecture/governance/)
for full details.

## Getting started

New to the project? Here's how to get oriented:

1. **Browse existing proposals** in `decisions/` and `comments/` to see what's
   been decided and how proposals are structured.
2. **Check open merge requests** for proposals currently under discussion.
3. **Read the handbook** for
   [detailed process guidance](https://handbook.omnifi.foundation/engineering/architecture/).
4. **Open an issue** if you have questions — there are no bad questions.

## Repository structure

```
├── README.md              You are here
├── CONTRIBUTING.md        How to submit proposals
├── templates/
│   ├── decision.md        Decision template
│   └── comment.md         Comment template
├── decisions/             Accepted decisions
├── comments/              Accepted comments
└── .gitlab/
    └── issue_templates/
        ├── decision.md    Issue template for proposing a decision
        └── comment.md     Issue template for proposing a comment
```

## Code of conduct

All participation is subject to the
[Omnifi Foundation code of conduct](https://handbook.omnifi.foundation/CODE_OF_CONDUCT/).
We're committed to a welcoming, respectful, and inclusive environment.

## License

CC BY-SA 4.0 — see LICENSE for details.
