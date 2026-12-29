# Project Research Summary

**Project:** Homelabby (working name)
**Domain:** Self-hosted, single-user project and purchase tracker with a web UI and first-class MCP server
**Researched:** 2026-12-29
**Confidence:** MEDIUM (stack facts are HIGH; product and domain-model choices are mostly judgment)

`PROJECT.md` and the user decisions below outrank the research. Other recommendations are proposals until the user confirms them.

## User Decisions Since Research

Decided 2026-12-29. These override the four research files where they differ.

| # | Decision | Effect |
|---|----------|--------|
| 1 | The primary MCP client is **Hermes**: Nous Research's Hermes Agent. Claude and ChatGPT connectors are not v1 drivers | Its docs show HTTP MCP servers with a static `Authorization: Bearer` header, so **v1 needs no OAuth**. From docs, not tested. See [Hermes notes](#hermes-notes) |
| 2 | Tasks in a dependency-blocked project **can** be completed; only the project's own state is locked | Overrides ARCHITECTURE.md's recommendation and its cycle query. See [the rule](#1-tasks-in-a-dependency-blocked-project-decided) |
| 3 | Storing a full-access Trilium token is acceptable. The app keeps to its own Trilium folder with a subfolder per category. On request it creates those folders and a project's planning note. The web UI renders notes read-only; the AI can write planning notes through this app's MCP tools | Overrides the GET-only client in STACK, ARCHITECTURE and PITFALLS. The app enforces the folder limit; the token does not. See [Trilium scope and writes](#9-trilium-scope-and-writes-decided-under-researched) |
| 4 | Trilium notes contain text and images only | No diagram, math or included-note support needed |
| 5 | One currency: **USD** | No currency picker, conversion or per-currency subtotals |

### Hermes notes

Reported by the orchestrator from Hermes' official docs, not from the research files, and not tested:

- **A 401 or 403 on the header token makes Hermes park the server.** Return those codes only for real token failures. Report rate limits, blocked transitions and other rule errors in other ways, never as 401 or 403. Better Auth's default API-key limit must not surface as an auth failure.
- **Token rotation will probably interrupt Hermes.** Test how a parked server is brought back, and document it.
- **Responses up to 10 MiB are accepted.** That is a transport limit, not a target; keep results small to save the assistant's context.

## Executive Summary

Homelabby is a small CRUD application with three hard parts: enforced dependencies, purchase and money data an AI can reason about, and safe rendering of Trilium notes. No tool examined combines projects, purchases and enforced dependencies. Having an MCP server is no longer unusual; a purchase-aware one is. The research files agree on the shape: one process, one database and one container, with the web API and `/mcp` as thin adapters over a shared service layer that holds every rule.

The recommended stack is TypeScript on Node 26 with Hono, SQLite, Kysely, Better Auth, the v2 MCP SDK and React. Build a usable tracker first, then dependencies and the full MCP tool set, then Trilium and release hardening. Compute Blocked on read and never store it: store the underlying lifecycle, a separate archive timestamp and a separate manual block reason.

The main risks are losing the durable record (AI deletes or overwrites, bad migrations, bad backups), being too strict again (the reason Vikunja did not fit), misleading cost totals, script injection from notes, and AI writes to Trilium using a full-access token. The first schema should therefore include history, recoverable deletion and full money fields. **The research files disagree on several of these points.** The user has settled whether tasks in a dependency-blocked project can be completed (they can). Purchase states, deletion and history still need decisions. See [Disagreements](#disagreements-between-research-files).

## Key Findings

### Recommended Stack

One TypeScript package gives shared types across database, API, MCP and UI. SQLite keeps installation to one container and one file. Details, pins and install commands: [STACK.md](STACK.md).

**Core technologies:**
- **Node.js 26 LTS, TypeScript 7.1.2**: runtime and language; one language throughout
- **Hono 5.0.6**: HTTP server; works directly with the MCP SDK and Better Auth. Version 5 shipped 2026-12-08, so maturity is MEDIUM; Hono 4.13.28 is the fallback
- **SQLite via better-sqlite3 13.2.0**: synchronous transactions suit "check blockers, then change state"
- **Kysely 0.29.10 with numbered SQL migrations**: avoids a Drizzle migration bug, reproduced locally, that silently deleted child rows
- **@modelcontextprotocol/server 2.6.0**: v2 SDK; `createMcpHandler` serves the 2026-07-28 spec and older clients
- **Better Auth 1.7.32 with its API-key plugin**: login, sessions and MCP tokens, with a later path to OAuth and multi-user
- **React 19.3.1, Vite 8.4.6, Tailwind 4.3.5, shadcn/ui on Base UI**: frontend; choice is judgment, and shadcn was not tested
- **sanitize-html 2.19.0**: server-side cleaning of Trilium notes

**Constraints that will cause bugs if missed:**
- Better Auth API keys default to 10 requests per 24 hours. Raise or disable that limit, but still limit failed token attempts.
- `requireBearerAuth` rejects tokens without an expiry, so the verifier must return a synthetic one.
- Keep `better-auth` and `@better-auth/*` on the same version, and do not move Kysely to 0.30 ahead of Better Auth.
- Do not use `@modelcontextprotocol/hono` (Hono 4 only) or `@modelcontextprotocol/sdk` (v1 line).
- Set `foreign_keys=OFF` outside the migration transaction. Keep the database off NFS and SMB.
- Install with `npm ci --omit=dev --ignore-scripts` in the slim image.

### Expected Features

Full lists and field tables: [FEATURES.md](FEATURES.md).

**Must have (table stakes):**
- Categories, projects with the five states, and tasks
- Purchases with link, price, quantity, state and priority
- Dependencies visible from both sides, with no cycles and refusals that name the blockers
- Sidebar navigation, fast pages, global search, dark mode, phone layout
- MCP read and write with tokens, filters and partial updates
- Trilium text notes with images, read-only in the web UI
- Container deployment, single login, password reset, backup and JSON export

**Should have (differentiators, proposed for v1):**
- Requirements recorded with the pick
- Enforced dependencies with automatic Blocked
- Project overview answering: where I left off, what I found, what blocks it, what it costs
- Update log writable by the user or AI
- AI-written Trilium planning notes through this app's MCP tools (user decision, not from research)
- Cross-project purchase list with blocked context, which also serves the AI budget question
- One-time and recurring costs shown side by side, never merged

Search, export, dark mode, phone layout and the update log are research recommendations, not explicit `PROJECT.md` requirements.

**Defer (v1.x or later):**
- Ctrl+K menu, favourites, OIDC, due dates, labels, attachments
- Multi-user and roles, dependency graph view, renewal reminders

**Do not build:** budgeting, rejected-candidate history, Trilium editing in the web UI (all out of scope), currency conversion, diagram, math or included-note rendering, price scraping, custom fields or workflows, notifications, kanban or gantt.

### Architecture Approach

Adapters authenticate, parse and call one service function taking `(actor, input)`. Services own transactions and rules; pure functions hold status, transitions and cycle checks. Derived status means finishing or reopening a dependency needs no propagation code, event bus or background worker. Details: [ARCHITECTURE.md](ARCHITECTURE.md).

**Major components:**
1. **Domain rules**: shown status, allowed transitions, cycle check; pure and exhaustively testable
2. **Services**: every read and write, transactions, activity logging, typed domain errors
3. **Web API and React UI**: cookie sessions; presentation only
4. **MCP adapter at `/mcp`**: bearer tokens only, stateless, task-shaped tools
5. **Overview queries**: project summary, cost totals, cross-project purchase list
6. **Trilium client and renderer**: server-side reads plus narrowly scoped writes, link rewriting, sanitizing, restricted image proxy

**Agreed state rules:** the shown status is derived; manual and dependency blocks are independent; reopening a dependency re-blocks unfinished dependents but leaves Completed ones alone with a notice; archiving unfinished work does not satisfy a dependency.

### Critical Pitfalls

All 15, plus checklists: [PITFALLS.md](PITFALLS.md).

1. **Storing Blocked as a status**: loses the underlying state and hides blocked projects from "planned or in progress" queries. Derive it, and always return lifecycle and blockers with it.
2. **Irrecoverable AI changes**: `confirm` arguments and tool hints are not protection. Keep full deletes, but make deletes and overwrites recoverable and attributable.
3. **Enforcement that locks the user out**: gate only the agreed transitions, name the blockers and offer a next step. Never block recording facts such as prices or purchases.
4. **Migration and backup loss**: back up before migrating, test migrations on populated data by comparing row counts, use `VACUUM INTO` or the backup API, and rehearse a restore.
5. **Wrong money totals**: null is not zero; keep estimate and paid separate; never add one-time and recurring costs together. Compute totals on the server.
6. **Unsafe note HTML**: allowlist sanitizing, a Content Security Policy, a proxy limited to images in attached notes, and hostile-note fixtures. Because the stored token has full access, the folder limit must be checked on the server for every note read, note write and image request.

## Disagreements Between Research Files

Items 1 and 9 are decided. Item 9 goes beyond what the research covered in depth.

### 1. Tasks in a dependency-blocked project (decided)

ARCHITECTURE recommended locking these tasks. FEATURES and PITFALLS recommended locking only the project's own state. **The user chose the second: tasks can still be completed.** This overrides ARCHITECTURE's "What a block stops" table and its cycle query, which treats a dependency on a task as one on its owning project.

**What a block stops** (dependency or manual): starting or completing the project. Tasks, edits, notes and purchases stay open.

**Cycle rule to build:**
- Keep task targets as separate nodes. Tasks have no onward dependencies in v1, so **only project-to-project links can form a loop**.
- Reject a project depending on itself or on its own task.
- Run the loop check when adding or restoring a project-to-project link, in the same transaction as the write.
- When a task moves, check only that no project ends up depending on its own task.
- Do **not** reject this case: A needs task T in B, and B needs A. It is completable: finish T, then A, then B.

FEATURES' note that the check "must handle task to parent project edges" does not apply under this rule. If tasks later gain dependencies of their own, revisit it.

### 2. Purchase states and fields

ARCHITECTURE's data model is narrower than what FEATURES and PITFALLS require.

| Topic | ARCHITECTURE | FEATURES | PITFALLS | Proposed |
|-------|--------------|----------|----------|----------|
| One-time states | planned, ordered, received, cancelled | Needed, Picked, Ordered, Received, Cancelled | Not specified; mentions returned items | FEATURES' set; it separates "need exists" from "item chosen" |
| Subscription states | Same as one-time | Needed, Picked, Active, Cancelled | Start and end dates | FEATURES' set; `received` does not fit a subscription |
| Price | One `price_minor` | Expected and actual | Estimate and paid, never overwritten | Two fields; one cannot answer "has cost and will cost" |
| Shipping and tax | Not covered | One all-in expected total | Separate optional amount on each side | Open; all-in total is simplest |
| Billing cycle | One-time, monthly, yearly | Every N days, weeks, months or years | Month or year | Month or year unless the user needs more |
| Other fields | Has `picked_at`, `purchased_at` | Vendor, notes, price-checked date, ordered, received, start, renewal and cancelled dates | Price-checked, start and end dates | Add vendor, notes, price-checked and state dates |

Storage and MCP format do not conflict: store integer US cents, and return an explicit decimal amount labelled USD over MCP. The research files advise a currency code on every amount; with USD only, that column is optional.

### 3. Deleting

- **ARCHITECTURE:** hard delete with a JSON snapshot in the activity log. Refuse if others depend on the item, unless removing those links is requested. Refuse to delete a non-empty category.
- **PITFALLS:** trash with restore in UI and MCP; permanent deletion in the UI only; keep previous versions of long text. Calls hard delete "never" acceptable for user data.
- **FEATURES:** trash in v1.x, but decide before building deletion. For depended-on items, confirm and then remove the link.

**Proposed:** trash from the first schema, because retrofitting it touches every query. UI-only purging narrows the user's "full read and write, including deletes" decision, so it needs their agreement.

### 4. "Where I left off" and history

- **FEATURES:** a dedicated, dated update log in v1; automatic activity history optional and later.
- **PITFALLS:** manual notes end up empty, so derive it from recent activity and add an optional note. History belongs in the first schema.
- **ARCHITECTURE:** an activity log from phase 1, but no update-log table.

**Proposed:** both, as separate records: automatic activity plus optional written updates.

### 5. Getting past a dependency

PITFALLS wants a "waive" action with an optional reason that stays on record. FEATURES says remove the dependency, with no override. ARCHITECTURE defines no waiver. Removing the link is simpler; waiving preserves the record. User decision.

### 6. How Archived is stored

FEATURES and PITFALLS list Archived as one of the stored statuses. ARCHITECTURE uses a separate `archived_at`. **Use ARCHITECTURE's version:** with a single field, archiving a Completed project would lose its completion and re-block its dependents.

### 7. Phase order

All files allow Trilium last, but they assumed read-only access. AI note writes now need both the MCP tools and the Trilium client. ARCHITECTURE puts all MCP work in phase 2, after the rules exist. PITFALLS wants one trivial tool connected from a real client early, and FEATURES says basic tools can come earlier. **Proposed:** a single authenticated probe tool, called from Hermes, in phase 1 and the full tool set in phase 2.

ARCHITECTURE's build order also omits global search and JSON export, which FEATURES places in v1.

### 8. Smaller technical conflicts for planning

| Topic | Positions | Proposed |
|-------|-----------|----------|
| Ownership columns | STACK, PITFALLS: `owner_id` on categories and projects now. ARCHITECTURE: add later | Add to those two tables now |
| IDs | ARCHITECTURE's SQL uses integers. STACK: UUIDv7 text. PITFALLS: random public IDs | UUIDv7 text |
| Auth tables | ARCHITECTURE sketches its own. STACK uses Better Auth's | Better Auth's; confirm keys and session tokens are hashed at rest |
| First-run setup | STACK: route open while there are no users. ARCHITECTURE, PITFALLS: needs environment credentials or a one-time code | Zero-user check **and** a one-time code |
| Trilium settings | ARCHITECTURE: environment. FEATURES: settings with test button. PITFALLS: environment or secret file, but modelled as an owned record | Token from environment or secret file, plus a status and test screen |
| Note cache | ARCHITECTURE: include it. FEATURES: v1.x. PITFALLS: not needed in v1 | Decide in phase 3; clear failure states are required either way |
| Notes per project | ARCHITECTURE: one column. FEATURES: a list costs little | One, matching `PROJECT.md`'s wording, unless the user says otherwise |
| Note styles | ARCHITECTURE: drop inline styles. STACK, PITFALLS: narrow allowlist | Allow only width and aspect ratio |
| MCP tool count | FEATURES: about 20. PITFALLS: 12 to 18. ARCHITECTURE: CRUD per entity plus actions | Aim for 18 or fewer, service-prefixed, with separate read and write tools |
| Read-only tokens | PITFALLS: offer them. FEATURES: not needed yet | Defer; keep a scope field possible |

### 9. Trilium scope and writes (decided, under-researched)

The user chose create and write access over read-only and create-only. The research files assumed GET calls only, so **the points below are synthesis reasoning to check in phase 3 research, not findings**.

**Scope**
- Store the root folder's note ID. On the server, check every read, write, search result and image against that root.
- Confirm how ETAPI exposes ancestors, and whether search can be limited to a subtree.
- Define behaviour for notes placed in several folders, or moved out of scope later.

**Write risks**

| Risk | Starting point |
|------|----------------|
| AI overwrites the user's edits in Trilium | Require the version the AI last read (`blobId` acts as a content hash) and refuse if it changed. The check and write may not be atomic, so a small gap can remain |
| A bad rewrite destroys content | Save the previous content before each write; check whether Trilium revisions can be created through ETAPI |
| A bug or prompt injection reaches other notes | One narrow write path that accepts a project, not an arbitrary note ID. No note deletion |
| Retries create duplicate folders or notes | Store created IDs and make creation safe to repeat |
| Rewriting loses images or formatting | Decide between append and replace, and how Markdown becomes Trilium HTML. Test with images |
| Unsafe HTML is written into Trilium | Sanitize on write as well as on render |
| Categories are renamed, moved or deleted | Define what happens to the matching subfolder; never delete notes as a side effect |
| Protected or deleted notes, or Trilium offline | Refuse with a clear tool error; no queued writes |

## Implications for Roadmap

Three phases fit the coarse granularity setting.

### Phase 1: Usable Core Tracker
**Rationale:** "Everything in one place" is what the user said would drive adoption. The schema, service layer and `Actor` underpin everything else.
**Delivers:** A deployed container the user can use daily.
**Addresses:**
- Login and protected first-run setup; categories, projects, tasks, purchases and task-purchase links
- Lifecycle, archive, and manual block with reason
- Requirements at pick, cost totals, cross-project purchase list
- Update log, activity history, trash, first version of the project overview
- Sidebar UI, home page, search
- Migration runner with pre-migration backup; container image
- One authenticated MCP probe tool, called from Hermes

**Avoids:** Pitfalls 1, 4, 7, 8, 13 and 15; sets the Content Security Policy early for 6.
**Watch:** This is the largest phase. If it needs trimming, move search and the home page to phase 2, not the schema work.

### Phase 2: Dependencies and Full MCP
**Rationale:** Dependencies need projects and tasks. MCP should expose finished rules instead of changing its contract as they arrive.
**Delivers:** Trustworthy blocking, and an assistant that can maintain everything and answer the budget question.
**Uses:** MCP SDK v2, Better Auth API keys, Zod schemas shared with web routes.
**Implements:** Dependencies, derived Blocked, cycle check, reopen/archive/delete rules, blockers on the overview, token management UI, full tool set.
**Avoids:** Pitfalls 2, 3, 5, 9 and 10.
**Verify:** Run the same rule scenarios through web and MCP and compare results; test 8 to 10 real prompts, including the budget one.

### Phase 3: Trilium and Release Readiness
**Rationale:** No other feature depends on Trilium, and it carries the most external risk. AI note writes need the finished MCP tools and history from earlier phases.
**Delivers:** Notes rendered read-only inside projects, app-created folders and planning notes, AI note writing over MCP, and an install other homelabbers can follow.
**Implements:** ETAPI client, app-enforced folder scope, note picker, sanitizer, image proxy, failure states; then folder and note creation and the MCP note read and write tools; restore procedure, JSON export, reverse-proxy examples, amd64 and arm64 images, install documentation.
**Avoids:** Pitfalls 4 and 10 for note writes, 6, 11 and 12; completes 7 and 13.
**Watch:** Finish and verify scoped reading before adding writes. If the phase is too large, split release readiness into a phase 4.

### Requirement Coverage

| `PROJECT.md` requirement | Phase |
|--------------------------|-------|
| Categories; projects; tasks; purchases; requirements at pick; task-purchase link | 1 |
| Proper project states | 1; dependency-driven Blocked in 2 |
| Manual block with reason | 1 |
| Project and task dependencies; enforcement; automatic block and unblock | 2 |
| Returning to a project shows where things stand | 1; blockers from dependencies in 2 |
| Vikunja-like web interface | 1 |
| Full MCP access; budget recommendation data | 2; data captured in 1 |
| Trilium note, read-only; own folder and planning-note creation; AI note writing over MCP | 3 |
| Self-hostable with a single login | 1; documented and hardened for others in 3 |

### Phase Ordering Rationale

- Order follows dependencies: schema, services, UI, dependency rules, MCP tools. Trilium reading is a side branch; Trilium writing comes after both the MCP tools and the reading work.
- History, ownership, money fields, trash and the lifecycle/blocked split are cheap in the first schema and expensive once real data exists.
- The early MCP probe exposes client and network problems before the tools are written.
- Phase 2 can be split into dependencies and MCP for a four-phase roadmap. Phases 2 and 3 no longer swap cleanly, because AI note writes need the MCP tools. Only Trilium reading could move earlier.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2:** Test Hermes' real behaviour, especially parking after a 401 or 403. Another spec revision is reported for 30 March 2027 (single source). Dependencies need a written rule table, not more research.
- **Phase 3 (highest priority):** Research ETAPI writes, folder scoping, conflict handling and recovery (item 9). Test against the user's actual Trilium version and notes. No live server was used.

Phases with standard patterns (skip research-phase):
- **Phase 1:** Conventional CRUD, and the riskiest backend pieces were spiked. Settle the schema decisions first and check the untested shadcn setup.

## Open Questions for the User

**Before phase 1**

1. Should deletes go to a restorable trash, and may permanent deletion be limited to the web UI?
2. For "where I left off", do you want a dated update log, one editable status note, or automatic activity with optional notes?
3. Are the proposed purchase states right (Needed, Picked, Ordered, Received, Cancelled; Active for subscriptions)?
4. Should prices be one all-in amount, or list shipping and tax separately? Are monthly and yearly billing enough?
5. Can a project be completed with open tasks or purchases? *FEATURES and PITFALLS recommend yes with a warning; ARCHITECTURE agrees for tasks.*
6. Is one Trilium note per project enough? *Assumed yes from `PROJECT.md`'s wording. Several would change the schema.*

**Before phase 2**

7. To get past a dependency, remove it, or waive it with a recorded reason?
8. Should an undelivered purchase block anything automatically? *Recommended: no; use a linked task or manual block.*
9. Do tasks need dependencies of their own? *Recommended: not in v1. Yes would change the cycle rule.*

**Before phase 3**

10. Can a project also show an existing note from outside the app's folder, or must it be moved in first? *Recommended: must be inside, which keeps one simple rule.*
11. Should AI writes replace a whole planning note or only append to it? *Recommended: allow both, with replace refused if the note changed since it was read.*
12. Which Trilium version do you run?

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH on versions and compatibility; MEDIUM on frontend and product fit | Registries checked and spikes run 2026-12-29 |
| Features | MEDIUM | Official docs and repos for behaviour; table-stakes split is judgment; wider demand is LOW |
| Architecture | HIGH on MCP and Trilium facts; MEDIUM on the domain model | Reopen rules are reasoned; no vendor precedent found |
| Pitfalls | MEDIUM | Mix of documented, single-source and reasoned claims, labelled in the file |

**Overall confidence:** MEDIUM

### What Was and Was Not Tested

**Passed in throwaway spikes (STACK):** Better Auth tables, sign-up, username sign-in and API key; bearer-protected MCP call from a v2 SDK client; a raw 2025-era handshake; 401 without a token; the safe migration order; sanitizing sample HTML; a type-checked React build; the backend in a Node 26 container on amd64. The Drizzle data loss was reproduced on 0.45.4 and 1.0.0-rc.6.

**Not tested by anyone:** a live Trilium server, any real AI client (including Hermes), shadcn components, arm64, the MCP OAuth flow (not needed for v1), Trilium writes, and production image size (the unoptimized spike image was 505 MB). The domain model, cycle query and state rules are designs, not running code.

### Gaps to Address

- **Hermes:** static bearer-token support comes from its docs only. Prove it with the phase 1 probe.
- **Trilium writes and folder scope:** not covered in depth by any research file, and not tested. See item 9.
- **Trilium formats:** check text, links and images against real notes at the start of phase 3.
- **Trash and dependencies:** no file fully defines how trashed items affect dependents, or restore after links change. Write this into the phase 2 rule table.
- **Search design:** listed as v1 by FEATURES but not designed by ARCHITECTURE. Decide the approach in phase 1 planning.
- **Sub-path hosting:** PITFALLS says to decide and document whether it is supported.
- **Unreviewed:** the user's budgeting app and its MCP output format; Leantime, Planka and Plane in detail.

## Sources

Aggregated from the four research files, which hold the complete lists. This synthesis did no new research. Decisions 1 to 5 come from the user; Hermes details were supplied by the orchestrator from Hermes' official docs.

### Primary (HIGH confidence)
- Local spikes, npm registry, Docker Hub and GitHub releases, 2026-12-29: versions, compatibility, migration behaviour
- https://modelcontextprotocol.io/specification/2026-07-28: transport, authorization, tools, versioning
- https://github.com/modelcontextprotocol/typescript-sdk: v2 SDK, legacy clients
- https://better-auth.com/docs and https://hono.dev/docs/guides/migrating-to-v5
- https://github.com/TriliumNext/Trilium and https://docs.triliumnotes.org: ETAPI, note formats, security policy
- https://www.sqlite.org: WAL, recursive queries, transactions, table changes
- https://code.claude.com/docs/en/mcp and https://claude.com/docs/connectors/building/authentication

### Secondary (MEDIUM confidence)
- https://vikunja.io/help, its issue tracker and advisories: relations, MCP, security history
- https://github.com/ellite/Wallos/issues: currency and subscription errors
- https://github.com/anthropics/claude-plugins-official: MCP tool design guidance
- Wishlist and inventory project READMEs: purchase fields and states
- Third-party guides on MCP client support

### Tertiary (LOW confidence)
- Single third-party reports: next MCP revision date, study of agent approval defaults
- Reddit titles and snippets: demand beyond this user

---
*Research completed: 2026-12-29*
*Ready for roadmap: yes, once the "Before phase 1" questions are answered or their defaults accepted*
