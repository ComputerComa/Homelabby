# Pitfalls Research

**Domain:** Self-hosted personal project tracker (categories, projects, tasks, purchases, enforced dependencies) with a web UI, a first-class MCP server and read-only Trilium notes
**Researched:** 2026-12-29
**Confidence:** MEDIUM overall

Evidence tags used below:
- **[Documented]**: stated in official docs, a spec, or a maintainer's own issue tracker or advisory (link in Sources).
- **[Single source]**: one third-party report. Treat as a hint.
- **[Reasoned]**: follows from this project's requirements; no external source. Check it during phase planning.

Phases are not set yet, so each pitfall names a topic: **Data model**, **State and dependencies**, **Purchases and money**, **Auth**, **Web UI**, **MCP**, **Trilium**, **Deployment**.

## Decisions to Settle Before Planning

PROJECT.md leaves these open, and each one causes rework if it is settled by accident.

| # | Question | Recommendation | Pitfall |
|---|----------|----------------|---------|
| 1 | Is Blocked a stored status, or an overlay on Planning / In Progress? | Overlay. Store the underlying status; compute Blocked | 1 |
| 2 | What exactly does "blocked" forbid? | Only moving the project to In Progress or Completed. Editing, planning, research and buying stay open | 3 |
| 3 | Which AI clients must connect in v1? | Name them now. Local clients work on a LAN; hosted ones need a public HTTPS endpoint, and ChatGPT needs OAuth | 5 |
| 4 | One currency or several? | One default currency per install, a currency code stored on every amount, no conversion | 8 |
| 5 | Can something depend on a purchase arriving? | Not in v1 (PROJECT.md lists only projects and tasks). Use a linked task or a manual block | 1 |

## Critical Pitfalls

### Pitfall 1: Storing Blocked as an ordinary status

**What goes wrong:**
Blocked overwrites Planning or In Progress. When the dependency finishes, the app no longer knows which state to restore. A finished dependency also clears a manual "waiting on shipping" block, or the reverse. The motivating AI question ("out of my planned or In progress projects") misses every blocked project, because they are no longer planned or in progress.

**Why it happens:**
The requirements list five states side by side, so they become one five-value column. Two different things share the word: where the user is in the work, and whether something is in the way. **[Reasoned]**

**How to avoid:**
- Store `status` as Planning, In Progress, Completed or Archived.
- Store the manual block separately, with its reason and date.
- Compute `is_blocked` as "has an open manual block OR has an unsatisfied dependency". Return the blockers with it, not just a flag.
- Show Blocked as the headline state in the UI, with the underlying status beside it. The user still sees the five states they asked for.
- Compute it in one shared query or function used by the web UI and MCP. At personal scale there is no need to cache it. If it is ever cached, update it in the same transaction as the change.
- Define what satisfies a dependency. Suggested: only Completed. Archiving or deleting a dependency must not silently unblock its dependents; show "dependency archived" and let the user resolve it.
- Reopening a finished dependency re-blocks unfinished dependents. Leave already Completed dependents alone and show a notice.

**Warning signs:**
- An enum containing `blocked`, or a `previous_status` column.
- Background jobs or triggers that "recalculate" blocked state.
- The UI and MCP disagree about whether a project is blocked.

**Phase to address:** Data model, then State and dependencies

---

### Pitfall 2: Cycle checks that look only at project-to-project links

**What goes wrong:**
The app accepts a set of dependencies that can never be completed. Enforcement then makes it a permanent deadlock rather than a cosmetic error.

**Why it happens:**
A project can depend on a project or on a task in another project, so the graph has two node types plus containment. The simple check misses this:

- Project A depends on task T, which belongs to project B.
- Project B depends on project A.
- If a blocked project locks its tasks, T cannot finish, so A never unblocks, so B never unblocks.

Moving a task to another project, restoring a deleted item, or adding two links at the same moment can also create a loop without passing through "add dependency". **[Reasoned; one guide also calls out simultaneous edits]**

**How to avoid:**
- Write down the blocking rules first (Decision 2), then check cycles over every edge those rules imply, including project-to-task containment.
- Run the check inside the write transaction, in one place, for all operations that can add an edge: create, update, move, restore, import.
- Reject self-dependency and a project depending on its own task.
- Name the loop in the error: "A waits on task T in B, and B waits on A".
- Use typed foreign keys (`depends_on_project_id` or `depends_on_task_id`, exactly one set) rather than a generic `type` + `id` pair, so the database can protect the links.

**Warning signs:**
- Cycle tests only cover A→B→A between projects.
- Moving a task has no dependency validation.
- Recursive queries have no guard against looping.

**Phase to address:** State and dependencies

---

### Pitfall 3: Enforcement that locks the user out of their own tracker

**What goes wrong:**
The user finishes something in real life and the app refuses to record it. They add fake completions, delete dependencies, or stop using the tool. This repeats the "too strict" complaint that ended the Vikunja trial.

**Why it happens:**
Mainstream tools mostly avoid hard enforcement: Jira's "is blocked by" links do not stop a transition without a workflow rule or add-on, and Asana's dependencies notify rather than lock. **[Documented by Atlassian community answers; Asana behaviour from third-party guides]** Add-ons that do enforce tend to supply two things: an error naming the blockers, and an override that leaves a trace.

**How to avoid:**
- Keep enforcement, as the user chose, but gate only the transitions named in Decision 2. Never block editing text, adding links, recording a price, marking a purchase bought, or ticking off research.
- Provide a legitimate exit: waive one dependency, with an optional reason. The link stays in the record as waived and the blocker's own state is not falsified. This fits enforcement because the user must act deliberately.
- Every refusal says what blocks it and offers the next step: open the blocker, or waive it.
- Do not auto-start or auto-complete projects. Unblocking restores the underlying status and nothing more.
- Do not require all tasks or purchases to be finished before a project can be Completed. Warn instead.

**Warning signs:**
- A disabled button with no explanation.
- An error such as "invalid state transition".
- Purchases cannot be recorded on a blocked project.
- During your own use, you delete a dependency just to get past it.

**Phase to address:** State and dependencies; confirm in Web UI

---

### Pitfall 4: Treating "are you sure?" as protection for AI deletes

**What goes wrong:**
The assistant deletes a category, the delete cascades through projects, purchases and years of notes, and nothing can bring them back. Silent overwrites are just as damaging: replacing a long description with a summary destroys the record without any delete.

**Why it happens:**
- A `confirm: true` argument is filled in by the model. Okta removed this pattern from its MCP server after CVE-2026-135413, noting that such a value is ordinary model-generated input. **[Reported by a security write-up quoting Okta's changelog]**
- Tool annotations such as `destructiveHint` are hints for the client, not enforcement. The spec says clients must treat annotations as untrusted unless the server is trusted. **[Documented]**
- Many agent hosts do not ask before calling a tool. A study reported 32 of 41 with no approval step by default. **[Single source]**
- In several public incidents the agent deleted data on its own initiative, with no attacker involved. **[Documented by several reports]**

**How to avoid:**
This keeps the user's decision (full write access including deletes) and makes it recoverable.
- Delete over MCP means move to trash. Restore is available in both the UI and MCP.
- Permanent deletion is UI-only. Do not expose purge, backup deletion, token management or settings over MCP.
- Deleting a parent returns what went with it: "Moved to trash: 1 project, 14 tasks, 6 purchases. Unblocked nothing. 2 projects still depend on it." Restoring brings back the same set.
- Record every change with time, actor (web or which token), and the previous values. For long text, keep prior versions so an overwrite can be undone.
- Updates change only the fields supplied. Omitted means unchanged; clearing a field must be explicit.
- Support a version check on long text fields, so an assistant working from an old read cannot overwrite a newer edit.
- Set annotations honestly anyway. Some clients use them; ChatGPT treats tools without `readOnlyHint: true` as writes that need confirmation. **[Third-party guide]**

**Warning signs:**
- `ON DELETE CASCADE` is the only deletion behaviour.
- A `confirm` parameter in a tool schema.
- No way to answer "what did the AI change yesterday?"

**Phase to address:** Data model (trash, history), then MCP

---

### Pitfall 5: Building the MCP endpoint for one client and one protocol version

**What goes wrong:**
It works in a test tool and fails in the assistant the user wants. Typical causes are a private address, an unsupported login method, or a protocol mismatch.

**Why it happens:**
Clients differ more than the spec suggests, and the protocol changed substantially this year.

| Client | Reaches a LAN-only server? | Fixed bearer token? | Notes |
|--------|---------------------------|--------------------|-------|
| Claude Code | Yes, it connects from the user's machine | Yes, via `--header` | Simplest first target **[Documented]** |
| Claude web, desktop and mobile connectors | No. Connects from Anthropic's cloud; public IPv4, port 443 only; private and CGNAT addresses rejected | Yes, as a request header on custom connectors | Private-network tunnels are for Enterprise plans **[Documented]** |
| ChatGPT | No, unless using OpenAI's tunnel | No. OAuth or no authentication | OAuth needs PKCE S256 and discovery metadata **[Documented]** |

Protocol: revision `2026-07-28` removed the `initialize` handshake, sessions, the GET stream and resumable streams, and requires new request headers. Older clients still use the handshake. A modern-only client cannot talk to a legacy-only server. **[Documented]**

**How to avoid:**
- Use Streamable HTTP. Do not build the deprecated HTTP+SSE transport.
- Use an official SDK's entry point that serves both protocol eras. In the TypeScript SDK v2, `createMcpHandler` does this by default, but the older transport classes serve only 2025-era clients, so many tutorials lead to the wrong one.
- Keep the server stateless. Pass IDs as arguments; never remember a "current project".
- Ship revocable bearer tokens first, stored hashed, separate from the web login. Put token checking behind an interface so OAuth can be added without touching tools.
- Do not call the server "works with ChatGPT" until OAuth exists. Do not ship a no-auth mode as a shortcut: this server has full write access.
- If OAuth is built, note that Dynamic Client Registration is now deprecated in favour of Client ID Metadata Documents, while Claude's docs still describe registration through it. Check both at that time.
- Validate the `Origin` header (required by the spec) and offer an allowed-hosts setting.

**Warning signs:**
- Testing only with MCP Inspector.
- Code that reads or issues `Mcp-Session-Id`.
- The setup guide does not say which clients work from where.

**Phase to address:** MCP. Prove a real client can connect before writing all the tools

---

### Pitfall 6: Rendering Trilium HTML inside the app's own page

**What goes wrong:**
Script or markup in a note runs with the user's session in the tracker. It can then change data or read tokens.

**Why it happens:**
"It's my own note" feels safe, but notes contain clipped web pages, imports and synced content. Trilium's own security policy lists these as untrusted. It published several stored XSS advisories in 2026, including unsanitized SVG and HTML attachments served inline. It also states that an owner's notes may contain scripts by design, so a consumer cannot assume the HTML is clean. Vikunja has had related stored XSS and CSS injection issues in rich text. **[Documented]**

**How to avoid:**
- Sanitize with a maintained allowlist sanitizer at render time. Never use regular expressions.
- Add a second layer: a strict Content-Security-Policy, or a sandboxed iframe without `allow-same-origin` and without scripts.
- Do not allow arbitrary `style`. Trilium uses it for image size, so allow only specific properties such as width and aspect-ratio. Remove `<style>`; DOMPurify permits that element by default and does not clean the CSS inside. **[Documented]**
- Check both `type` and `mime`. An HTML *code* note must appear as escaped source, not be rendered.
- Restrict link schemes to http, https and mailto. Trilium allows many more.
- Restrict images to the app's own proxy, so notes cannot make the browser contact trackers or LAN devices. Vikunja had an advisory for exactly that. **[Documented]**
- Apply the same rules to project descriptions and AI-written text.

**Warning signs:**
- `innerHTML`, `v-html` or `dangerouslySetInnerHTML` without a sanitizer directly in front.
- `ADD_ATTR: ['style']` or similar added to "fix" image sizes.
- No test fixtures containing hostile notes.

**Phase to address:** Trilium. Set the CSP earlier, in Web UI

---

### Pitfall 7: Migrations that lose data and backups that do not restore

**What goes wrong:**
An upgrade reports success while child rows vanish, or a nightly file copy turns out to be missing recent data. For a product whose value is a durable record, this is the worst failure available.

**Why it happens (if SQLite is chosen):**
- Changing constraints in SQLite means rebuilding the table. `DROP TABLE` then runs `ON DELETE CASCADE` on child tables. `PRAGMA foreign_keys=OFF` prevents that, but does nothing inside a transaction, and several migration runners wrap everything in one. Reports exist for Drizzle, Knex, Tortoise and others. `foreign_key_check` afterwards finds nothing, because the rows are already gone. **[Documented]**
- In WAL mode, committed data can sit in the `-wal` file. Copying only the `.db` file can lose it, and the copy can still pass `integrity_check`. **[Documented]**
- WAL does not work over network filesystems, and homelab volumes are often on NFS or SMB. **[Documented]**

**How to avoid:**
- Test every migration against a populated database from the previous release, and compare row counts per table before and after. An empty-database test cannot catch this.
- Check how the chosen migration tool handles foreign keys during table rebuilds before adopting it. Turn enforcement off before `BEGIN`, not inside.
- Take an automatic backup before applying migrations, using `VACUUM INTO` or the SQLite backup API. Stop with a clear error if either step fails.
- Refuse to start when the database is newer than the app, so a rolled-back image cannot damage it.
- Ship a documented backup and restore command, and test restore in CI.
- Provide a full export in a readable format such as JSON. It is also the exit route if the project is abandoned.
- State in the docs: data directory on a local disk, not NFS or SMB.

**Warning signs:**
- The docs say "just copy the data folder" with no mention of stopping the app.
- Migration tests start from an empty schema.
- Nobody has performed a restore.

**Phase to address:** Data model (migration tests from the first migration), Deployment (backup, restore, export)

---

### Pitfall 8: Money data that cannot answer "what can I afford?"

**What goes wrong:**
Totals look exact but are wrong, and the AI recommends a purchase from them. Examples: €100 plus 5 RON shown as 105 RON; a one-time purchase shown as 0.00; an unknown price counted as free; a yearly subscription compared directly with a one-off item.

**Why it happens:**
A single `price` field has to mean estimate, quote and amount paid. The first two examples are real reports from Wallos, a self-hosted subscription tracker. Its currency total was wrong because exchange rates were missing, and another report describes a silent 1:1 conversion. **[Documented]**

**How to avoid:**

| Concern | Rule |
|---------|------|
| Storage | Integer minor units plus a currency code. No floats. Remember some currencies have 0 or 3 decimals |
| Estimate and paid | Two separate fields. Recording the paid amount never overwrites the estimate |
| Shipping and tax | One optional "shipping and tax" amount on each side, plus a clear all-in total. No tax rates or rules |
| Quantity | Store unit price and quantity; say which one the total uses |
| Unknown price | Null, never 0. Totals say "£240 + 2 items without a price" |
| Price age | Store when the price was checked. Old prices are marked, not hidden |
| Several currencies | Never add across currencies; show one subtotal per currency. No exchange-rate service |
| Subscriptions | Amount, interval (month or year), start date and end date. Report recurring cost separately from one-off cost |
| Discounts, refunds | Paid is what was finally paid. Cancelled and returned items leave the "will cost" total |

- Report three figures and never merge them: one-off spent, one-off still to buy, and recurring per month or year.
- Subscriptions need no billing engine. Reminders, renewals and payment history belong to the budgeting app.
- Compute totals on the server and return them through MCP with the currency and the count of unpriced items. Do not leave the arithmetic to the model.
- The budgeting app already records actual payments. Make clear in the MCP descriptions that paid amounts here are project history, so the assistant does not subtract them from the budget twice.

**Warning signs:**
- One `price` column, or a `REAL` / `float` type.
- `COALESCE(price, 0)` in a total.
- A total with no currency next to it.

**Phase to address:** Data model, Purchases and money, then MCP

## Moderate Pitfalls

### Pitfall 9: Too many tools, thin descriptions, oversized responses

**What goes wrong:**
The assistant picks the wrong tool, misses fields, or fills its context with full project dumps. Generating one tool per REST endpoint for categories, projects, tasks, purchases, dependencies, blocks and notes passes 30 quickly.

**How to avoid:**
- Aim for about 12 to 18 tools. Anthropic's guidance describes 1 to 15 as the sweet spot, 15 to 30 as workable, and 30 or more as needing a different design. These are recommendations without published data. **[Documented guidance]**
- Design around questions, not tables. Suggested reads: search, project overview (state, blockers, open tasks, costs, notes list), and purchase candidates for the budget question.
- Keep read and write tools separate. Do not collapse everything into one `manage(action=...)` tool, which hides deletes from client permission controls.
- Descriptions say what the tool does, when to use it, when not to, what comes back, and units for amounts.
- Lists return short rows with IDs and a total count, with a default limit. Full text comes from fetching one item. Never put Trilium content in a list.
- Limits to design within: Claude Code caps a result at 25,000 tokens by default and warns above 10,000; Claude web and desktop allow about 150,000 characters. **[Documented]**
- Return names with IDs, so the model does not have to look up "project 17".
- Prefix names with a service name, because the budgeting app's tools will be loaded alongside.
- Return rule failures as tool results with `isError: true` and a fix: "Cannot start 'NAS build': waits on task 'Run ethernet' (task 42). Complete it or waive the dependency." The spec separates these from protocol errors so models can recover. **[Documented]**
- Make creates safe to retry. If a response is lost the call may already have run, so an assistant can add the same purchase twice. Accept an optional client-supplied key, or return a likely-duplicate notice.

**Warning signs:** tools named after HTTP routes; a routine question needing more than about four calls; any response over 10,000 tokens.

**Phase to address:** MCP. Test with 8 to 10 real prompts, including the budget one

---

### Pitfall 10: Text stored in the tracker steering the assistant

**What goes wrong:**
A product page, a clipped Trilium note or a pasted description contains instructions. The assistant reads them through MCP, then deletes or rewrites data. The user plans to connect a budgeting server too, so the same session may hold financial data.

**How to avoid:**
- Rely on recovery (Pitfall 4) rather than filters. Text filtering will not catch everything.
- Return user and note content in clearly labelled fields, separate from instructions and server messages.
- Do not return Trilium note bodies by default. Offer a separate read tool and label the output as note content.
- Offer read-only tokens. One check in the token layer covers it, and it suits assistants that only advise.
- The server should not fetch purchase links itself in v1. That avoids both server-side request forgery and importing hostile page text.

Vikunja published an advisory about project and task text being injected into a coding agent's prompt, so this is a known issue in trackers. **[Documented]**

**Phase to address:** MCP, Trilium

---

### Pitfall 11: Underestimating Trilium integration

**What goes wrong:**
Plain paragraphs render in the demo. Real notes show broken images, dead links and blank boxes, and an outage at Trilium breaks the project page.

**How to avoid:**
- **Token:** ETAPI tokens are created in Trilium's Options. A holder is trusted with full access to the knowledge base, apart from protected titles and content. Changing the Trilium password does not revoke a token. Keep it server-side, never send it to the browser or MCP output, and show only "configured" in settings. Prefer an environment variable or secret file. **[Documented]**
- **Login:** do not build on `/etapi/auth/login`. It needs the user's password, and since v0.107 a TOTP code when enabled. Ask for a token. Send it as the raw `Authorization` value, which works on all versions; the `Bearer` form needs 0.93 or later. **[Documented]**
- **Images:** content uses relative addresses such as `api/attachments/<id>/image/<name>` and `api/images/<noteId>/<name>`, sometimes with a prefix. In this app they would resolve to *this app's* `/api`. Rewrite them to a dedicated proxy route that uses ETAPI's content endpoints. **[Documented]**
- **Proxy limits:** serve only IDs that appear in an attached note, only image types, with a size limit, a timeout and `nosniff`. Otherwise it becomes a way to read the whole Trilium instance. Block SVG or serve it with a sandboxing CSP.
- **Internal links:** `#root/.../<noteId>` should open Trilium in a new tab. The last ID is the target. This needs a separate browser-facing Trilium URL, because the server may reach it at an internal Docker address.
- **Embeds:** included notes and link previews are stored as empty placeholder elements. Show a labelled link in v1. If includes are ever expanded, limit the depth. **[Documented]**
- **Other note types:** support text notes. For canvas, mermaid, files, web views and the rest, show the title, type and an "Open in Trilium" link. Allow for unknown types: the ETAPI spec's list and the application can differ.
- **Protected notes:** content returns 400 `NOTE_IS_PROTECTED`, and the title is `[protected]`. Show a clear message. Before v0.109, ETAPI could return protected titles while a protected session was open, so check `isProtected` rather than trusting the title. **[Documented]**
- **Failure states:** design for unreachable, bad token, deleted note, protected note and unsupported type. Load the note separately from the project so the page never waits on Trilium. Store the last known title so the link still means something.
- **Versions:** Trilium released 0.103 to 0.109 between May and December 2026, several with breaking changes. Call `/etapi/app-info` when testing the connection, state a minimum tested version, and keep recorded responses as test fixtures. **[Documented]**

**Warning signs:** testing only with a note written for the test; the Trilium token visible in browser network traffic.

**Phase to address:** Trilium, as its own phase after the core tracker works

---

### Pitfall 12: Reverse proxy and login assumptions

**What goes wrong:**
The web UI works behind the proxy but MCP does not, login loops, or every visitor appears to share one IP address.

**How to avoid:**
- Single sign-on proxies such as Authelia or authentik answer unauthenticated requests with a login page redirect. That breaks bearer tokens and MCP's OAuth discovery, which expects a real 401. Document exempting `/mcp` and `/.well-known/*`, and make sure those paths enforce their own authentication. **[Documented by several self-hosting projects]**
- Streamed responses need proxy buffering off. The spec recommends sending `X-Accel-Buffering: no`. Plain JSON responses for ordinary tool calls avoid most of this.
- Use one origin for the UI and API, with relative URLs. Vikunja's docs and guides show recurring trouble from public URL and CORS mismatches; a single origin removes that class of problem.
- Use one `PUBLIC_URL` setting where an absolute address is unavoidable. Log it and warn on mismatch.
- Trust `X-Forwarded-*` only from configured proxies.
- Decide whether sub-path hosting (`/tracker/`) is supported, and say so.
- Provide sample configurations for Caddy, nginx and Traefik, including the MCP path.

**Phase to address:** Deployment, Auth

---

### Pitfall 13: Unsafe or annoying first run

**What goes wrong:**
A default `admin/admin` survives into use, or the first stranger to reach a new install claims it. Alternatively, sessions drop on every restart and volume permissions stop the app from starting.

**How to avoid:**
- No default password. Create the account at first run, protected by a one-time setup code printed in the log, or take credentials from the environment. Close setup permanently afterwards.
- Generate the session secret once and save it in the data directory. Vikunja's random-per-start default causes reported logouts after each restart. **[Third-party guide citing Vikunja docs]**
- Provide a command to reset the password. With a single user there is nobody else to help.
- Limit login attempts and token failures.
- Check at startup that the data directory is writable, and name the expected user ID in the error. File ownership is a prominent topic in Vikunja's Docker docs. **[Documented]**
- Create the database file and backups readable only by the app's user. Vikunja had an advisory for world-readable ones. **[Documented]**
- Ship one container with one volume, and a health check. Publish versioned image tags, for both amd64 and arm64.

**Phase to address:** Auth, Deployment

---

### Pitfall 14: Scope creep in both directions

**What goes wrong:**
The tracker turns into either Jira (rules, required fields, custom workflows) or a small ERP (inventory, invoices, price tracking). The user has already rejected one tool for being too strict.

**How to avoid:**
- Require only a title to create anything, in the UI and over MCP. Requirements, price and link are prompts, not gates.
- Keep the five project states fixed. Tasks need only open and done, with priority if the AI use case needs it.
- Keep PROJECT.md's exclusions: no budgeting, no candidate comparison history, no Trilium editing. Kanban, gantt and quick add were offered and not chosen.
- Watch for these specific additions, each of which sounds small:

| Tempting addition | Why to wait |
|-------------------|-------------|
| Task-to-task dependencies, subtasks | Expands the graph and cycle rules. Not requested |
| Live price tracking or scraping | Fragile, and opens the server to hostile pages |
| Exchange rates | A paid or limited external service, and a source of silent errors |
| Renewal reminders | Needs notifications and scheduling; the budgeting app is a better home |
| Custom fields and statuses | Weakens MCP's fixed vocabulary |
| Asset inventory after purchase | A different product |
| Notifications, recurring tasks | Not requested, and Vikunja already does them |

- Test for daily use: adding an idea takes one field and a few seconds, and returning to a project answers "where was I?" on one screen.

**Warning signs:** a create form longer than one screen; settings that exist to switch off other features; the "where you left off" view keeps slipping behind new features.

**Phase to address:** Every phase; check at each transition

---

### Pitfall 15: Preparing too much, or too little, for multi-user

**What goes wrong:**
Too little: the app assumes one global user, and adding a second means touching every query. Too much: roles and permission tables ship in v1, slow everything down, and turn out to be the wrong design.

**How to avoid:**

| Do now (cheap) | Leave for later |
|----------------|-----------------|
| A real `users` table with one row | Roles, groups, invitations |
| `owner_id` on categories and projects; tasks and purchases inherit through the project | Per-item permissions |
| Every service function takes the acting user | A policy engine |
| MCP tokens belong to a user and carry a scope | Per-project scopes |
| History records who acted and by which route | Audit screens for administrators |
| Uniqueness scoped to owner, such as category names | Sharing UI |
| Random public IDs rather than sequential numbers | Tenant isolation |

- Put all rules in one service layer that both web and MCP call. This is the main protection: two copies of a permission check will drift apart.
- Keep the Trilium connection as an owned record rather than a global constant. Its token exposes one person's entire note collection, which matters once there are two people.
- When sharing arrives, derived data leaks first: blocker names, totals and search results from projects the viewer cannot see. Vikunja's advisories repeatedly show this pattern (related tasks in webhooks, API token scopes that miss a path, access that outlives revocation). The most recent 100 published advisories all date from August to December 2026, which suggests how much work multi-user access is for a similar product. **[Documented; the interpretation is mine]**

**Warning signs:** `LIMIT 1` to find "the user"; MCP handlers that query the database directly; a role column that nothing reads.

**Phase to address:** Data model, Auth

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Blocked as a stored status | One column | Lost underlying state, drift between views | Never |
| MCP handlers with their own database queries | Faster first tools | Rules differ between UI and AI | Never |
| Hard delete | Simple queries | One AI mistake is permanent | Never for user data |
| Generic `type` + `id` dependency links | Flexible | No database integrity, orphans | Never here; there are only two target types |
| Bearer tokens only, no OAuth | Much less work | ChatGPT cannot connect | v1, if documented |
| Trilium text notes only | Small, reliable scope | Other types show as links | v1 and possibly always |
| Computing blocked and totals on every read | No sync bugs | Slower at large scale | At personal scale, always |
| Single currency in the UI, code stored per amount | Simple forms | Some UI work later | v1 |
| No Trilium content cache | Nothing goes stale | Notes unavailable during an outage | v1, if failure is handled well |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Trilium ETAPI | Asking for the Trilium password | Ask for an ETAPI token from Options |
| Trilium images | Leaving `api/...` addresses in place | Rewrite to a restricted server-side proxy |
| Trilium URLs | One URL for both server and browser | An internal URL for fetching and an optional public one for links |
| Trilium code notes | Rendering anything with an HTML MIME type | Render only `type: text`; escape the rest |
| Claude connectors | Testing on `localhost` and assuming the web app will work | Public HTTPS on port 443, or use Claude Code locally |
| ChatGPT | Expecting it to send an API key | OAuth, or state that it is unsupported |
| Older MCP clients | Serving only the newest protocol | An SDK entry point that serves both eras |
| Budgeting app MCP | Generic names such as `search` or `list_items` | Service-prefixed tool names and explicit currency |

## Performance Traps

Expected scale is one user, tens to hundreds of projects, and a few thousand tasks and purchases. Response size matters more than database speed.

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Unbounded MCP lists | Truncated results, wrong answers | Default limits, totals, filters | Roughly 100 projects with full descriptions |
| Per-project queries for blockers and totals | Slow sidebar and overview | Fetch in one grouped query | Hundreds of projects |
| Fetching Trilium during page load | Page hangs when Trilium is slow | Load separately, short timeout | The first Trilium restart |
| Large images through the proxy | Memory spikes on small hosts | Stream with a size limit | A few large photos in one note |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| `/mcp` left open because "it's only on my LAN" | Any LAN device, or a website using DNS rebinding, gets full write access | Always require a token; validate `Origin` |
| Exempting `/mcp` from the SSO proxy without checking app auth | The write API is public | Test that an unauthenticated call returns 401 |
| Trilium token sent to the browser, logs or MCP output | Read and write access to nearly all notes | Server-side only; redact in logs |
| Note proxy accepts any ID | The tracker login exposes the whole Trilium instance | Allow only IDs found in attached notes |
| MCP tokens stored in plain text or placed in URLs | Leaks through backups and access logs | Hash at rest, header only, show once |
| Purchase links with a `javascript:` scheme | Script runs on click | Accept only http and https |
| Changing the password leaves everything signed in | A stolen session or token survives | End sessions; list and revoke tokens |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| "Blocked" with no reason shown | The user has to investigate | "Waiting on: Run ethernet (Apartment)", linked |
| Automatic state changes happen silently | The state seems to change by itself | Show what changed and why in project history |
| "Where I left off" relies on a manual note | It is always empty | Build it from recent activity, and add an optional note |
| Requirements stored but not visible beside the pick | The re-research use case fails | Show pick, requirements and decision date together |
| AI edits look the same as the user's | Hard to trust the record | Mark the source in history |
| Totals hide missing prices | False confidence | Always show the count of unpriced items |
| Archived projects vanish | The durable record appears lost | Keep them searchable and easy to list |

## "Looks Done But Isn't" Checklist

- [ ] **Blocked state:** a project In Progress before being blocked returns to In Progress. Finishing a dependency leaves a manual block in place.
- [ ] **Cycles:** rejected across project and task links, and when moving a task or restoring from trash.
- [ ] **Dependencies:** archive, delete and reopen a dependency; dependents behave as designed each time.
- [ ] **MCP delete:** delete a category with content, restore it, and compare everything including dependency links.
- [ ] **MCP update:** changing one field leaves the others untouched.
- [ ] **MCP connection:** tested from each named client through the documented proxy, not only on localhost.
- [ ] **MCP errors:** a blocked transition gives the model enough information to explain or fix it.
- [ ] **Budget prompt:** the motivating question gives a sensible answer with unpriced, blocked and subscription items in the data.
- [ ] **Totals:** correct with a null price, two currencies, quantity above one, a cancelled item and a yearly subscription.
- [ ] **Trilium:** a real note with a pasted image, table, code block, internal link, included note and link preview.
- [ ] **Trilium failure:** server stopped, token revoked, note deleted, note protected. The project page still loads.
- [ ] **Hostile notes:** script, event handlers, SVG, `javascript:` links and full-screen `position: fixed` content do nothing.
- [ ] **Upgrade:** a populated database from the previous release keeps every row.
- [ ] **Restore:** performed on a clean machine from the documented backup.
- [ ] **First run:** follow the README with a new volume. No default password, and sessions survive a restart.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Blocked stored as a status | MEDIUM | Add an underlying status, recover it from history where possible, ask the user about the rest |
| Existing dependency loop | LOW | Detect at startup or on demand, show the loop, let the user waive one link |
| AI deleted or overwrote data | LOW with trash and history; HIGH without | Restore, or recover from the latest backup |
| Float prices or a single price field | MEDIUM | Migrate to minor units; treat the old value as paid or estimated according to purchase state |
| Cascade loss in a migration | HIGH | Restore the pre-upgrade backup, fix the runner, publish a warning release |
| XSS from a note | MEDIUM | End sessions, revoke MCP and Trilium tokens, patch, review recent history |
| MCP rules drifted from the UI | MEDIUM | Move both onto a shared service layer |
| Too many tools | LOW | Merge and rename; clients reload the list, but saved prompts may need changes |
| No ownership in the schema | MEDIUM to HIGH | Add owner columns for the existing user, then audit every query |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1. Blocked as a status | Data model; State and dependencies | Block and unblock tests preserve the underlying status |
| 2. Incomplete cycle checks | State and dependencies | Mixed project and task loop tests |
| 3. Frustrating lockouts | State and dependencies; Web UI | Every refusal names its blocker and offers an exit |
| 4. Irrecoverable AI changes | Data model; MCP | Delete and restore round trip; overwritten text recovered |
| 5. MCP client compatibility | MCP | Real clients connect, using both protocol eras |
| 6. Unsafe note rendering | Trilium; CSP in Web UI | Hostile fixtures do nothing |
| 7. Migration and backup loss | Data model; Deployment | Row counts across upgrade; tested restore |
| 8. Money semantics | Data model; Purchases and money | Totals test table |
| 9. Tool design | MCP | Prompt set completes within call and size targets |
| 10. Prompt injection | MCP; Trilium | Planted instruction does no lasting damage |
| 11. Trilium details | Trilium | Real-note and failure checks |
| 12. Reverse proxy | Deployment; Auth | Sample configurations tested with MCP |
| 13. First run | Auth; Deployment | Clean install by following the README |
| 14. Scope creep | All | Review against PROJECT.md at each transition |
| 15. Multi-user retrofit | Data model; Auth | No data access without an acting user |

**Ordering implications:**
- Trash, change history, ownership, money fields and the status/blocked split all belong in the first schema. They are cheap at the start and expensive once data exists.
- The shared service layer comes before both the UI and MCP.
- Connect one trivial MCP tool from a real client early. Client and network problems are independent of the tracker's features.
- Trilium can come last. Nothing else depends on it, and it carries the most external risk.
- Migration testing starts with the second migration, not at release.

**Phases likely to need deeper research:** MCP (client support is changing quickly) and Trilium (test against the user's actual version and notes). State and dependencies needs a written rule table more than research.

## Gaps and Limits

- Trilium behaviour comes from its docs, ETAPI spec, tests and release notes. No live instance was tested, and the user's version is unknown.
- I did not test any MCP client. Support details come from vendor docs and dated guides, and may change.
- The next MCP revision is reported for 30 March 2027, so recheck before building that phase. **[Single source]**
- The SQLite section applies only if SQLite is chosen. Whether each migration tool has since fixed the cascade problem was not checked.
- No post-mortem from a directly comparable product was found. Vikunja and Wallos were used as the nearest evidence.

## Sources

**MCP**
- Specification changelog 2026-07-28: https://modelcontextprotocol.io/specification/2026-07-28/changelog
- Streamable HTTP: https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http
- Tools: https://modelcontextprotocol.io/specification/2026-07-28/server/tools
- Version compatibility: https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning
- TypeScript SDK, legacy clients: https://ts.sdk.modelcontextprotocol.io/v2/serving/legacy-clients
- Building for Claude: https://claude.com/docs/connectors/building/index
- Claude authentication types: https://claude.com/docs/connectors/building/authentication
- Claude connector troubleshooting (private addresses): https://claude.com/docs/connectors/building/troubleshooting
- Claude Code MCP: https://code.claude.com/docs/en/mcp
- ChatGPT custom MCP servers: https://developers.openai.com/api/docs/guides/custom-mcp-server
- ChatGPT plugin authentication: https://developers.openai.com/plugins/build/auth
- ChatGPT key and confirmation behaviour (third party): https://mcpeasy.net/chatgpt-custom-connector
- Cloudflare on the new revision and registration changes: https://blog.cloudflare.com/mcp-v2
- Next revision date (third party): https://alexturik.com/blog/mcp-late-2026-what-changed

**Tool design and AI safety**
- Writing tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
- Tool count guidance: https://github.com/anthropics/claude-plugins-official/blob/main/plugins/mcp-server-dev/skills/build-mcp-server/references/tool-design.md
- OWASP AI agent security: https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html
- Okta MCP confirmation flaw (third party): https://thesecguy.com/notes/okta-mcp-server-system-log-prompt-injection
- Host approval study (third party): https://theintelligentcommit.com/research/the-server-left-it-to-the-app-and-the-app-never-asked
- Agent deletion incidents: https://watcher.apolloresearch.ai/ai-agent-security/stop-ai-agent-deleting-production-database

**Dependencies**
- Jira has no built-in enforcement: https://community.atlassian.com/forums/Jira-questions/How-to-enforce-Blocked-by-feature-within-sub-tasks/qaq-p/2827391
- Enforcement add-on with override: https://community.atlassian.com/forums/discussion/3287532/dependency-guard-enforce-is-blocked-by-without-scripting
- Asana dependencies do not lock (third party): https://workmanagementhub.com/asana-task-dependencies-not-working-2026
- Loops, simultaneous edits and waivers (third party): https://lorixen.com/resources/task-dependencies-blocking-work-business-app

**Money**
- Wallos mixed-currency totals: https://github.com/ellite/Wallos/issues/993
- Wallos 1:1 conversion: https://github.com/ellite/Wallos/issues/445
- Wallos one-time purchase shown as zero: https://github.com/ellite/Wallos/issues/1371
- Wallos billing-cycle arithmetic: https://github.com/ellite/Wallos/issues/1274

**Trilium**
- ETAPI guide: https://docs.triliumnotes.org/user-guide/advanced-usage/etapi
- ETAPI specification: https://github.com/TriliumNext/Trilium/blob/main/apps/server/src/assets/etapi.openapi.yaml
- Protected content test: https://github.com/TriliumNext/Trilium/blob/main/apps/server/spec/etapi/note-content.spec.ts
- Links and embeds format: https://github.com/TriliumNext/Trilium/blob/main/docs/Developer%20Guide/Developer%20Guide/Interoperability/Trilium%20database%20format/Note%20types/Links%20and%20embeds.md
- Security policy and trust model: https://github.com/TriliumNext/Trilium/blob/main/SECURITY.md
- HTML attachments served inline: https://github.com/TriliumNext/Trilium/security/advisories/GHSA-gvqc-w7wh-q8w8
- Unsanitized SVG: https://github.com/TriliumNext/Trilium/security/advisories/GHSA-mv34-rvfg-f6mg
- Release notes: https://github.com/TriliumNext/Trilium/releases
- DOMPurify threat model: https://github.com/cure53/DOMPurify/wiki/Security-Goals-%26-Threat-Model

**Self-hosting**
- SQLite WAL: https://sqlite.org/wal.html
- SQLite corruption and safe copies: https://sqlite.org/howtocorrupt.html
- SQLite table changes: https://www.sqlite.org/lang_altertable.html
- Drizzle cascade loss: https://github.com/drizzle-team/drizzle-orm/issues/5782
- Knex cascade loss: https://github.com/knex/knex/pull/6615
- WAL copy test (third party): https://www.bigiron.cc/guides/sqlite-database-is-locked-in-self-hosted-apps-wal-and-busy-timeout
- Vikunja Docker permissions: https://vikunja.io/docs/full-docker-example
- Vikunja public URL and CORS: https://vikunja.io/docs/installing
- Vikunja common mistakes (third party): https://diylabhub.com/vikunja
- Vikunja advisories: https://github.com/go-vikunja/vikunja/security/advisories
- SSO proxies and MCP: https://github.com/edspencer/paddock-deploy/issues/15 and https://lmgarret.github.io/polar-flow-mcp/guides/expose-securely

---
*Pitfalls research for: self-hosted project tracker with MCP and Trilium integration*
*Researched: 2026-12-29*
