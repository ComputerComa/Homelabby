# Homelabby

*Working name, taken from the repository folder. The user calls it a "Homelab Project Tracker".*

## What This Is

A simple, self-hosted project tracker for homelabbers and tinkerers who have more project ideas than they can keep in their head. It organizes projects into categories and keeps each project's description, tasks, purchases, dependencies and planning notes together as a durable record of what was found, researched and bought, and where things stand. It has a clean, Vikunja-inspired web interface and first-class MCP tools so an AI assistant can read and maintain the same data.

## Core Value

Everything about every project is in one browsable place, so the user can return to any project and immediately know where it stands, what was decided, and what was bought or still needs buying.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] User can create categories and organize projects into them (e.g. Homelab, Apartment Upgrades, Car, Fun stuff)
- [ ] User can create projects with a title, description, tasks and purchases
- [ ] User can track things that need doing as tasks (e.g. call a person, take a backup, research)
- [ ] User can track things that need buying as purchases (hardware, devices, software subscriptions) with link, price and related details
- [ ] A purchase records the requirements that applied when the item was picked, so it can be re-researched if they change
- [ ] User can link a task to a purchase
- [ ] Projects have proper states: Planning, In Progress, Blocked, Completed, Archived
- [ ] A project can depend on another project, or on a task in another project
- [ ] Dependencies are enforced: a blocked project cannot be started or completed until what it depends on is done, but tasks inside it can still be completed
- [ ] Projects become Blocked automatically from unfinished dependencies and unblock when those finish; user can also block manually with a reason (e.g. waiting on shipping)
- [ ] User can attach a Trilium note to a project and read it rendered, read-only, inside the project
- [ ] App keeps to its own Trilium folder with a subfolder per category, and can create those folders and a project's planning note on request
- [ ] AI assistant can write planning notes in Trilium through this app's MCP tools
- [ ] Returning to a project shows where it was left off, what was found, what is blocking it, and what it has cost and will cost
- [ ] Web interface has a clean, fast feel with sidebar navigation in the spirit of Vikunja
- [ ] MCP tools let an AI assistant read, create, update, archive and restore projects, tasks and purchases, and manage categories, but never permanently delete
- [ ] MCP data is good enough (price, status, priority, what is blocked) for an AI to recommend the next purchase given a budget
- [ ] Everything the web interface can do is available through a documented API, ready for the later Android app
- [ ] Another homelabber can self-host it, with a single user login per install

### Out of Scope

- Built-in budgeting or direct budget-app integration — the user's self-hosted budgeting app has its own MCP; the AI combines the two
- Full research trail (rejected candidates, comparison history) on purchases — the user wants just the pick and the requirements at the time
- Editing Trilium notes in the web interface — read-only rendering is enough; the user edits in Trilium, and only the AI writes note content, through MCP
- Multiple users, RBAC or similar — wanted eventually, not in the first version
- Mobile app with feature parity — wanted, but later in the project timeline
- Permanent deletion by the AI — the user wants to be the only one who deletes

## Context

**The problem:** The user has so many project ideas that they forget what they already researched, which products they already found, and where they are in each project.

**Prior tool:** The user tried Vikunja and really liked it, especially the web interface. It is great for tracking tasks but too strict as a project manager: poor at planning purchases, or saving a link to one. The parts of its interface to carry over are the clean, fast feel and the sidebar/navigation. Multiple views (kanban, gantt) and quick add were offered and not chosen.

**What it should hold:** Asked what they most need on returning to a project after weeks away (where they left off, what they found, what is blocking it, what it costs), the user said all of it: "I want this to be a durable record of what I found, researched purchased etc for my projects and homelab."

**How purchases happen:** Usually the user and an AI research together against criteria and settle on one item. If needs or requirements change, they re-research. That makes the requirements at decision time worth recording alongside the pick.

**Motivating AI example:** "Looking at my upcoming budget for the next pay period, out of my planned or In progress projects what would you prioritize for my next purchase?" The AI reads the budget from the budgeting app's MCP and projects, prices and blockers from this app's MCP.

**What drives daily use:** Of the options offered, "everything in one place" is what would make the user adopt v1, ahead of the AI conversation or AI saving research.

## Constraints

- **Deployment**: Self-hosted — it runs in the user's homelab, and other homelabbers should be able to host it too
- **Simplicity**: Keep it simple — the user asked for a simple tracker and found the existing tool too strict
- **Integration**: MCP is a first-class interface, not an add-on — AI assistants can read and change everything except permanent deletion
- **Integration**: Hermes is the primary MCP client — Nous Research's Hermes Agent, whose docs show HTTP MCP servers with a static bearer token, so OAuth is not needed for v1
- **Integration**: Trilium is the planning-document source — notes must render inside projects; only text and images are needed (no diagrams, math or included notes)
- **Security**: The Trilium token has full access to the user's notes (no read-only option found) — user accepts storing it; if possible the app limits itself to its own Trilium folder with subfolders per group, enforced by the app rather than the token
- **Currency**: USD only — one currency is enough
- **Extensibility**: Keep all rules on the server so a later mobile app with feature parity can reuse them
- **Extensibility**: Single user first, but avoid choices that make later multi-user access and RBAC a rewrite

- **Runtime**: Bun, compiled to a single executable — the user wants the runtime bundled; a native-compiled stack such as ASP.NET was the fallback if Bun failed
- **Database**: PostgreSQL 17 or newer — the user already runs 17.11 on their network, so avoid features that need 18, such as built-in `uuidv7()`; the compose stack can include one for people who don't
- **Hosting**: Proxmox LXC is the user's target; a Docker image and compose file serve other homelabbers
- **Mobile**: The later app is native Android in Kotlin with Jetpack Compose — it shares no code with the web UI, so the server API must be complete and documented

**Stack:** TypeScript on Bun, Hono, PostgreSQL through Kysely and `pg`, Better Auth, the MCP SDK v2, and a React web UI. Details and rules are in `research/STACK.md`, which overrides Node and SQLite mentions in the other research files.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Purchases are first-class, separate from tasks | The main gap in Vikunja for this user | — Pending |
| Store the pick plus requirements at the time | Enables re-research when needs change without a heavy research log | — Pending |
| AI joins budget and project data over two MCPs | The budgeting app already has an MCP, so no integration is needed | — Pending |
| AI can archive but never delete | User first chose full access, then decided "Archive only. I delete." | — Pending |
| Projects cannot be completed with open tasks or purchases | User's choice; archiving is always allowed | — Pending |
| Purchase states: Planned, Purchased, Shipped, Received, Cancelled; subscriptions Planned, Active, Cancelled | User's own set | — Pending |
| Build as vertical MVP slices | Working app first, then features slice by slice | — Pending |
| PostgreSQL instead of SQLite | User already runs one; easy to include in compose | — Pending |
| Bun compiled to one executable instead of Node | Bundles the runtime; passed a spike on 2026-12-29 | — Pending |
| Android app in Kotlin with Jetpack Compose | User's preference | — Pending |
| Mobile app comes after v1 | User wants feature parity on mobile, later in the timeline | — Pending |
| Enforce dependencies | User wants proper project states, not advisory markers | — Pending |
| Blocked is both automatic and manual | Covers unfinished dependencies and outside waits like shipping | — Pending |
| Trilium notes rendered read-only in the web UI | Gives context in place while Trilium remains the editor | — Pending |
| App creates Trilium folders and notes; AI can write them over MCP | User chose this over read-only and create-only access | — Pending |
| Blocking locks the project's own state, not its tasks | User confirmed tasks in a blocked project can still be completed | — Pending |
| Bearer token auth for MCP | Enough for Hermes, the primary client | — Pending |
| One user per install to start | Simplest to build and run; RBAC or similar comes later | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-29 after stack decisions*
