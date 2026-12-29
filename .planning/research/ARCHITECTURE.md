# Architecture Research

**Domain:** Self-hosted, single-user project tracker with a web UI and an MCP server
**Researched:** 2026-12-29
**Confidence:** HIGH on MCP and Trilium facts (official docs and source); MEDIUM on the domain model, which is design judgment, not something sources settle

## Recommendation in Brief

Build one process with one database. The web API and the MCP endpoint are two thin adapters that call the same in-process services. Rules live only in the services.

The five decisions that matter most:

1. **Blocked is computed, never stored.** Store the lifecycle, an archive timestamp and a manual block reason. Derive Blocked on read. Unblocking and re-blocking on reopen then need no code.
2. **Cycle checks treat a task dependency as a dependency on that task's project.** This is simple, and correct if tasks in a dependency-blocked project cannot be completed.
3. **MCP runs in the same server at `/mcp`**, stateless, and never goes through the web API.
4. **The browser uses a session cookie; MCP uses a revocable access token.** Both resolve to the same `Actor`.
5. **Trilium is optional at runtime.** Notes are cached, and a Trilium outage never breaks a project page or an MCP call.

## Standard Architecture

### System Overview

```
   Browser                                 AI assistant
      │ session cookie                          │ bearer token
┌─────┼─────────────────────────────────────────┼──────────────┐
│     ▼              ADAPTERS (thin)            ▼              │
│  ┌──────────────────────┐        ┌──────────────────────┐    │
│  │ Web UI + web API     │        │ MCP endpoint (/mcp)  │    │
│  └──────────┬───────────┘        └──────────┬───────────┘    │
│             └────────► Actor + input ◄──────┘                │
├──────────────────────────────┼───────────────────────────────┤
│                    SERVICES  ▼  (all rules)                  │
│  ┌────────────┐ ┌──────────────┐ ┌───────────┐ ┌──────────┐  │
│  │ Projects & │ │ Tasks &      │ │ Overview  │ │ Project  │  │
│  │ dependency │ │ purchases    │ │ queries   │ │ notes    │  │
│  └─────┬──────┘ └──────┬───────┘ └─────┬─────┘ └──┬────┬──┘  │
│        └── pure rules: status, transitions, cycles│    │     │
├────────────────────────┬──────────────────────────┘    │     │
│  ┌─────────────────────▼──────────────┐  ┌─────────────▼──┐  │
│  │ Database (data, sessions, tokens,  │  │ Trilium client │  │
│  │ activity log, note cache)          │  │ (read-only)    │  │
│  └────────────────────────────────────┘  └───────┬────────┘  │
└──────────────────────────────────────────────────┼───────────┘
                                                   ▼
                                          Trilium ETAPI (HTTP)
```

### Component Responsibilities

| Component | Owns | Talks to | Must not |
|-----------|------|----------|----------|
| Web UI | Presentation, navigation | Web API | Decide whether a transition is legal |
| Web API | HTTP parsing, session auth, CSRF, error-to-status mapping | Services | Touch the database |
| MCP adapter | Tool schemas, token auth, error-to-tool-result mapping | Services | Touch the database or call the web API |
| Auth | Password check, sessions, access tokens; produces `Actor` | Database | Know about projects |
| Services | Transactions, rules, activity logging | Rules, database, Trilium client | Know about HTTP or MCP |
| Rules | Effective status, allowed transitions, cycle check | Nothing (pure functions) | Do I/O |
| Overview queries | Project summary, cost totals, cross-project purchase list | Database, rules | Write |
| Trilium client | ETAPI calls, timeouts | Trilium | Write to Trilium |
| Note renderer | Rewrite links, sanitize HTML | Nothing (pure function) | Fetch |

## Recommended Project Structure

Folder names are illustrative; adapt them to the chosen stack.

```
src/
├── domain/        # Pure rules: status, transitions, cycle check, domain errors
├── services/      # Use cases; each write is one transaction
├── db/            # Schema, migrations, queries
├── integrations/
│   └── trilium/   # ETAPI client, link rewriting, sanitizing
├── auth/          # Sessions, access tokens, Actor
├── web/           # Web API routes and UI
├── mcp/           # Tool definitions and handlers
└── main           # Config, wiring, one HTTP listener
```

- **`domain/` is separate from `services/`** so the state machine and cycle check can be tested exhaustively without a database.
- **`web/` and `mcp/` are siblings.** Neither imports the other or `db/`. Enforce this with an import lint rule if the stack has one.

## Data Model

```
category 1──* project 1──* task *──0..1 purchase *──1 project
                 │
                 └──* dependency ──► project  OR  task (in another project)
```

| Table | Key fields | Notes |
|-------|------------|-------|
| `categories` | name, position | Refuse to delete one that still has projects |
| `projects` | category_id, title, description, priority, `lifecycle`, `completed_at`, `archived_at`, `manual_block_reason`, `manual_blocked_at`, `trilium_note_id` | `lifecycle` is `planning`, `in_progress` or `completed` |
| `tasks` | project_id, title, notes, `done_at`, position, `purchase_id` (nullable) | The linked purchase must belong to the same project |
| `purchases` | project_id, name, url, `price_minor`, `currency`, quantity, `billing_period` (one-time, monthly, yearly), priority, `status`, `requirements`, `picked_at`, `purchased_at` | `status` is `planned`, `ordered`, `received` or `cancelled` |
| `dependencies` | project_id, `depends_on_project_id`, `depends_on_task_id` | Exactly one target is set |
| `activity` | at, actor user, channel (web or MCP), token_id, entity, action, detail JSON | Written in the same transaction as the change |
| `users`, `sessions`, `api_tokens` | password hash; hashed session ID; hashed token, name, last_used_at, revoked_at | One user row in v1 |
| `note_cache` | note_id, title, type, raw content, `blob_id`, fetched_at, last_error | Safe to delete at any time |

Design notes:

- **Money** is integer minor units plus a currency code. An unknown price is null, not zero, and totals report how many items are unpriced. Never add different currencies or mix recurring with one-time costs into one number.
- **`requirements` is plain text on the purchase**, captured with the pick. If the pick changes, the activity log holds the old values. No separate research tables, matching the out-of-scope list.
- **Task-to-purchase is one nullable column**, not a join table: a task refers to at most one purchase, and several tasks can share one. The link does not change either item's status automatically.
- **One Trilium note per project**, as one column. Move to a table only if multiple notes are requested.
- **Dependencies use two nullable foreign keys with a check constraint**, rather than a `target_type` + `target_id` pair, so the database enforces that targets exist.
- **Depending on a purchase is not supported.** Depend on a task linked to it.

```sql
CREATE TABLE dependencies (
  id                    INTEGER PRIMARY KEY,
  project_id            INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  depends_on_project_id INTEGER REFERENCES projects(id) ON DELETE RESTRICT,
  depends_on_task_id    INTEGER REFERENCES tasks(id)    ON DELETE RESTRICT,
  CHECK ((depends_on_project_id IS NULL) <> (depends_on_task_id IS NULL)),
  UNIQUE (project_id, depends_on_project_id),
  UNIQUE (project_id, depends_on_task_id)
);
```

## State Machine

### Stored versus shown

The user sees five states. Only three facts are stored: `lifecycle`, `archived_at` and `manual_block_reason`. The shown status takes the first match:

| Order | Condition | Shown status |
|-------|-----------|--------------|
| 1 | `archived_at` is set | Archived |
| 2 | `lifecycle` is `completed` | Completed |
| 3 | A manual reason is set, or any dependency is unfinished | Blocked |
| 4 | Otherwise | Planning or In Progress, from `lifecycle` |

Always return `lifecycle` and the blocker list alongside the shown status. The user's budget question asks about "planned or In progress projects", and a Planning project that is blocked must still be findable as planned.

A dependency is **finished** when its project's `lifecycle` is `completed`, or its task has `done_at` set. Archiving is separate on purpose: a completed-then-archived project still satisfies its dependents, while an abandoned one does not.

Only direct dependencies need checking. If A needs B and B needs C, A waits on B whatever C is doing. The status is therefore one non-recursive query.

### Transitions

| Action | Allowed when | Effect |
|--------|--------------|--------|
| Start | Planning, not blocked | `lifecycle = in_progress` |
| Complete | Planning or In Progress, not blocked | `lifecycle = completed`; clears nothing else |
| Back to planning | In Progress | `lifecycle = planning` |
| Reopen | Completed | `lifecycle = in_progress`, then status is derived |
| Block manually | Not completed or archived; reason required | Sets the reason |
| Clear manual block | Manual reason set | Clears the reason; dependency blocks remain |
| Archive | Any unarchived state, even blocked | Sets `archived_at` |
| Unarchive | Archived | Clears `archived_at`; the earlier state returns |

- **Blocked is not a settable state.** "Set to Blocked" means "add a manual reason". "Unblock" on a project with unfinished dependencies returns an error naming them.
- **Both kinds of block can apply at once.** Clearing one leaves the other.
- **Archived projects are read-only** until unarchived.
- **Completing with open tasks** should succeed and return a warning with the count. Forcing every task closed is the kind of strictness the user disliked in the earlier tool.

### What a block stops

The requirement says "blocked work cannot be started or completed". Recommended reading:

| Action in a blocked project | Dependency block | Manual block |
|-----------------------------|------------------|--------------|
| Start or complete the project | Refused | Refused |
| Mark a task done | Refused | Allowed |
| Add or edit tasks, purchases, notes | Allowed | Allowed |
| Order or receive a purchase | Allowed | Allowed |

A manual block such as "waiting on shipping" should not freeze unrelated tasks. Purchases stay open because buying ahead is normal. **Confirm this table with the user before building it**; it also determines the cycle rule below.

### Reopening a finished dependency

Reopening is always allowed and changes only the reopened item. Because Blocked is derived:

| Dependent's state | Result |
|-------------------|--------|
| Planning or In Progress | Shows Blocked immediately; returns to its earlier state when the dependency finishes again |
| Completed | Stays Completed, with an "unfinished dependency" flag |
| Archived | No change |

Do not cascade reopening into completed projects; that would rewrite a durable record. The service returns the affected projects so the UI and the AI can report them.

The same calculation covers adding a dependency to an In Progress project, unchecking a task and archiving an unfinished dependency. In that last case, dependents stay blocked and the blocker reads "archived, unfinished" so the user can remove the dependency.

### Cycle detection

Run the check when adding a dependency **and when moving a task to another project**, since the move changes which project the edge points to.

Treat every dependency as project-to-project, mapping a task target to its owning project. Reject self-dependencies, then ask whether the target can already reach the source:

```sql
WITH RECURSIVE
edges(src, dst) AS (
  SELECT d.project_id, COALESCE(d.depends_on_project_id, t.project_id)
  FROM dependencies d LEFT JOIN tasks t ON t.id = d.depends_on_task_id
),
reach(id) AS (
  SELECT :target_project
  UNION                       -- not UNION ALL: guarantees termination
  SELECT e.dst FROM edges e JOIN reach r ON e.src = r.id
)
SELECT 1 FROM reach WHERE id = :source_project;
```

SQLite's documentation recommends `UNION` over `UNION ALL` for this reason. With a few hundred projects, loading all edges and searching in application code works equally well and makes it easier to return the path.

**Why mapping tasks to projects is right here:** if project A needs task T in B, and B needs A, then T cannot be completed while B is dependency-blocked, so this is a true deadlock. If the user decides tasks in blocked projects *can* be completed, that arrangement becomes legitimate and the check must keep tasks as separate nodes. Settle the two questions together.

Run the check and the insert in one write transaction. On SQLite use `BEGIN IMMEDIATE`, so a browser write and an MCP write cannot each pass the check and together form a cycle. The error should name the loop: "Rack → Network → Rack".

### Deleting

MCP has full delete rights by the user's decision, so make deletion safe in the service:

- Refuse to delete a project or task that others depend on, listing the dependents, unless the caller explicitly asks to remove those dependencies too. Otherwise a delete silently unblocks work.
- Deleting a purchase clears `purchase_id` on its tasks.
- Store a JSON snapshot of deleted rows in `activity`. This gives a recovery path without soft-delete filters in every query.

## Architectural Patterns

### Pattern 1: One service layer, two adapters

**What:** Every operation is a service function taking `(actor, input)`. Adapters authenticate, parse, call one service function and format the result.
**When to use:** All reads and writes.
**Trade-offs:** Slight ceremony for trivial CRUD, in exchange for identical rules on both sides.

```typescript
// services/projects — the only place that can complete a project
function completeProject(actor: Actor, id: ProjectId): ProjectView {
  return db.writeTransaction((tx) => {
    const project = tx.getProject(id);              // throws NotFound
    const blockers = tx.getUnfinishedDependencies(id);
    assertCanComplete(project, blockers);           // pure rule, throws Blocked
    tx.setLifecycle(id, "completed");
    tx.logActivity(actor, "project.completed", id);
    return tx.getProjectView(id);
  });
}
```

Share the input schemas as well as the functions, so limits such as "reason is required" match on both sides. Tools need not mirror web routes one for one.

### Pattern 2: Typed domain errors, translated at the edge

**What:** Services raise a small set of errors with a stable code, a readable message and details. Each adapter maps them.

| Domain error | Web API | MCP |
|--------------|---------|-----|
| `not_found` | 404 | Tool result, `isError: true` |
| `invalid_input` | 422 | Tool result, `isError: true` |
| `blocked`, `cycle`, `has_dependents`, `invalid_transition` | 409 | Tool result, `isError: true`, with blockers or path |
| Unexpected | 500, no details | JSON-RPC error, no details |

The MCP spec says business-logic and validation errors belong in tool results so the model can correct itself; protocol errors are for things like unknown tools.

### Pattern 3: Task-shaped MCP tools

**What:** Design tools around questions and actions, not tables.
**Trade-offs:** Less uniform than CRUD, but fewer calls and less model error.

- **Read:** `list_categories`, `list_projects`, `get_project` (everything needed to resume), `list_purchases` (cross-project), `get_project_note`
- **Write:** create, update and delete for each entity; `set_project_state`; `block_project` and `unblock_project`; `add_dependency` and `remove_dependency`

`list_purchases` answers the motivating budget question in one call. Each row needs price, currency, billing period, purchase status and priority, plus the project's title, priority, lifecycle, shown status and blockers.

Return structured content with a text copy, as the spec advises. Mark read tools `readOnlyHint` and deletes `destructiveHint`; these are hints to the client, not enforcement.

### Pattern 4: Partial updates

**What:** Updates change only the fields sent.
**Why:** The browser and an AI may edit the same project. Full-object saves from a stale page would silently undo the AI's work. Refetching when the browser tab regains focus is enough for v1; live push is unnecessary.

## Trilium Integration

### Verified facts

- `GET /etapi/notes/{noteId}` returns metadata including `type`, `mime`, `isProtected`, `utcDateModified` and `blobId`, documented as effectively a content hash.
- `GET /etapi/notes/{noteId}/content` returns the content. The server sends no-store cache headers, so compare `blobId` rather than relying on HTTP caching.
- Protected notes return `400 NOTE_IS_PROTECTED`.
- Text notes are HTML with relative references: `api/attachments/{id}/image/...`, `api/images/{noteId}/...` and internal links such as `#root/.../{noteId}`. Embedded notes appear as elements with class `include-note` and a `data-note-id`.
- ETAPI tokens stay valid until deleted. I found no read-only token option, so treat the token as granting full access to the user's notes.

### Flow

```
Open project page
   ├─► project data from the database ──► renders immediately
   └─► note panel requests /projects/{id}/note
          │
          ▼
       cache fresh (about 60 s)? ── yes ─────────────► render
          │ no
          ▼
       GET note metadata (short timeout)
          ├─ blobId unchanged ─► update fetched_at ──► render
          ├─ changed ─► GET content ─► save ─────────► render
          └─ failed ─► cached copy + "last synced" ──► render
                       (no copy: message + link)

render = rewrite links ─► sanitize (last) ─► HTML
```

### Rules

- **Configuration:** Trilium's internal URL, optional public URL for links, and token come from environment variables. The token never reaches the browser, logs or MCP output.
- **Accept only a note ID.** If the user pastes a Trilium URL, extract the ID and discard the host. Requests go only to the configured server, which prevents the app being used to reach other internal services.
- **Sanitize on the server with a maintained allowlist sanitizer**, as the final step. Trilium's own sanitizer describes itself as mainly protection on import, so do not assume stored content is clean. Drop scripts, event handlers, forms, iframes and inline styles. Add a Content Security Policy as a second layer.
- **Cache raw content, sanitize on render.** A sanitizer fix then applies at once. Never expose the raw column through any API.
- **Images go through an app route**, since the browser has no Trilium token. Serve an image only if the project's cached note references it, allow raster image types only, and send `nosniff`.
- **Internal links** become links to Trilium's public URL. **Embedded notes** become an "Open in Trilium" link; do not fetch them recursively.
- **Support `text` notes first.** Other types show the title and a link. Math and Mermaid may appear as source text in v1.
- **MCP:** `get_project` returns the note's ID and title only. `get_project_note` returns its content as text, labelled as note content. Notes can contain pasted web text, so the assistant should treat it as data.

## Authentication

| | Browser | MCP |
|---|---------|-----|
| Credential | Password, then an opaque session cookie | Access token in `Authorization: Bearer` |
| Stored as | Password: slow password hash. Session ID: hashed | Hash of a long random token, shown once |
| Revoked by | Logout, password change | Per-token revoke in settings |
| Extra checks | CSRF defense; `HttpOnly`, `SameSite=Lax`, `Secure` on HTTPS | `Origin` validation |

- `/mcp` accepts only tokens; web routes accept only cookies. This prevents a web page from driving MCP with the user's session.
- The first run creates the single account, through environment variables or a one-time setup token. An open setup page would let whoever arrives first claim the install.
- Rate-limit login attempts.
- Use one named token per assistant, so activity shows which one made a change.
- A configured public base URL supports origin checks and links behind a reverse proxy.

### Access tokens now, OAuth later if needed

The MCP spec makes authorization optional but says HTTP servers *should* follow its OAuth profile. A static token does not, but it is widely supported and far simpler:

| Client | Static token | Source confidence |
|--------|--------------|-------------------|
| Claude Code | Yes, `--header` | HIGH, official docs |
| Claude web, desktop and mobile connectors | Yes, per current official docs on all plans; several third-party guides still say beta or unsupported | MEDIUM |
| Cursor, VS Code | Yes | MEDIUM, third-party |
| ChatGPT | No, OAuth or no auth | MEDIUM, third-party |

Claude's hosted connectors connect from Anthropic's cloud, so they need an internet-reachable server whatever the auth method. A LAN-only install works with clients running on the LAN.

If ChatGPT or multi-user access becomes a requirement, add OAuth in front of the same token-to-`Actor` step, preferably through an identity provider. Services do not change.

### MCP protocol version

The current revision, 2026-07-28, removed sessions and the GET stream: each call is an independent POST. This suits the design, since every request authenticates and runs alone. Clients on 2025-11-25 or earlier expect an `initialize` handshake, and fail against a modern-only server. **Require an SDK that handles both eras** instead of implementing the protocol by hand. Skip stdio unless a needed client lacks HTTP support.

## Leaving Room for Multi-User

Do now, because each is cheap and awkward to add later:

- A real `users` table, with sessions and tokens belonging to a user
- `Actor { userId, channel, tokenId }` as the first argument to every service
- All data access through services, giving permission checks one place to go
- The acting user recorded in `activity`

Do not build now:

- Roles, permissions, teams, invitations or a `can()` function that always returns true
- `owner_id` or `workspace_id` on every table. With one user, a later migration can assign all existing rows to that user
- Per-user Trilium credentials. This is a known later change, contained in the Trilium integration

Avoid anything that assumes one user in the wrong place, such as a password in config that is checked directly in route handlers.

## Data Flow

### Key flows

1. **Browser write:** form → web API (session, CSRF) → service → transaction (load, check rules, write, log) → updated view → UI.
2. **MCP write:** tool call → `/mcp` (token, origin) → *same service* → *same transaction* → structured result, or an error listing blockers.
3. **Finish a dependency:** set `done_at` or `completed` → nothing else is written → dependents compute as unblocked on the next read. The response includes newly unblocked projects.
4. **Return to a project:** the overview query combines lifecycle, blockers, open tasks, purchases, spent and remaining cost, and recent activity. The note loads separately.
5. **Budget question:** the AI calls the budget app's MCP and `list_purchases` here, and combines them itself. The two servers never communicate.

Dependencies point one way: adapters → services → rules and database. Nothing in services calls back into an adapter.

## Suggested Build Order

Three phases fit coarse granularity:

| Phase | Contents | Why here |
|-------|----------|----------|
| **1. Core tracker** | Schema and migrations, service layer, `Actor`, login, categories, projects, tasks, purchases, task-purchase link, lifecycle and manual block, activity log, web UI, container image | "Everything in one place" is what the user said would drive adoption. This phase is usable alone |
| **2. Dependencies and MCP** | Dependencies, derived Blocked, cycle check, reopen and delete rules, full project overview; then access tokens and all MCP tools | MCP should expose finished rules, not change its contract as they arrive |
| **3. Trilium and release** | ETAPI client, cache, sanitizer, image route, note panel, `get_project_note`; backup and install docs | Fully isolated, with nothing depending on it |

```
schema ─► services + Actor ─► web UI ─► dependencies ─► MCP tools
                 │                                         │
                 └────────► Trilium client ─► note panel ──┴─► get_project_note
```

- **Fix in phase 1 even though used later:** the shown-status function, `lifecycle` separate from `archived_at`, `Actor`, and domain error codes. Changing these later touches everything.
- **Phase 2 can be split** into dependencies and MCP if four phases are preferred.
- **Phases 2 and 3 can swap** without rework.
- **Test the shared-rules promise directly:** run the same rule scenarios through the web API and MCP and compare error codes.

## Scaling Considerations

| Scale | Approach |
|-------|----------|
| One user, hundreds of projects | One process, one embedded database file, status computed on read |
| A household or small team | Same design plus permissions; add indexes on foreign keys |
| Beyond that | Not a goal. Consider a client-server database first |

**First likely bottleneck:** loading blockers with one query per project in the list view. Fetch them for the whole list in one query. **Second:** slow Trilium responses, already isolated by the cache and separate loading.

## Anti-Patterns

### Storing Blocked as a status
**What people do:** Set `status = 'blocked'` and update dependents whenever something finishes.
**Why it's wrong:** The earlier state is lost, and every missed path (reopen, delete, move, archive) leaves projects stuck.
**Do this instead:** Derive it on read.

### MCP as a client of the web API
**What people do:** Run a separate MCP process that calls REST endpoints.
**Why it's wrong:** Two deployables, two auth hops, and errors flattened to status codes.
**Do this instead:** Mount MCP in the same server and call services directly.

### Rules in the UI or tool descriptions
**What people do:** Disable the Complete button, or tell the model not to complete blocked projects.
**Why it's wrong:** Neither is enforcement.
**Do this instead:** Enforce in the service. The UI may use the returned blockers to disable buttons as a courtesy.

### Rendering Trilium in an iframe or fetching it from the browser
**What people do:** Embed Trilium, or call ETAPI from client code.
**Why it's wrong:** It exposes a powerful token or depends on a second login, and fails when Trilium is down.
**Do this instead:** Fetch, sanitize and cache on the server.

### Event bus, job queue or plugin system
**What people do:** Add infrastructure to propagate status and sync notes.
**Why it's wrong:** Derived status needs no propagation, and notes refresh when viewed.
**Do this instead:** Use plain function calls. v1 needs no background worker.

## Integration Points

| Service | Pattern | Watch for |
|---------|---------|-----------|
| Trilium ETAPI | Server-side reads, cached by `blobId` | Protected and deleted notes, relative image URLs, timeouts |
| MCP clients | HTTP POST to `/mcp` with a token | Two protocol eras, ChatGPT needing OAuth, cloud clients needing public access |
| Budget app MCP | None; the AI combines both | Clear currency and billing period in output |
| Reverse proxy | Optional TLS in front | Configured public URL, trusted proxy headers |

## Open Questions

1. **Can tasks be completed in a dependency-blocked project?** Recommended: no. This decides the cycle rule, so settle it before planning phase 2.
2. **Can a project be completed with open tasks?** Recommended: yes, with a warning.
3. **Which AI clients must connect, and from where?** ChatGPT requires OAuth; hosted Claude requires public reachability.
4. **Is one Trilium note per project enough?** Assumed yes from the requirement's wording.
5. **Which Trilium version does the user run?** I checked the current source (latest release v0.109.0). Test link and embed formats against real notes in phase 3.

## Sources

**Official documentation and source (HIGH)**
- MCP 2026-07-28: [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http), [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), [Versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning)
- Trilium: [ETAPI guide](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi), [ETAPI reference](https://docs.triliumnotes.org/user-guide/advanced-usage/etapi/api-reference), [source](https://github.com/TriliumNext/Trilium) (`etapi/notes.ts`, `services/notes.ts`, `services/sanitizer.ts`, `share/content_renderer.ts`)
- SQLite: [WITH clause](https://www.sqlite.org/lang_with.html), [Transactions](https://www.sqlite.org/lang_transaction.html)
- OWASP: [CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [MCP Security](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html)
- Claude: [Connector authentication](https://claude.com/docs/connectors/building/authentication), [Claude Code MCP](https://code.claude.com/docs/en/mcp)

**Third-party (MEDIUM)**
- Client support: [Generator Labs](https://docs.generatorlabs.com/mcp/configuration/), [AlertMCP](https://www.alertmcp.com/blog/remote-mcp-server), [HeyMCP](https://docs.heymcp.dev/clients/overview)

**Not found:** Vendor documentation on how Jira, Linear or Asana treat dependents when a blocker is reopened. The reopen rules here are reasoned from this project's requirements, not copied from an established tool.

---
*Architecture research for: self-hosted project tracker with web UI and MCP server*
*Researched: 2026-12-29*
