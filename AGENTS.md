<!-- GSD:project-start source:PROJECT.md -->

## Project

**Homelabby**

A simple, self-hosted project tracker for homelabbers and tinkerers who have more project ideas than they can keep in their head. It organizes projects into categories and keeps each project's description, tasks, purchases, dependencies and planning notes together as a durable record of what was found, researched and bought, and where things stand. It has a clean, Vikunja-inspired web interface and first-class MCP tools so an AI assistant can read and maintain the same data.

**Core Value:** Everything about every project is in one browsable place, so the user can return to any project and immediately know where it stands, what was decided, and what was bought or still needs buying.

### Constraints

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
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Chosen Stack

| Technology | Version | Purpose | Notes |
|------------|---------|---------|-------|
| Bun | 1.5.0 | Runtime, compiled to one executable | User's choice. Spiked |
| TypeScript | 7.1.2 | Language | Shared by server, web UI and MCP |
| Hono | 5.0.6 | HTTP server | Shipped 2026-12-08; 4.13.28 is the fallback. `Bun.serve` takes `app.fetch`, so no adapter |
| PostgreSQL | 17 or newer | Database | User's choice; they run 17.11. Test on 17 and 18 |
| pg | 8.23.1 | PostgreSQL driver | Spiked |
| Kysely | 0.29.10 | Typed query builder | Hand-written SQL migrations. Do not move to 0.30 ahead of Better Auth |
| @modelcontextprotocol/server | 2.6.0 | MCP SDK v2 | Implements spec 2026-07-28 and serves older clients |
| Better Auth, @better-auth/api-key | 1.7.32 | Login, sessions, tokens | Keep both on the same version |
| React | 19.3.1 | Web UI | |
| Tailwind CSS | 4.3.5 | Styling | Same version as Vikunja's frontend |
| shadcn/ui on Base UI | CLI 4.24.1, @base-ui/react 1.10.0 | Components | Has a Sidebar component. Not tested |
| zod | 4.6.7 | Validation | One schema per operation, shared by API routes and MCP tools |
| sanitize-html | 2.19.0 | Cleaning Trilium notes | On the server. Spiked |
| @tanstack/react-router, @tanstack/react-query | 1.172.1, 5.109.0 | Routing, server state | Refetch on focus shows changes the AI made |

## Decide in Phase 1 Planning

- Frontend build: Vite 8.4.6 with its Tailwind plugin built cleanly on Node; Bun's own bundler embedded a plain React page. Neither has been tested with Tailwind and shadcn inside the compiled executable.
- Test runner: Vitest or `bun test`. Tests need a real PostgreSQL.
- OpenAPI generation: not researched. API-01 needs a documented API that a Kotlin client can use.

## Database Rules

- Migrations are numbered SQL files embedded in the executable and applied at startup, each in a transaction. Take an advisory lock so two starts cannot migrate at once.
- Statements that cannot run in a transaction, such as `CREATE INDEX CONCURRENTLY`, would break the full-rollback promise in HOST-02. Avoid them.
- "Check blockers, then change state" needs row locks or serializable transactions.
- Generate UUIDv7 IDs in the app; the built-in `uuidv7()` needs PostgreSQL 18.
- Store money as integer US cents and times as UTC.
- Put `owner_id` on categories and projects from the first migration.
- Test each migration against a populated database and compare row counts.
- Backups use `pg_dump`, which is not in the executable and must not be older than the server. An LXC backup does not include an external database.

## MCP Rules

- Mount `createMcpHandler(factory).fetch` at `/mcp` in the same process, stateless.
- Tools and API routes call the same service functions, passing an actor that says who made the change.
- Validate `Origin`, taking allowed hosts from the configured public URL.
- Return 401 or 403 only for real token failures, because Hermes parks a server that sends them.
- Expose archive and restore, but no permanent delete.
- Set `readOnlyHint` and `destructiveHint`, and return structured results.

## Auth Rules

- Web: Better Auth email/password with a cookie session. MCP: API key as `Authorization: Bearer <key>`.
- API keys default to 10 requests per 24 hours. Disable or raise that limit.
- `requireBearerAuth` rejects a token with no `expiresAt`, so return a short synthetic expiry for keys that do not expire.
- `disableSignUp: true` also blocks server-side sign-up. First-run setup needs its own route, open only while there are no users and protected by a one-time code.
- Generate the auth secret on first start and keep it, unless one is supplied.

## Trilium Rules

- Write a small ETAPI client over `fetch`. The token has full access, so keep it on the server and check every read, write and image against the app's folder.
- `blobId` acts as a content hash, useful for caching and for spotting edits since the last read.
- Sanitize note HTML on the server with an allowlist, rewrite image paths to an authenticated proxy, and serve only raster images from the project's note.
- Add a Content Security Policy with `script-src 'self'`.
- Writes, folder limits and recovery are not researched or tested yet.

## Packaging Rules

- Linux x64 executable for a Proxmox LXC, run as a system service under its own user.
- Docker image containing the same executable, with a compose file that can include PostgreSQL.
- Document HTTPS through the user's reverse proxy. Do not bundle one.

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `@modelcontextprotocol/sdk` | Old v1 line, near the end of support | `@modelcontextprotocol/server` |
| `@modelcontextprotocol/hono`, `@hono/mcp` | Need Hono 4 or the v1 SDK | `createMcpHandler` directly |
| HTTP+SSE transport, MCP sessions | Removed from the spec | Stateless Streamable HTTP |
| A separate MCP process | Rules could drift from the web app | `/mcp` in the same process |
| Tokens in URLs | They leak into logs | `Authorization` header |
| Raw Trilium HTML or an iframe | Script injection and token exposure | Fetch and sanitize on the server |
| Redis, job queues, microservices | More to run, with no v1 benefit | One process and PostgreSQL |

## What Was Tested

- Passed on Bun 1.5.0 with PostgreSQL 18, compiled and run in a plain `debian:trixie` container: embedded React page and SQL file, sign-up, API key creation, 401 for a missing or bad token, 15 MCP calls writing in transactions, an older-style `initialize`, HTML sanitizing.
- Size: 156 MB for x64. Memory just after the test: about 41 MB.
- Built but not run: the arm64 executable.
- Not tested: PostgreSQL 17, a real LXC, Alpine, type-checking on Bun, Tailwind and shadcn in the compiled build, long-running stability, Hermes, a live Trilium server.
- Watch: a Better Auth type-check regression was reported for a Bun 1.5.0 canary (oven-sh/bun#50618).
## Sources
- Local spikes, npm registry and GitHub releases, 2026-12-29
- https://modelcontextprotocol.io/specification/2026-07-28
- https://github.com/modelcontextprotocol/typescript-sdk
- https://better-auth.com/docs
- https://hono.dev/docs/guides/migrating-to-v5
- https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp
- https://github.com/TriliumNext/Trilium
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
