# Requirements: Homelabby

**Defined:** 2026-12-29
**Core Value:** Everything about every project is in one browsable place, so the user can return to any project and immediately know where it stands, what was decided, and what was bought or still needs buying.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Access

- [ ] **ACC-01**: User can create the single account through a first-run setup that a stranger on the network cannot claim
- [ ] **ACC-02**: User can log in, stay logged in across browser sessions, and log out
- [ ] **ACC-03**: User can reset a forgotten password from the server

### Categories

- [ ] **CAT-01**: User can create, rename and reorder categories
- [ ] **CAT-02**: User can delete an empty category; deleting one that still holds projects is refused

### Projects

- [ ] **PROJ-01**: User can create and edit a project with a title, Markdown description, category and priority
- [ ] **PROJ-02**: User can move a project between Planning, In Progress and Completed
- [ ] **PROJ-03**: User can manually block a project with a reason, and clear the block
- [ ] **PROJ-04**: User cannot complete a project while it has open tasks or purchases, and is told which ones are open
- [ ] **PROJ-05**: User can archive a project at any time, finished or not, and restore it to its previous state
- [ ] **PROJ-06**: User can add dated updates to a project, with the newest shown first
- [ ] **PROJ-07**: User can see an automatic history of changes to a project, including whether the user or the AI made each one
- [ ] **PROJ-08**: User can open a project and see its latest update, open tasks, purchases, blockers and costs on one page

An open purchase is a one-time purchase that is not Received or Cancelled, or a subscription that is still Planned.

### Tasks

- [ ] **TASK-01**: User can create, edit, complete and reopen tasks, and keep notes on each one
- [ ] **TASK-02**: User can reorder tasks within a project
- [ ] **TASK-03**: User can link a task to a purchase and see the link from both sides

### Purchases

- [ ] **PURCH-01**: User can create and edit a purchase with a name, link, store, quantity, priority and notes
- [ ] **PURCH-02**: User can record the requirements that applied when the item was picked
- [ ] **PURCH-03**: User can move a one-time purchase through Planned, Purchased, Shipped and Received, or mark it Cancelled
- [ ] **PURCH-04**: User can track a subscription as Planned, Active or Cancelled, with a price per month or year
- [ ] **PURCH-05**: User can record the expected total and the total actually paid separately, in USD including shipping and tax
- [ ] **PURCH-06**: User can see when a price was last checked
- [ ] **PURCH-07**: User can see purchases from all projects in one list and filter and sort it
- [ ] **PURCH-08**: User can see what a project has cost and what is left to buy, with subscriptions kept separate and unpriced items called out

### Archiving and Deleting

- [ ] **DATA-01**: User can archive and restore tasks and purchases
- [ ] **DATA-02**: User can permanently delete projects, tasks and purchases, only in the web interface

### Dependencies

- [ ] **DEP-01**: User can make a project depend on another project
- [ ] **DEP-02**: User can make a project depend on a task in another project
- [ ] **DEP-03**: A project with unfinished dependencies shows as Blocked automatically, and returns to its previous state when they finish
- [ ] **DEP-04**: User cannot start or complete a blocked project and is told what blocks it, but can still complete tasks inside it
- [ ] **DEP-05**: User cannot create dependencies that loop back on themselves
- [ ] **DEP-06**: User can see what a project depends on and what depends on it
- [ ] **DEP-07**: User can remove a dependency that no longer matters
- [ ] **DEP-08**: Reopening a finished dependency blocks unfinished dependents again, and archiving an unfinished dependency does not unblock them

### Trilium

- [ ] **TRIL-01**: User can connect Trilium and check the connection; project pages still work when it is unavailable or not used
- [ ] **TRIL-02**: User can have the app create a project's planning note in its own Trilium folder, under a subfolder for the project's category
- [ ] **TRIL-03**: User can read a project's planning note, text and images, rendered read-only inside the project
- [ ] **TRIL-04**: User can open the planning note in Trilium from the project
- [ ] **TRIL-05**: The app never reads or changes notes outside its own Trilium folder

### AI Access (MCP)

- [ ] **MCP-01**: User can create and revoke access tokens and connect Hermes with one
- [ ] **MCP-02**: AI can list, filter and search categories, projects, tasks, purchases and updates
- [ ] **MCP-03**: AI can create and update categories, projects, tasks, purchases, dependencies and project updates
- [ ] **MCP-04**: AI can archive and restore projects, tasks and purchases, but cannot permanently delete anything
- [ ] **MCP-05**: AI follows the same rules as the web interface and gets refusals that explain what is in the way
- [ ] **MCP-06**: AI can get a project's full context in one call
- [ ] **MCP-07**: AI can get planned purchases across projects with price, priority, project state and blockers, enough to recommend the next purchase for a given budget
- [ ] **MCP-08**: AI can read a project's planning note
- [ ] **MCP-09**: AI can add to or replace a planning note; replacing is refused if the note changed since the AI read it, and the previous version is saved first

### Interface

- [ ] **UI-01**: User can navigate categories and their projects from a persistent, collapsible sidebar, with a clean, fast feel in the spirit of Vikunja
- [ ] **UI-02**: User can see in-progress, blocked, recently touched and to-buy items across all projects on a home page
- [ ] **UI-03**: User can search across projects, tasks, purchases and updates
- [ ] **UI-04**: User can switch between light and dark themes

### API

- [ ] **API-01**: Everything the web interface can do is available through a documented API that another client, such as the later Android app, can sign in to and use

### Hosting

- [ ] **HOST-01**: User can run the app as a single executable in a Proxmox LXC, or as a container, connected to a PostgreSQL database they choose
- [ ] **HOST-02**: User can upgrade without losing data; if a database change fails, it is rolled back completely
- [ ] **HOST-03**: Another homelabber can install it from the docs, including LXC steps, a compose example with optional PostgreSQL, reverse proxy notes and Hermes setup
- [ ] **HOST-04**: User can follow tested steps to back up the database before an upgrade and restore it

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Mobile

- **MOBL-01**: User can use a native Android app with the same features as the web interface

v1 should keep all rules on the server so a mobile app can reuse them. It will be built in Kotlin with Jetpack Compose.

### Access

- **ACC-04**: Several users can share an install with role-based access or similar

### Later Candidates

- **TASK-04**: User can set due dates on tasks
- **TASK-05**: User can set task priority
- **TASK-06**: User can make a task depend on another task
- **UI-05**: User can use the web interface comfortably on a phone
- **HOST-05**: User can export everything as JSON
- **HOST-06**: User can run it on ARM devices such as a Raspberry Pi

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Built-in budgeting or budget-app integration | The budgeting app has its own MCP; the AI combines the two |
| Rejected candidates and comparison history | User wants only the pick and the requirements at the time |
| Editing Trilium notes in the web interface | Read-only is enough; the user edits in Trilium |
| Trilium notes outside the app's folder, diagrams, math, included notes | One text-and-images note per project covers the need |
| Permanent deletion by the AI | User wants to be the only one who deletes |
| Currencies other than USD | One currency is enough |
| OAuth for MCP | Hermes connects with a bearer token |
| Kanban, table and gantt views; quick-add syntax | Offered and not chosen |
| Price scraping and price alerts | Unreliable; the AI can refresh prices |
| Notifications and reminders | Not requested; needs scheduling and delivery channels |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| ACC-01 | Phase 1 | Pending |
| ACC-02 | Phase 1 | Pending |
| ACC-03 | Phase 1 | Pending |
| CAT-01 | Phase 1 | Pending |
| CAT-02 | Phase 1 | Pending |
| PROJ-01 | Phase 1 | Pending |
| PROJ-02 | Phase 1 | Pending |
| PROJ-03 | Phase 1 | Pending |
| PROJ-04 | Phase 1 | Pending |
| PROJ-05 | Phase 1 | Pending |
| PROJ-06 | Phase 1 | Pending |
| PROJ-07 | Phase 1 | Pending |
| PROJ-08 | Phase 1 | Pending |
| TASK-01 | Phase 1 | Pending |
| TASK-02 | Phase 1 | Pending |
| TASK-03 | Phase 1 | Pending |
| PURCH-01 | Phase 1 | Pending |
| PURCH-02 | Phase 1 | Pending |
| PURCH-03 | Phase 1 | Pending |
| PURCH-04 | Phase 1 | Pending |
| PURCH-05 | Phase 1 | Pending |
| PURCH-06 | Phase 1 | Pending |
| PURCH-07 | Phase 1 | Pending |
| PURCH-08 | Phase 1 | Pending |
| DATA-01 | Phase 1 | Pending |
| DATA-02 | Phase 1 | Pending |
| DEP-01 | Phase 2 | Pending |
| DEP-02 | Phase 2 | Pending |
| DEP-03 | Phase 2 | Pending |
| DEP-04 | Phase 2 | Pending |
| DEP-05 | Phase 2 | Pending |
| DEP-06 | Phase 2 | Pending |
| DEP-07 | Phase 2 | Pending |
| DEP-08 | Phase 2 | Pending |
| TRIL-01 | Phase 4 | Pending |
| TRIL-02 | Phase 4 | Pending |
| TRIL-03 | Phase 4 | Pending |
| TRIL-04 | Phase 4 | Pending |
| TRIL-05 | Phase 4 | Pending |
| MCP-01 | Phase 3 | Pending |
| MCP-02 | Phase 3 | Pending |
| MCP-03 | Phase 3 | Pending |
| MCP-04 | Phase 3 | Pending |
| MCP-05 | Phase 3 | Pending |
| MCP-06 | Phase 3 | Pending |
| MCP-07 | Phase 3 | Pending |
| MCP-08 | Phase 4 | Pending |
| MCP-09 | Phase 4 | Pending |
| UI-01 | Phase 1 | Pending |
| UI-02 | Phase 2 | Pending |
| UI-03 | Phase 2 | Pending |
| UI-04 | Phase 1 | Pending |
| API-01 | Phase 1 | Pending |
| HOST-01 | Phase 1 | Pending |
| HOST-02 | Phase 1 | Pending |
| HOST-03 | Phase 4 | Pending |
| HOST-04 | Phase 1 | Pending |

**Coverage:**
- v1 requirements: 57 total
- Mapped to phases: 57
- Unmapped: 0 ✓

---
*Requirements defined: 2026-12-29*
*Last updated: 2026-12-29 after roadmap creation*
