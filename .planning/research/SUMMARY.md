# Project Research Summary

**Project:** Homelabby (working name)
**Domain:** Self-hosted, single-user project and purchase tracker with a web UI and first-class MCP server
**Researched:** 2026-12-29
**Confidence:** MEDIUM (stack facts are HIGH; product and domain-model choices are mostly judgment)

`PROJECT.md` outranks this document. Recommendations here are proposals until the user confirms them.

## Executive Summary

Homelabby is a small CRUD application with three hard parts: enforced dependencies, purchase and money data an AI can reason about, and safe rendering of Trilium notes. No tool examined combines projects, purchases and enforced dependencies. Having an MCP server is no longer unusual; a purchase-aware one is. The research files agree on the shape: one process, one database and one container, with the web API and `/mcp` as thin adapters over a shared service layer that holds every rule.

The recommended stack is TypeScript on Node 26 with Hono, SQLite, Kysely, Better Auth, the v2 MCP SDK and React. Build a usable tracker first, then dependencies and the full MCP tool set, then Trilium and release hardening. Compute Blocked on read and never store it: store the underlying lifecycle, a separate archive timestamp and a separate manual block reason.

The main risks are losing the durable record (AI deletes or overwrites, bad migrations, bad backups), being too strict again (the reason Vikunja did not fit), misleading cost totals, and script injection from notes. The first schema should therefore include history, recoverable deletion and full money fields. **The research files disagree on several of these points.** The most consequential is whether tasks inside a dependency-blocked project can be completed. The user has not decided, and the answer changes the cycle rule. See [Disagreements](#disagreements-between-research-files).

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
- Trilium text notes with images
- Container deployment, single login, password reset, backup and JSON export

**Should have (differentiators, proposed for v1):**
- Requirements recorded with the pick
- Enforced dependencies with automatic Blocked
- Project overview answering: where I left off, what I found, what blocks it, what it costs
- Update log writable by the user or AI
- Cross-project purchase list with blocked context, which also serves the AI budget question
- One-time and recurring costs shown side by side, never merged

Search, export, dark mode, phone layout and the update log are research recommendations, not explicit `PROJECT.md` requirements.

**Defer (v1.x or later):**
- Ctrl+K menu, favourites, OIDC, due dates, labels, attachments
- Included notes, math and Mermaid rendering
- Multi-user and roles, dependency graph view, currency conversion, renewal reminders

**Do not build:** budgeting, rejected-candidate history, Trilium editing (all out of scope), price scraping, custom fields or workflows, notifications, kanban or gantt.

### Architecture Approach

Adapters authenticate, parse and call one service function taking `(actor, input)`. Services own transactions and rules; pure functions hold status, transitions and cycle checks. Derived status means finishing or reopening a dependency needs no propagation code, event bus or background worker. Details: [ARCHITECTURE.md](ARCHITECTURE.md).

**Major components:**
1. **Domain rules**: shown status, allowed transitions, cycle check; pure and exhaustively testable
2. **Services**: every read and write, transactions, activity logging, typed domain errors
3. **Web API and React UI**: cookie sessions; presentation only
4. **MCP adapter at `/mcp`**: bearer tokens only, stateless, task-shaped tools
5. **Overview queries**: project summary, cost totals, cross-project purchase list
6. **Trilium client and renderer**: server-side GETs, link rewriting, sanitizing, restricted image proxy

**Agreed state rules:** the shown status is derived; manual and dependency blocks are independent; reopening a dependency re-blocks unfinished dependents but leaves Completed ones alone with a notice; archiving unfinished work does not satisfy a dependency.

### Critical Pitfalls

All 15, plus checklists: [PITFALLS.md](PITFALLS.md).

1. **Storing Blocked as a status**: loses the underlying state and hides blocked projects from "planned or in progress" queries. Derive it, and always return lifecycle and blockers with it.
2. **Irrecoverable AI changes**: `confirm` arguments and tool hints are not protection. Keep full deletes, but make deletes and overwrites recoverable and attributable.
3. **Enforcement that locks the user out**: gate only the agreed transitions, name the blockers and offer a next step. Never block recording facts such as prices or purchases.
4. **Migration and backup loss**: back up before migrating, test migrations on populated data by comparing row counts, use `VACUUM INTO` or the backup API, and rehearse a restore.
5. **Wrong money totals**: null is not zero; keep estimate and paid separate; never add currencies, or one-time and recurring costs. Compute totals on the server.
6. **Unsafe note HTML**: allowlist sanitizing, a Content Security Policy, a proxy limited to images in attached notes, and hostile-note fixtures.

## Disagreements Between Research Files

### 1. Can tasks be completed in a dependency-blocked project? (user decision, open)

`PROJECT.md` says "blocked work cannot be started or completed", which supports either reading.

| | Option A: tasks are locked too | Option B: only the project's own state is locked |
|---|---|---|
| Backed by | ARCHITECTURE | FEATURES, PITFALLS |
| Reason | Strict reading of "blocked work"; simple rule | Research and calls are often still possible; avoids repeating "too strict" |
| Effect of a manual block | Tasks still completable | Same |
| Example: A needs task T in B, and B needs A | Deadlock, so reject it | Legitimate: finish T, then A, then B |
| Cycle rule | Treat a dependency on a task as one on its owning project | Keep tasks as separate nodes. Task targets have no onward dependencies in v1, so only project-to-project links can loop |
| Moving a task between projects | Re-run the full cycle check | Check only that no project ends up depending on its own task |

All three files agree that editing and buying stay open in a blocked project, and that the project itself cannot be started or completed.

**Synthesis view, not a decision:** B fits the simplicity constraint better. FEATURES also says the cycle check "must handle task to parent project edges"; under B that would wrongly reject the example above. Changing from A to B later is safe for existing data. Changing from B to A could leave existing links deadlocked. Do not write the cycle check until this is answered.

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

Storage and MCP format do not conflict: store integer minor units plus a currency code, and return an explicit decimal amount plus code over MCP.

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

All files allow Trilium last. ARCHITECTURE puts all MCP work in phase 2, after the rules exist. PITFALLS wants one trivial tool connected from a real client early, and FEATURES says basic tools can come earlier. **Proposed:** a single authenticated probe tool in phase 1 and the full tool set in phase 2.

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
| Notes per project | ARCHITECTURE: one column. FEATURES: a list costs little | User decision |
| Note styles | ARCHITECTURE: drop inline styles. STACK, PITFALLS: narrow allowlist | Allow only width and aspect ratio |
| MCP tool count | FEATURES: about 20. PITFALLS: 12 to 18. ARCHITECTURE: CRUD per entity plus actions | Aim for 18 or fewer, service-prefixed, with separate read and write tools |
| Read-only tokens | PITFALLS: offer them. FEATURES: not needed yet | Defer; keep a scope field possible |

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
- One authenticated MCP probe tool, called from the user's real client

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
**Rationale:** Nothing depends on Trilium, and it carries the most external risk.
**Delivers:** Read-only notes inside projects, and an install other homelabbers can follow.
**Implements:** ETAPI client, note picker, sanitizer, image proxy, failure states, note tool for MCP; restore procedure, JSON export, reverse-proxy examples, amd64 and arm64 images, install documentation.
**Avoids:** Pitfalls 6, 11 and 12; completes 7 and 13.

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
| Trilium note, read-only | 3 |
| Self-hostable with a single login | 1; documented and hardened for others in 3 |

### Phase Ordering Rationale

- Order follows dependencies: schema, services, UI, dependency rules, MCP tools. Trilium is a side branch.
- History, ownership, money fields, trash and the lifecycle/blocked split are cheap in the first schema and expensive once real data exists.
- The early MCP probe exposes client and network problems before the tools are written.
- Phase 2 can be split into dependencies and MCP for a four-phase roadmap. Phases 2 and 3 can swap without rework.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2:** MCP client support changes quickly, and another spec revision is reported for 30 March 2027 (single source). Dependencies need a written rule table, not more research.
- **Phase 3:** Test against the user's actual Trilium version and notes. No live server was used.

Phases with standard patterns (skip research-phase):
- **Phase 1:** Conventional CRUD, and the riskiest backend pieces were spiked. Settle the schema decisions first and check the untested shadcn setup.

## Open Questions for the User

**Before phase 1**
1. Which AI clients must connect first, and from where? Claude Code works on a LAN with a token. Hosted Claude needs public HTTPS. ChatGPT needs OAuth.
2. Should deletes go to a restorable trash, and may permanent deletion be limited to the web UI?
3. For "where I left off", do you want a dated update log, one editable status note, or automatic activity with optional notes?
4. Are the proposed purchase states right (Needed, Picked, Ordered, Received, Cancelled; Active for subscriptions)?
5. Should prices be one all-in amount, or list shipping and tax separately? Are monthly and yearly billing enough?
6. Is one default currency per install enough? *All files that recommend an approach say yes, with a code stored on each amount.*
7. Can a project be completed with open tasks or purchases? *FEATURES and PITFALLS recommend yes with a warning; ARCHITECTURE agrees for tasks.*

**Before phase 2**

8. Can tasks be completed inside a dependency-blocked project? This sets the cycle rule (disagreement 1).
9. To get past a dependency, remove it, or waive it with a recorded reason?
10. Should an undelivered purchase block anything automatically? *Recommended: no; use a linked task or manual block.*
11. Do tasks need dependencies of their own? *Recommended: not in v1.*

**Before phase 3**

12. One Trilium note per project, or several? Answering before phase 1 avoids a possible schema change.
13. Which Trilium version do you run, and do your notes use included notes, Mermaid, math or other special types?
14. Is storing a full-access Trilium token acceptable? No read-only option was found.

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

**Not tested by anyone:** a live Trilium server, any real AI client, shadcn components, arm64, the MCP OAuth flow, and production image size (the unoptimized spike image was 505 MB). The domain model, cycle query and state rules are designs, not running code.

### Gaps to Address

- **Hosted Claude with a static token:** official docs say it works on all plans, while other sources say beta or unsupported. STACK and ARCHITECTURE rate it MEDIUM. Prove it with the phase 1 probe if that client matters.
- **Trilium formats:** check links, images and embeds against real notes at the start of phase 3.
- **Trash and dependencies:** no file fully defines how trashed items affect dependents, or restore after links change. Write this into the phase 2 rule table.
- **Search design:** listed as v1 by FEATURES but not designed by ARCHITECTURE. Decide the approach in phase 1 planning.
- **Sub-path hosting:** PITFALLS says to decide and document whether it is supported.
- **Unreviewed:** the user's budgeting app and its MCP output format; Leantime, Planka and Plane in detail.

## Sources

Aggregated from the four research files, which hold the complete lists. This synthesis did no new research.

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
