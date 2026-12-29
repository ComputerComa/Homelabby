# Feature Research

**Domain:** Self-hosted personal project tracker with first-class purchases, enforced dependencies and an MCP server
**Researched:** 2026-12-29
**Confidence:** MEDIUM (product behaviour comes mostly from official docs and repos; the table stakes / differentiator split is judgement)

## Key Takeaways

1. **The gap is real.** No tool examined combines projects, purchases and enforced dependencies. Task tools have no purchase object. Wishlist and subscription tools have no projects or tasks.
2. **Having an MCP server is no longer a differentiator.** Vikunja (2.7.0+), Trilium (0.103.0+), Todoist, Linear, Plane and YNAB all ship one. What can differ is the *shape*: one call that returns a project's whole context, and a cross-project purchase query with price, priority and blocked state.
3. **Enforced blocking is the sharpest difference from Vikunja.** Vikunja's relations are descriptive only. Users have asked for enforcement since 2022, the issue is still open, and an implementing PR was closed unmerged in August 2026.
4. **"Where I left off" needs its own record.** Descriptions get overwritten and task lists don't explain themselves. Linear's pattern fits: a dated update log, with the newest entry on the project overview.
5. **Subscriptions and one-time purchases need different fields and end states.** A subscription is never "received and finished", and its cost must not be added to one-time costs as a single number.

## Features by Product Area

Class: **TS** = table stakes, **D** = differentiator, **Opt** = common elsewhere but optional here.
"Req" marks features already in PROJECT.md's Active requirements.

### 1. Projects

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Categories: create, rename, reorder, delete | TS | LOW | Yes | Flat list. Decide what happens to projects when a category is deleted (refuse, or move to "Uncategorized") |
| Project create/edit with title and Markdown description | TS | LOW | Yes | Markdown suits both the UI and AI writing. Vikunja stores HTML and had to add Markdown conversion for assistants |
| States: Planning, In Progress, Blocked, Completed, Archived | TS | MEDIUM | Yes | See "Project state model" below |
| Archive hides from normal views, restorable | TS | LOW | Yes | Vikunja also makes archived projects read-only |
| Project overview: status, latest update, blockers, open tasks, purchases, costs | D | MEDIUM | Yes | This page *is* the core value. Build it as a page, not a set of tabs that hide the answer |
| Project update log ("where I left off") | D | LOW-MEDIUM | Implied | Dated entries, newest shown first on the overview. Writable from UI and MCP |
| Cost summary: spent, still to buy, recurring | D | MEDIUM | Yes | Three figures, never one blended total. Show how many items have no price |
| Project priority | TS | LOW | Implied | PROJECT.md requires priority in MCP data but doesn't say on what. Recommend both projects and purchases |
| Automatic activity history (state changes, purchases, price edits) | Opt | MEDIUM | No | Supports the "durable record" goal and makes AI edits visible. Cheap if designed in early, awkward later |
| Sub-projects | Opt | MEDIUM | No | Vikunja has them. Categories plus dependencies cover the stated need |
| Labels/tags, templates, duplicate project | Opt | LOW-MEDIUM | No | Defer |

### 2. Tasks

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Create, edit, complete, reopen, delete | TS | LOW | Yes | Completing should be one click from the project page |
| Notes on a task | TS | LOW | Implied | Where a call's outcome or a finding gets recorded |
| Manual ordering | TS | LOW | No | Expected in any task list |
| Link a task to a purchase | D | LOW | Yes | Show the link from both sides |
| Due date | Opt | LOW | No | Universal in task tools, but not requested. Cheap as a plain optional field |
| Task priority | Opt | LOW | No | Project and purchase priority matter more for the AI use case |
| Subtasks, repeating tasks, reminders, assignees | Opt | MEDIUM-HIGH | No | Leave out of v1. Assignees have no meaning with one user |

### 3. Purchases

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Name, link, price, quantity, notes | TS | LOW | Yes | Quantity isn't in PROJECT.md, but drives and cables make it necessary for correct totals |
| Purchase states | TS | LOW-MEDIUM | Yes | See "Purchase model" below |
| Priority | TS | LOW | Yes | Near-universal in the wishlist tools examined |
| Requirements at time of pick | D | LOW | Yes | No examined tool records this. Closest is a "reason for wanting" field |
| Expected price vs price actually paid | TS | LOW | Partial | Needed for "what it has cost and will cost" |
| One-time vs subscription with billing cycle | D | MEDIUM | Yes | Usually split across two apps (a wishlist and Wallos) |
| Cross-project purchase list with filters and sort | D | MEDIUM | Implied | "Everything I still need to buy." Same query serves the AI budget question |
| Vendor/store, ordered date, received date | TS | LOW | Partial | Part of the durable record. Dates can be set automatically on state change |
| Order number, tracking link, warranty expiry | Opt | LOW | No | Homebox covers warranty. A notes field is enough for v1 |
| Price "last checked" date | D | LOW | No | Lets the user or AI judge whether a price is stale without any scraping |
| Fill in title/price/image from URL | Opt | HIGH | No | Common in wishlist apps, unreliable by their own admission. The AI can do this over MCP |
| Receipt or image attachments | Opt | MEDIUM | No | Brings file storage and backup work. Defer |

### 4. Dependencies

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Project depends on project | TS | MEDIUM | Yes | |
| Project depends on a task in another project | D | MEDIUM | Yes | Mixed-type edges are unusual. Vikunja relations are task-to-task |
| Hard enforcement on start and complete | D | MEDIUM | Yes | Must sit in shared logic so the UI and MCP cannot differ |
| Automatic Blocked and unblock | D | MEDIUM-HIGH | Yes | Must also react to reopening, deleting and archiving the thing depended on |
| Manual block with reason | D | LOW | Yes | Independent of automatic blocking; clearing one must not clear the other |
| Cycle prevention | TS | MEDIUM | Implied | Required once anything acts on "blocked". Must handle task to parent project edges |
| "Blocked by" and "Blocks" shown on both sides | TS | LOW | Implied | Vikunja shows the inverse relation automatically |
| "What can I work on now?" filter | D | LOW | No | Repeatedly requested by Vikunja users. Cheap once blocked is computed |
| Clear refusal message naming the blockers | TS | LOW | Implied | Essential for MCP: the AI needs to know what to do next |
| Dependency graph view | Opt | HIGH | No | Lists on both sides are enough at personal scale |

### 5. Planning Docs (Trilium)

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Trilium connection settings with a test button | TS | LOW | Implied | Server URL and ETAPI token, held server-side only |
| Attach a note by pasted URL or note ID | TS | LOW | Yes | |
| Attach by searching note titles | D | LOW-MEDIUM | No | ETAPI supports note search. Much nicer than copying IDs |
| Render text notes read-only | TS | MEDIUM | Yes | ETAPI returns stored HTML, which must be sanitized |
| Images inside notes | TS | MEDIUM | Implied | Need the authenticated API, so the server must fetch and serve them |
| "Open in Trilium" link | TS | LOW | No | Natural companion to read-only |
| Clear states: unreachable, deleted, protected, unsupported type | TS | LOW | No | The project page must still load when Trilium is down |
| Multiple notes per project | Opt | LOW | Unclear | PROJECT.md says "a Trilium note". Modelling it as a list costs little |
| Last-good cached copy when Trilium is down | D | MEDIUM | No | Useful for a durable record, but adds staleness and storage questions. v1.x |
| Included notes, internal links, math, Mermaid, code highlighting | Opt | MEDIUM-HIGH | No | Degrade to a plain link or source text first |

Rendering facts that affect scope:
- Text notes are CKEditor HTML with Trilium-only elements such as admonitions, so plain HTML output will look incomplete without some styling.
- An "include note" is a reference, not inlined content. Rendering it takes further fetches and loop protection.
- ETAPI refuses the content of protected notes (`NOTE_IS_PROTECTED`).
- Canvas, mind map and similar note types are not HTML. Support text (and probably Markdown/code) and link out for the rest.

### 6. MCP

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Read and write for categories, projects, tasks, purchases | TS | MEDIUM | Yes | Including deletes, per the user's decision |
| HTTP endpoint with bearer token, token created in the UI | TS | MEDIUM | Implied | Matches Vikunja and Trilium. Vikunja also shows copy-paste client setup |
| Search across everything | TS | MEDIUM | Implied | Lets the AI find things without listing them all |
| Partial updates | TS | LOW | Implied | Full-replace updates are a known footgun in community Vikunja servers |
| Filters, pagination, compact results | TS | LOW-MEDIUM | Implied | Several community servers strip Vikunja's payloads because they waste context |
| Read-only / destructive tool hints | TS | LOW | No | Lets the client auto-run reads and ask before deletes |
| Single-call project context | D | LOW-MEDIUM | Yes | Status, latest update, blockers, tasks, purchases, costs |
| Cross-project purchase query for budgeting | D | LOW-MEDIUM | Yes | The motivating example. See "MCP tool surface" |
| Write a project update | D | LOW | No | AI records "where we left off" at the end of a session. Strong fit for how the user works |
| Read an attached Trilium note as Markdown | D | MEDIUM | No | Trilium has its own MCP, so at minimum return the note ID and title |
| Read-only token option | Opt | LOW-MEDIUM | No | Vikunja and YNAB offer it. Not needed for one trusted user |
| Prompts/skills (weekly review, brain dump) | Opt | LOW | No | Vikunja and Todoist publish these. Add once real usage shows patterns |

### 7. Interface

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Persistent sidebar: categories with their projects | TS | MEDIUM | Yes | The part of Vikunja the user asked for. Show state at a glance and allow collapsing |
| Fast interactions | TS | MEDIUM | Yes | Vikunja advertises under 100 ms per interaction. A useful target |
| Home page: in progress, blocked, recently touched, to buy | D | MEDIUM | Implied | Answers "where was I?" across projects |
| Global search over projects, tasks, purchases, updates | TS | MEDIUM | Implied | Not in PROJECT.md explicitly, but "I forgot what I already found" can't be solved without it |
| Ctrl/Cmd+K jump menu | D | LOW-MEDIUM | No | Vikunja has one. Low cost on top of search |
| Light and dark themes | TS | LOW | No | Standard in this space |
| Usable on a phone | TS | MEDIUM | No | Responsive layout only, no app |
| Favourites/pinned projects | Opt | LOW | No | Vikunja puts them at the top of the sidebar. Good v1.x item |
| Searching Trilium note text | Opt | MEDIUM | No | Search attached note titles only at first |

### 8. Hosting and Access

| Feature | Class | Complexity | Req | Notes |
|---------|-------|------------|-----|-------|
| Container image with a compose example | TS | LOW-MEDIUM | Yes | Fewest moving parts wins. Lightweight peers run as one container |
| Single-user login with first-run setup | TS | MEDIUM | Yes | |
| Password reset route for a locked-out owner | TS | LOW | No | CLI or environment variable is enough |
| Automatic migrations on upgrade | TS | LOW-MEDIUM | No | Others will upgrade without reading notes |
| Backup documentation and data export (JSON) | TS | LOW-MEDIUM | No | A "durable record" needs an exit. Export is standard in peer tools |
| Works behind a reverse proxy | TS | LOW | Implied | Configurable public URL |
| Trilium optional | TS | LOW | Implied | Other homelabbers may not run it |
| OIDC single sign-on | Opt | MEDIUM | No | Popular with homelabbers (Wallos, Homebox, Trilium have it). First thing to add after v1 |
| CSV import, public API docs, webhooks | Opt | MEDIUM | No | Defer |

## Recommended Models

### Project state model

Store the state the user chose, and **compute** Blocked on top of it:

- **Stored:** Planning, In Progress, Completed, Archived, plus an optional manual block reason.
- **Computed:** shown as Blocked when a manual reason is set *or* any dependency is unfinished.
- **Result:** when the last blocker clears, the project returns to Planning or In Progress by itself. If Blocked overwrote the stored state, that information would be lost.

The user still sees the five states they asked for.

| Rule | Recommendation |
|------|----------------|
| Start or complete while blocked | Refuse and name the blockers |
| Dependency on a project is satisfied when | It is Completed. Archiving without completing does not count |
| A finished dependency is reopened | The dependent becomes Blocked again. If it is already Completed, leave it and show a notice |
| The thing depended on is deleted | Require confirmation listing the dependents, then remove the link |
| Bypassing a block | Remove the dependency. No separate override |
| Complete a project with open tasks or purchases | Warn, don't refuse (not specified by the user) |

### Purchase model

**One-time:** Needed -> Picked -> Ordered -> Received, with Cancelled available at any point.
**Subscription:** Needed -> Picked -> Active -> Cancelled.

- *Needed* means the need exists but nothing is chosen, so requirements may be known while link and price are empty.
- *Picked* is the settled item. This is what "next purchase" recommendations draw from.
- *Ordered* matters because "waiting on shipping" is the user's own example of a block.
- *Returned* appears in inventory tools. Leave it out of v1 and use Cancelled with a note.

| Field | One-time | Subscription | Purpose |
|-------|----------|--------------|---------|
| Name, link, vendor, notes, priority | Yes | Yes | Identity and ranking |
| Requirements at pick | Yes | Yes | Trigger for re-research |
| Expected price, currency | Yes | Yes, per cycle | "Will cost" |
| Price checked on | Yes | Yes | Staleness |
| Quantity | Yes | Optional | Totals |
| Actual price paid | Yes | No | "Has cost" |
| Ordered / received dates | Yes | No | Record |
| Billing cycle (every N days/weeks/months/years) | No | Yes | Wallos uses the same cycle + frequency structure |
| Start, next renewal, cancelled dates | No | Yes | Current commitment |

Cost rules:
- Show **Spent** (one-time, paid), **Still to buy** (one-time, not cancelled), and **Recurring** (active and planned, as monthly and yearly).
- Do not claim lifetime subscription spend. Without payment history it would be a guess.
- Use one default currency per install, but store a currency code on each purchase. Never sum different currencies.
- Say plainly whether price includes shipping and tax. One "total expected cost" field is simplest.

**Re-picking:** if requirements change, the old pick is replaced. The full comparison history is out of scope, but an update log entry ("switched from X to Y because Z") keeps the reason.

### MCP tool surface

Advice from Anthropic, AWS and Todoist agrees: design around what the user asks, keep reads and writes separate, return little by default, and make errors actionable. Published size guidance clusters around 15-30 tools at most. Community Vikunja servers run to 52 and 81.

Suggested starting set, about 20 tools:

| Group | Tools |
|-------|-------|
| Read | `get_overview`, `search`, `list_projects`, `get_project`, `list_tasks`, `list_purchases`, `get_planning_note` |
| Create | `create_category`, `create_project`, `add_tasks`, `add_purchases` (last two accept several) |
| Update | `update_category`, `update_project`, `update_task`, `update_purchase` |
| Workflow | `log_project_update`, `add_dependency`, `remove_dependency`, `attach_note`, `detach_note` |
| Delete | `delete_item` (type + ID, marked destructive) |

**Test case, the user's own question** ("what should I prioritize for my next purchase?"): one `list_purchases` call should be enough on this side. Each row needs the purchase's state, price, currency, one-time or recurring, and priority, plus the project's name, state, priority, and whether and why it is blocked. A purchase in a blocked project is not automatically a bad choice, since it may be the thing that unblocks it. Return the facts and let the AI judge.

**Money format:** budgeting MCPs disagree. One Actual Budget server returns integer cents and another returns decimal values. Return an explicit decimal amount with a currency code so the AI can't be off by 100x.

**Deletes:** Vikunja's assistant guidance says never to delete, and one community server disables deletion by default. The user has explicitly chosen full deletes, so keep them, but separate them from updates, mark them destructive, and consider a recoverable trash.

## Feature Landscape

### Table Stakes (Users Expect These)

| Feature | Why Expected | Complexity |
|---------|--------------|------------|
| Category, project and task management | Baseline of every tracker | LOW |
| Purchase with link, price, state, priority | Baseline of every wishlist tool | LOW-MEDIUM |
| Project states and archive | Requested; standard | MEDIUM |
| Dependencies visible from both sides, no cycles | Otherwise blocking can't be trusted | MEDIUM |
| Sidebar navigation, fast pages, dark mode, phone layout | The standard Vikunja set for this user | MEDIUM |
| Global search | The user's core problem is forgetting what they found | MEDIUM |
| Trilium text notes with images | A note without its images looks broken | MEDIUM |
| MCP read/write with token, filters and partial updates | Now normal in this category | MEDIUM |
| Container deployment, login, backup and export | Self-hosting norms | MEDIUM |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity |
|---------|-------------------|------------|
| Purchases as first-class items inside projects | The main gap the user found in Vikunja | MEDIUM |
| Requirements recorded with the pick | Makes re-research possible; not found elsewhere | LOW |
| Enforced dependencies with automatic Blocked | Vikunja, Asana and ClickUp at most warn. OpenProject blocks closing only | MEDIUM-HIGH |
| Project overview answering all four "return" questions | The core value | MEDIUM |
| Update log written by user or AI | Keeps "where I left off" current with little effort | LOW-MEDIUM |
| Cross-project purchase list with blocked context | Powers both "what to buy" and the AI example | MEDIUM |
| One-time and recurring costs side by side | Normally needs two apps | MEDIUM |
| Trilium notes inside the project | No examined tracker offers it | MEDIUM |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Budgets, savings goals, affordability meters | Common in wishlist apps | **Out of scope.** Duplicates the budgeting app | AI combines both MCPs |
| Rejected candidates and comparison history | Feels thorough | **Out of scope.** User wants only the pick and its requirements | Update log entry for a changed pick |
| Editing Trilium notes | Convenient | **Out of scope.** Sync conflicts, second editor | "Open in Trilium" |
| Multiple users, roles, sharing, assignees | Standard in PM tools | **Out of scope for v1** | Single login; keep ownership in the data model |
| Kanban, Gantt, table views | Vikunja has them | Offered and not chosen | One good list per area |
| Quick-add text syntax | Vikunja has it | Offered and not chosen | Short forms, or ask the AI |
| Built-in AI chat or recommendations | Wallos has this | Provider keys and settings, duplicating the user's assistant | MCP |
| Price scraping and price-drop alerts | Attractive for wishlists | Blocked by CAPTCHAs, logins and scripts; endless upkeep | "Price checked on" date; AI refreshes over MCP |
| Notifications and reminders | Standard in task tools | Needs scheduling and delivery channels | Home page shows blocked items and renewals |
| Home inventory (locations, serials, stock) | Next step after "Received" | Different product; Homebox and InvenTree exist | Keep the purchase record |
| Configurable workflows and custom fields | Flexibility | User wants simple; weakens enforcement and AI data quality | Fixed states plus notes |
| Dates-based scheduling between dependencies | Requested in Vikunja | Large rule set with little value for one person | Finish-before-start only |

## Feature Dependencies

```
Login + data model
    └──> Categories ──> Projects ──┬──> Tasks ──────┐
                                   ├──> Purchases ──┴──> Task-purchase link
                                   ├──> Update log
                                   └──> Trilium attachment <── Trilium connection settings

Projects + Tasks ──> Dependencies ──> Cycle check ──> Computed Blocked ──> Enforcement
Projects ──> Manual block ─────────────────────────────────┘

Purchases (type, state, price) ──> Cost summary
Update log + Blocked + Cost summary ──> Project overview ──> Home page
Purchases + Blocked + Priority ──> Cross-project purchase list ──> AI budget question

Shared rules layer ──> Web UI
                  └──> MCP
Search ──> Ctrl+K menu
      └──> MCP search
```

### Dependency Notes

- **Enforcement requires a shared rules layer.** If the UI and MCP each check rules, one will eventually permit what the other refuses.
- **Enforcement requires cycle prevention.** Two projects that block each other could never be started.
- **Dependencies require tasks**, because a project can depend on a task elsewhere.
- **The project overview comes last among project features.** It draws on updates, blockers and costs. A plain version can ship early and fill in.
- **The AI budget question needs purchases, priority and blocked state together.** MCP tools for the basics can come earlier.
- **Trilium is independent.** It can move between phases without affecting anything else.
- **Hard deletes conflict with the durable record.** Decide on trash or no trash before building deletion.

## MVP Definition

### Launch With (v1)

- [ ] Categories, projects with states, tasks — the skeleton
- [ ] Purchases, one-time and subscription, with requirements at pick — the reason to leave Vikunja
- [ ] Task-purchase links
- [ ] Dependencies, enforcement, automatic and manual blocking
- [ ] Update log and project overview with cost summary — the core value
- [ ] Trilium notes read-only, with images
- [ ] Sidebar, home page, global search, dark mode, phone layout
- [ ] Cross-project purchase list
- [ ] MCP with about 20 tools
- [ ] Container deployment, single login, export, backup instructions

### Add After Validation (v1.x)

- [ ] Ctrl+K menu, favourites — once there are enough projects to need them
- [ ] Trash/restore, activity history — sooner if AI edits cause surprises
- [ ] OIDC — when other homelabbers ask
- [ ] Trilium included notes, math, diagrams, cached copy — depending on what real notes contain
- [ ] Due dates, labels — if missed in use
- [ ] Attachments for receipts and photos
- [ ] MCP prompts for recurring reviews

### Future Consideration (v2+)

- [ ] Multiple users and roles — already planned for later
- [ ] Dependency graph view — only if lists stop being clear
- [ ] Currency conversion — only if mixed currencies are common
- [ ] Renewal reminders — needs notification delivery

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Categories, projects, tasks | HIGH | LOW | P1 |
| Purchases with states and requirements | HIGH | MEDIUM | P1 |
| Project overview | HIGH | MEDIUM | P1 |
| Update log | HIGH | LOW | P1 |
| Dependencies and enforcement | HIGH | HIGH | P1 |
| MCP tools | HIGH | MEDIUM | P1 |
| Sidebar and fast UI | HIGH | MEDIUM | P1 |
| Trilium rendering | HIGH | MEDIUM | P1 |
| Global search | HIGH | MEDIUM | P1 |
| Cost summary | HIGH | MEDIUM | P1 |
| Deployment, login, export | HIGH | MEDIUM | P1 |
| "Ready to work on" filter | MEDIUM | LOW | P2 |
| Ctrl+K, favourites | MEDIUM | LOW | P2 |
| Trash/restore | MEDIUM | MEDIUM | P2 |
| Activity history | MEDIUM | MEDIUM | P2 |
| OIDC | MEDIUM | MEDIUM | P2 |
| Attachments | LOW | MEDIUM | P3 |
| Metadata from URL | LOW | HIGH | P3 |
| Dependency graph | LOW | HIGH | P3 |

## Competitor Feature Analysis

| Feature | Vikunja | OpenProject | Wishlist apps | Wallos | Our Approach |
|---------|---------|-------------|---------------|--------|--------------|
| Grouping | Nested projects | Projects, work packages | Lists, categories | Categories | Flat categories |
| Project states | Archive flag only in the docs reviewed | Not checked | n/a | n/a | Five states |
| Blocking | Descriptive | Can't close while blocked | None | None | Can't start or complete |
| Purchases | None | None found; has budgets/costs | Price, link, priority, status | Recurring only | Both kinds, inside projects |
| Reason for pick | None | None found | One app has "reason for wanting" | Notes | Requirements at pick |
| Where I left off | Task comments | Not checked | None | None | Update log |
| Cost view | None | Budgets, time and cost | Wishlist totals | Recurring totals | Spent, to buy, recurring |
| MCP | Built in | Not checked | None found | Community | Built in, purchase-aware |

Wishlist item lifecycles vary. The most detailed one found uses considering, wanted, saving, ready to buy, purchased, rejected. InvenTree uses pending, placed, on hold, complete, cancelled, lost, returned. The recommended model takes the decision step from the first and the delivery step from the second.

## Open Questions for Requirements

1. **Can a purchase block?** The user's manual example is "waiting on shipping", and tasks link to purchases. Should a task wait automatically until its linked purchase is Received? PROJECT.md defines dependencies only on projects and tasks. *Recommendation: keep it manual in v1.*
2. **Do tasks have dependencies of their own?** Written requirements cover only projects depending on things. *Recommendation: projects only in v1, with a data model that could allow more.*
3. **What does Blocked stop inside the project?** Only changing the project's state, or also completing its tasks? *Recommendation: state only, since tasks such as research are often still possible.*
4. **Is an update log wanted, or one editable "current status" note?** *Recommendation: log.*
5. **Should deletes be recoverable**, given that the AI can delete?
6. **One Trilium note per project or several?**
7. **Is one currency enough?**

## Confidence and Gaps

| Area | Confidence | Basis |
|------|------------|-------|
| Vikunja features, relations, native MCP | MEDIUM-HIGH | Official help pages, issue, PR and maintainer comments |
| Trilium ETAPI and rendering | MEDIUM-HIGH | Official docs and source. Not tested against a live server |
| MCP design practice | MEDIUM-HIGH | Several independent sources agree |
| Purchase and subscription fields | MEDIUM | READMEs and API docs. Many wishlist apps are small, new projects |
| Table stakes / differentiator split | MEDIUM | Judgement from the comparison and PROJECT.md |
| Demand beyond this user | LOW | Relevant Reddit threads exist, but only titles and snippets were readable |

GSD's classifier rates web-sourced findings LOW, or MEDIUM when cross-checked. Rows above that say MEDIUM-HIGH rest on first-party documentation or source code.

Not checked: Leantime, Planka and Plane in detail, the user's particular budgeting app, and which Trilium note types the user really uses. "None found" means not seen in the material reviewed, not proven absent.

## Sources

**Vikunja**
- https://vikunja.io/features/
- https://vikunja.io/help/task-relations/ , https://vikunja.io/help/projects/ , https://vikunja.io/help/saved-filters/
- https://vikunja.io/help/mcp.md
- https://github.com/go-vikunja/vikunja/issues/2194 (blocked tasks can be completed), https://github.com/go-vikunja/vikunja/pull/2891 (closed unmerged)
- https://community.vikunja.io/t/task-dependencies/721
- https://community.vikunja.io/t/rfc-split-the-overloaded-relation-kind-field-into-distinct-relationship-concerns-additive-non-breaking/4723
- https://github.com/go-vikunja/vikunja/blob/main/pkg/modules/mcp/skills/conventions.md

**Other project tools**
- https://www.openproject.org/docs/user-guide/work-packages/work-package-relations-hierarchies/
- https://help.clickup.com/hc/en-us/articles/6304410420759-Dependency-Warnings
- https://forum.asana.com/t/able-to-complete-task-in-timeline-view-even-though-blocked-by-incomplete-task/136731
- https://linear.app/docs/initiative-and-project-updates

**Purchases, subscriptions, inventory**
- https://github.com/cmintey/wishlist , https://github.com/YellankiKaushik/WishList , https://github.com/itzpere/WishtoBudget , https://github.com/BossEmmanuel-lab/MyKeep
- https://github.com/ellite/Wallos , https://api.wallosapp.com/
- https://docs.inventree.org/en/latest/purchasing/purchase_order/
- https://homebox.software/en/user-guide/items/

**MCP servers and design**
- https://www.anthropic.com/research/writing-tools-for-agents
- https://docs.aws.amazon.com/prescriptive-guidance/latest/mcp-strategies/mcp-tool-strategy-scope.html
- https://github.com/anthropics/claude-plugins-official/blob/main/plugins/mcp-server-dev/skills/build-mcp-server/references/tool-design.md
- https://github.com/Doist/todoist-ai/blob/main/docs/tool-design.md
- https://github.com/aimbitgmbh/vikunja-mcp , https://github.com/keesfluitman/vikunja-mcp , https://github.com/ivantohelpyou/vikunja-mcp
- https://github.com/s-stefanov/actual-mcp , https://glama.ai/mcp/servers/marcoaperez/actual-budget-mcp-es

**Trilium**
- https://docs.triliumnotes.org/user-guide/advanced-usage/etapi/api-reference
- https://docs.triliumnotes.org/user-guide/advanced-usage/note-source
- https://docs.triliumnotes.org/user-guide/note-types/text/include-note
- https://docs.triliumnotes.org/user-guide/llm/mcp
- https://github.com/TriliumNext/Trilium/blob/main/apps/server/src/etapi/notes.ts

---
*Feature research for: self-hosted project and purchase tracker with MCP*
*Researched: 2026-12-29*
