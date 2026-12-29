# Roadmap: Homelabby

## Overview

The first phase puts a complete tracker on the user's Proxmox host: projects, tasks, purchases and costs in one place, safe to fill with real data. The second makes blocking trustworthy and adds a home page and search across everything. The third opens the same data and rules to an AI assistant through MCP. The fourth brings Trilium planning notes into projects, lets the AI write them, and makes the app installable by other homelabbers. Each phase leaves a deployed app the user can keep using.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Everything in One Place** - A deployed tracker for projects, tasks, purchases and costs, ready for daily use
- [ ] **Phase 2: Dependencies and Overview** - Enforced dependencies, plus a home page and search across all projects
- [ ] **Phase 3: AI Access** - Hermes can read and maintain everything under the same rules, and recommend the next purchase
- [ ] **Phase 4: Planning Notes and Release** - Trilium notes inside projects, AI note writing, and install docs for other homelabbers

## Phase Details

### Phase 1: Everything in One Place
**Goal**: User can keep every project's description, tasks, purchases, costs and updates in one self-hosted app, and rely on it as the durable record
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: ACC-01, ACC-02, ACC-03, CAT-01, CAT-02, PROJ-01, PROJ-02, PROJ-03, PROJ-04, PROJ-05, PROJ-06, PROJ-07, PROJ-08, TASK-01, TASK-02, TASK-03, PURCH-01, PURCH-02, PURCH-03, PURCH-04, PURCH-05, PURCH-06, PURCH-07, PURCH-08, DATA-01, DATA-02, UI-01, UI-04, API-01, HOST-01, HOST-02, HOST-04
**Success Criteria** (what must be TRUE):
  1. User can run the app in a Proxmox LXC or as a container against their own PostgreSQL, claim the only account through a setup a stranger cannot complete, stay logged in across browser sessions, and reset a forgotten password from the server
  2. User can organize projects into categories, reach them from a collapsible sidebar in a light or dark theme, and open one page showing a project's latest update, open tasks, purchases, blockers, costs and change history
  3. User can record a purchase with its link, prices and the requirements behind the pick, link it to a task, follow it through its states, and see spent and still-to-buy totals per project plus one filterable list across projects
  4. User can move projects through their states and block one with a reason; completing a project with open tasks or purchases is refused and names them, while archiving always works and restoring returns the previous state
  5. User can back up, upgrade and restore by following tested steps, a failed database change leaves the data as it was, and permanent deletion happens only when the user chooses it in the web interface
  6. User can open the API documentation and, following it, sign in from a client other than the web interface and do anything the web interface can do
**Plans**: TBD
**UI hint**: yes
**Notes**:
- This is the largest phase. Order plans as working slices, with a deployed login and first project early.
- Blockers here are manual blocks only. The history records who made each change from the start, although AI changes first appear in Phase 3.
- Keep all rules in the server API and publish an OpenAPI description from the start, for the later Android app. Later phases must extend both as they add features.
- API access for a user's own client and MCP access for the AI need different rights: the AI can never permanently delete (DATA-02, MCP-04).
- Check early: Better Auth type-checking on Bun, shadcn and Tailwind in the Bun build, and a real LXC. None of these has been tested.

### Phase 2: Dependencies and Overview
**Goal**: User can trust what each project is waiting on, and see or find anything across all projects
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: DEP-01, DEP-02, DEP-03, DEP-04, DEP-05, DEP-06, DEP-07, DEP-08, UI-02, UI-03
**Success Criteria** (what must be TRUE):
  1. User can make a project depend on another project or on a task in one, see the link from both sides, remove it later, and is refused any link that would form a loop
  2. A project with unfinished dependencies shows as Blocked and returns to its previous state when they finish; reopening a dependency blocks unfinished dependents again, and archiving an unfinished one does not unblock them
  3. User is refused when starting or completing a blocked project and told what blocks it, but can still complete tasks inside it
  4. User can open a home page showing in-progress, blocked, recently touched and to-buy items across all projects
  5. User can search projects, tasks, purchases and updates from one place and open the result
**Plans**: TBD
**UI hint**: yes
**Notes**:
- Write a rule table before building, including what deleting or restoring an item does to projects that depend on it. Research left this undefined.
- Blocked is worked out when read, never stored. PostgreSQL needs row locks or serializable transactions for "check blockers, then change state".

### Phase 3: AI Access
**Goal**: User can ask an AI assistant about their projects and have it maintain them, under the same rules as the web interface
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: MCP-01, MCP-02, MCP-03, MCP-04, MCP-05, MCP-06, MCP-07
**Success Criteria** (what must be TRUE):
  1. User can create an access token in the web interface, connect Hermes with it, and revoke it so that Hermes loses access
  2. User can ask Hermes about any project and get an answer built from its full context, fetched in one call, or have it search across everything
  3. User can have Hermes add and update categories, projects, tasks, purchases, dependencies and updates, then see those changes in the web interface marked as made by the AI
  4. When Hermes tries something the rules forbid, it is refused with an explanation of what is in the way; it can archive and restore but has no way to permanently delete
  5. User can give Hermes a budget and get a next-purchase recommendation based on real prices, priorities, project states and blockers
**Plans**: TBD
**UI hint**: yes
**Notes**:
- Prove one authenticated tool from the real Hermes before building the rest. Its bearer-token support is known only from its docs.
- Hermes parks a server after a 401 or 403, so use those codes only for real token failures. Raise Better Auth's default limit of 10 API-key requests per day.

### Phase 4: Planning Notes and Release
**Goal**: User can read planning notes inside their projects and have the AI write them, and another homelabber can install the whole app from its docs
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: TRIL-01, TRIL-02, TRIL-03, TRIL-04, TRIL-05, MCP-08, MCP-09, HOST-03
**Success Criteria** (what must be TRUE):
  1. User can connect Trilium and check the connection, and project pages keep working when Trilium is unavailable or not used
  2. User can have the app create a project's planning note under its category's subfolder, read its text and images inside the project, and open it in Trilium to edit
  3. User can have Hermes read, add to or replace a planning note; replacing is refused if the note changed since Hermes read it, and the previous version is saved first
  4. Notes outside the app's own Trilium folder are never read or changed, including when a request points at one
  5. Another homelabber can go from the docs to a working install, by LXC or compose with optional PostgreSQL, behind a reverse proxy and connected to Hermes
**Plans**: TBD
**UI hint**: yes
**Notes**:
- Highest research need. Trilium writes, folder limits and conflict checks are untested; research them against the user's real Trilium version.
- Finish and verify folder-limited reading before adding any writes.
- Decide what happens to a category's Trilium subfolder when the category is renamed or deleted, or when a project changes category.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Everything in One Place | 0/TBD | Not started | - |
| 2. Dependencies and Overview | 0/TBD | Not started | - |
| 3. AI Access | 0/TBD | Not started | - |
| 4. Planning Notes and Release | 0/TBD | Not started | - |
