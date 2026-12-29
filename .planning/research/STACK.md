# Stack Research

**Domain:** Self-hosted, single-user project tracker with a web UI and a first-class MCP server
**Researched:** 2026-12-29
**Confidence:** HIGH on versions and compatibility (registries checked and a spike run today); MEDIUM on frontend and product-fit choices, which are judgment

## Addendum 2026-12-29: Bun and PostgreSQL (supersedes Node and SQLite below)

The user chose PostgreSQL and asked for Bun with a bundled runtime. Everything below about Node, `@hono/node-server`, better-sqlite3, SQLite settings, SQLite migrations and SQLite backups no longer applies. The Hono, Better Auth, MCP, Trilium and React findings still do.

**Spiked today** with Bun 1.5.0, PostgreSQL 18, `pg` 8.23.1 and the other versions listed below. `bun build --compile` produced one executable, run in a plain `debian:trixie` container with no runtime installed:
- Worked: embedded React page and SQL file, Better Auth tables and sign-up, API key creation, 401 without or with a bad token, 15 MCP tool calls writing in Kysely transactions, a 2025-06-18 `initialize`, sanitize-html.
- Size: 156 MB (x64). Memory just after the test: about 41 MB.
- The arm64 executable built (140 MB) but was not run.
- Not tested: Tailwind and shadcn in the Bun build, a real LXC, Alpine/musl, long-running stability, Bun as test runner.

**Notes for planning:**
- Node's extra adapter is not needed; `Bun.serve` takes `app.fetch`.
- Keep Kysely with hand-written SQL migrations. PostgreSQL can roll back most schema changes in a transaction. Take an advisory lock so two starts cannot migrate at once.
- "Check blockers, then change state" is no longer serialized for free. Lock the affected rows or use serializable transactions.
- `uuidv7()` is built in only from PostgreSQL 18. Generate IDs in the app if older versions must work.
- Backups use `pg_dump`, which is not in the executable and must not be older than the server. An LXC backup does not include an external database.
- A Better Auth type-check regression was reported for a Bun 1.5.0 canary (oven-sh/bun#50618). The spike built without type-checking, so check this early.
- The Android client shares no TypeScript types. Publish an OpenAPI description of the API.

## The Stack in One Paragraph

One TypeScript package, one Node process, one SQLite file, one container. **Hono** serves the JSON API, the built **React** app and the **MCP** endpoint on a single port. All three call the same domain service functions, so dependency rules cannot differ between web and AI. **Kysely** over **better-sqlite3** handles data, with hand-written SQL migrations. **Better Auth** handles the login and API tokens, and offers an upgrade path to OAuth for MCP and later multi-user access.

Evidence labels used below:
- **[spike]**: run locally today with the exact versions listed
- **[docs]**: official docs, spec or source
- **[registry]**: npm, Docker Hub or GitHub release data
- **[judgment]**: opinion, not a verified fact

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Node.js | 26 LTS (26.15.1) | Runtime | Active LTS since 2026-10-28, supported to 2029-04. Node 24 is already in maintenance. | HIGH [docs] |
| TypeScript | 7.1.2 | Language | One language and shared types across DB, API, MCP and UI, so coding agents get compiler feedback on every change. | HIGH [registry, spike] |
| Hono | 5.0.6 | HTTP server | Small, and uses web-standard `Request`/`Response`, which both the MCP SDK and Better Auth accept directly. `hono/client` gives a typed API client with no code generation. | HIGH on fit [spike]; MEDIUM on maturity (5.0 shipped 2026-12-08) |
| @hono/node-server | 2.2.0 | Node adapter and static files | Supports Hono 4 and 5. | HIGH [spike] |
| SQLite via better-sqlite3 | 13.2.0 (SQLite 3.54.1) | Database | No second container and one file to back up. Synchronous transactions make "check blockers, then change state" simple to get right. Trilium pins the same version. | HIGH [spike] |
| Kysely | 0.29.10 | Typed query builder | Close to plain SQL, including recursive CTEs for dependency graphs. Better Auth already uses it internally. Avoids the Drizzle migration bug below. | HIGH [spike] |
| @modelcontextprotocol/server | 2.6.0 | Official MCP SDK (v2) | Stable v2 line, implements spec 2026-07-28 and also serves older clients. | HIGH [docs, spike] |
| Better Auth | 1.7.32 | Login, sessions, tokens | Password hashing, sessions and API keys that would otherwise be hand-written security code. Has MCP OAuth and organization plugins for later. | HIGH on function [spike]; MEDIUM on choice |
| React | 19.3.1 | UI | Largest component ecosystem and the best coverage in coding agents. | MEDIUM [judgment] |
| Vite | 8.4.6 | Frontend build | Standard SPA build; no server rendering needed behind a login. | HIGH [spike] |
| Tailwind CSS | 4.3.5 | Styling | Vikunja's own frontend uses 4.3.5, so its spacing and density can be matched closely. | HIGH [docs, spike] |
| shadcn/ui on Base UI | CLI 4.24.1, @base-ui/react 1.10.0 | Components | Copied into the repo, so agents can edit them. Includes a Sidebar component that suits the Vikunja-like layout. Base UI is now shadcn's default. | MEDIUM (not exercised in the spike) |

### Supporting Libraries

| Library | Version | Purpose | When to Use | Confidence |
|---------|---------|---------|-------------|------------|
| zod | 4.6.7 | Validation | One schema per operation, reused by HTTP routes and MCP tools | HIGH [spike] |
| @hono/zod-validator | 0.9.3 | Route validation | Every write route | HIGH [registry] |
| @better-auth/api-key | 1.7.32 | API tokens | MCP and script access. Must stay on the same version as `better-auth` | HIGH [spike] |
| @tanstack/react-router | 1.172.1 | Routing | Typed routes and URL state | HIGH [spike] |
| @tanstack/react-query | 5.109.0 | Server state | All reads and writes; refetch on focus shows changes an AI made | HIGH [spike] |
| sanitize-html | 2.19.0 | HTML sanitizing | Trilium notes, on the server | HIGH [spike] |
| react-markdown | 10.1.0 | Markdown | Project descriptions and purchase requirements, if stored as Markdown | MEDIUM |
| @tailwindcss/typography | 0.5.20 | Prose styles | Rendered notes | MEDIUM |
| lucide-react | 1.96.0 | Icons | shadcn's usual icon set | HIGH [registry] |
| sonner | 2.0.8 | Toasts | Save and error feedback | MEDIUM |
| pino | 10.4.0 | Logging | JSON logs to stdout; redact `authorization` and `cookie` | MEDIUM |

Do not add at the start: a client state library, a form library, a drag-and-drop library, a job queue or Redis. Nothing in the v1 requirements needs them.

### Development Tools

| Tool | Version | Purpose | Notes |
|------|---------|---------|-------|
| Vitest | 5.1.2 | Tests | Use in-memory SQLite. Focus on dependency rules, migrations and MCP tools |
| Playwright | 1.66.1 | Browser tests | A few smoke flows only |
| Biome | 2.6.12 | Lint and format | One fast tool and config instead of ESLint plus Prettier |
| MCP Inspector | 2.21.0 | Manual MCP testing | Has a CLI mode usable in CI |
| npm | bundled with Node | Packages | One package, so a workspace manager adds nothing |

## Key Decisions in Detail

### 1. Kysely, not Drizzle: a reproduced data-loss bug

Drizzle is the popular default, but it is a poor fit for a durable record on SQLite today.

- SQLite needs a table rebuild for many column changes. Drizzle Kit writes `PRAGMA foreign_keys=OFF`, drops the old table and renames the new one.
- Drizzle's migrator runs this inside a transaction, where SQLite ignores that pragma. Dropping the parent table then triggers `ON DELETE CASCADE`.
- **Reproduced today:** adding only `.default('x')` to a parent column took its child table from **3 rows to 0**, with no error. It happened on `0.45.4` (latest) **and** `1.0.0-rc.6`. [spike]
- Drizzle 1.0 also has no release date, and it changes the migration folder format.

**Migration approach to use:**
- Numbered `.sql` files applied at startup by a small runner. Do not rely on Kysely's own migrator: its SQLite adapter reports no transactional DDL support, so a failed migration can be left half applied.
- Order matters: back up the file, set `foreign_keys=OFF` **outside** the transaction, begin, apply, run `PRAGMA foreign_key_check`, commit, then turn foreign keys back on. This order kept all child rows in the spike.
- Test every migration against a populated database and compare row counts.

**SQLite settings:** `journal_mode=WAL`, `foreign_keys=ON`, `busy_timeout=5000`. Keep the file on a local volume, since WAL does not work over network filesystems such as NFS or SMB.

### 2. MCP: SDK v2, stateless Streamable HTTP

- The current spec is **2026-07-28**. It removed the `initialize` handshake, protocol sessions, `Mcp-Session-Id` and the GET stream. HTTP+SSE is long superseded. [docs]
- `@modelcontextprotocol/sdk` (1.32.3) is the **v1** line. It gets fixes for at least six months after 2026-07-27, so that guarantee ends about now. Much training data and many tutorials still use it.
- Use `createMcpHandler(factory)` and mount `handler.fetch` at `POST /mcp`. By default it also answers 2025-era clients statelessly. The spike passed with both a v2 client and a raw 2025-06-18 `initialize`.
- **Skip `@modelcontextprotocol/hono`.** Its peer range is `hono ^4.11.4`, so it conflicts with Hono 5, and it is not needed. The core package exports `requireBearerAuth`, `hostHeaderValidationResponse` and `originValidationResponse`.
- `Origin` validation is a MUST in the spec. Take allowed hosts from the configured public URL.
- Give tools an `outputSchema` with structured results, and set `readOnlyHint` and `destructiveHint`. Deletes are allowed, so clients should be able to prompt for them.
- Skip stdio in v1. Every target client reaches a homelab server over HTTP.

### 3. Auth: one user, sessions for the web, API keys for MCP

| Surface | Mechanism |
|---------|-----------|
| Web | Better Auth email/password plus `username` plugin, HTTP-only cookie session |
| MCP and scripts | Better Auth API key as `Authorization: Bearer <key>`, checked in the `requireBearerAuth` verifier |
| Later: OAuth for MCP | `@better-auth/mcp` + `@better-auth/cimd` (1.7.32), which target the 2026-07-28 spec |
| Later: multi-user and RBAC | Better Auth admin and organization plugins |

Details that will cause bugs if missed:
- **API keys default to 10 requests per 24 hours.** In the spike, 10 of 25 checks passed, then `RATE_LIMITED`. Set `rateLimit: { enabled: false }` or a high limit. [spike]
- `requireBearerAuth` rejects a token with no `expiresAt`. For non-expiring keys, the verifier must return a short synthetic expiry. [docs]
- `disableSignUp: true` also blocks server-side `signUpEmail`. First-run setup needs its own route that works only while there are zero users. [spike]
- Better Auth requires an email on the user record even when people sign in by username.
- Generate the auth secret on first start and store it in the data volume, unless one is supplied.

**Is a static key acceptable for MCP?** Yes for v1. Authorization is optional in the spec, and Claude Code documents `--header "Authorization: Bearer ..."`. For claude.ai connectors, Anthropic's docs list request headers on all plans, while other sources describe a limited beta, so treat that as **MEDIUM**. OAuth is the fallback there, and a hosted client also needs the server reachable from the internet.

### 4. Data choices that keep multi-user cheap

- Put `owner_id` on top-level records (categories, projects) from the first migration.
- Pass an actor (`userId`, `source: web | mcp`) into every service function, and keep authorization checks in that layer.
- Use text IDs (UUIDv7), store money as integer minor units plus a currency code, and store times as UTC.
- Stay on SQLite for household-scale multi-user. Do not build a Postgres abstraction now.

### 5. Trilium: small ETAPI client, sanitized on the server

Current release is TriliumNext **v0.109.0** (2026-12-25). Endpoints needed: [docs]

| Endpoint | Use |
|----------|-----|
| `GET /etapi/app-info` | Connection test |
| `GET /etapi/notes?search=` | Note picker |
| `GET /etapi/notes/{id}` | Title, type, `isProtected`, and `blobId`, which acts as a content hash for caching |
| `GET /etapi/notes/{id}/content` | Note HTML |
| `GET /etapi/attachments/{id}/content` | Embedded images |

Write this as about 100 lines over `fetch` with Zod checks. The `trilium-etapi` npm package was last published in June 2024.

**Token risk:** ETAPI has no read-only token. The only permission flags in the current source are `notifications:read` and `notifications:write`. The stored token can edit or delete notes, so keep it server-side, never return it from the API or MCP, and expose only GET calls.

**Safe rendering:**
1. The server fetches the note. The browser never contacts Trilium and never sees the token.
2. Show a clear message for protected notes, which ETAPI refuses with a 400. Support `text` notes first; show `code` as escaped text and link out for other types.
3. Clean with **sanitize-html** using an allowlist of tags, attributes and styles. Drop scripts, iframes, forms, SVG and event handlers. ETAPI content is not guaranteed clean: Trilium's own source warns that content written through ETAPI or sync may hold malicious scripts.
4. In the same pass, rewrite image paths such as `api/attachments/{id}/image/...` to an authenticated app proxy, and `#root/...` links to the Trilium web address. The attachment rewrite was tested. [spike]
5. The proxy serves only raster image types, with `X-Content-Type-Options: nosniff`, and only for images found in an attached note.
6. Add a Content Security Policy with `script-src 'self'` as a second barrier.
7. Included notes (`.include-note`), Mermaid blocks and math need extra handling. Show a link or the source in v1.

sanitize-html is preferred over DOMPurify because the work is on the server, where DOMPurify needs a simulated DOM. Its standalone GitHub repo is archived only because it moved into the `apostrophecms/apostrophe` monorepo; 2.19.0 shipped 2026-12-16.

### 6. Docker packaging

- Multi-stage build on `node:26-trixie-slim`; final stage holds production dependencies, server code and the built frontend.
- **Use `npm ci --omit=dev --ignore-scripts`.** Without the flag, the build failed in the slim image because npm tried to compile better-sqlite3. The package now bundles prebuilt binaries, including linux x64 and arm64, and ran correctly with scripts skipped. [spike]
- Run as the `node` user, with one volume at `/data`, one port and a `/healthz` check.
- Publish `linux/amd64` and `linux/arm64` to GHCR from GitHub Actions.
- Ship a `compose.yaml` with one service. Require only the public URL; Trilium settings are optional.
- Back up with SQLite's online backup API or `VACUUM INTO`. Copying a live WAL database file can produce a bad backup.
- Document HTTPS through the user's reverse proxy. Do not bundle one.

## Installation

```bash
# Core
npm install hono@5.0.6 @hono/node-server@2.2.0 @hono/zod-validator@0.9.3 zod@4.6.7 \
  better-sqlite3@13.2.0 kysely@0.29.10 \
  better-auth@1.7.32 @better-auth/api-key@1.7.32 \
  @modelcontextprotocol/server@2.6.0 sanitize-html@2.19.0 pino@10.4.0

# Frontend
npm install react@19.3.1 react-dom@19.3.1 @tanstack/react-router@1.172.1 \
  @tanstack/react-query@5.109.0 @base-ui/react@1.10.0 lucide-react@1.96.0 \
  sonner@2.0.8 react-markdown@10.1.0

# Dev dependencies
npm install -D typescript@7.1.2 vite@8.4.6 @vitejs/plugin-react@6.4.0 \
  tailwindcss@4.3.5 @tailwindcss/vite@4.3.5 @tailwindcss/typography@0.5.20 \
  vitest@5.1.2 @playwright/test@1.66.1 @biomejs/biome@2.6.12 \
  @modelcontextprotocol/client@2.6.0 @types/node@26 @types/react @types/react-dom \
  @types/better-sqlite3@9.6.0 @types/sanitize-html@2.16.2

# Components
npx shadcn@4.24.1 init
```

Commit the lockfile and pin exact versions. All packages above installed together today with npm 12 and no peer conflicts (the shadcn step was not run). Two expected messages:
- npm 12 reports that it blocked better-sqlite3's install script. That is fine; the bundled binary is used.
- `npm audit` shows 2 moderate advisories, both from `postcss-selector-parser` under `@tailwindcss/typography`. It is a build-time dependency processing our own CSS; production dependencies showed 0. Do not run `npm audit fix --force`, which would downgrade the plugin.

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| TypeScript + Hono | Go, single binary | If the smallest image and memory use matter more than one shared language. Vikunja uses a Go backend. You would maintain two languages and separate API types |
| TypeScript + Hono | Python + FastAPI | If the maintainer strongly prefers Python. Also splits the types |
| Hono 5 | Hono 4.13.28 | If an unforeseen Hono 5 problem appears. The 4.x line is still released and all chosen packages accept it |
| Hono | Fastify 5.12.10 | If its plugin ecosystem is needed. Needs an adapter layer for MCP and auth |
| React | Svelte 5 / SvelteKit 3 | If the maintainer prefers it; a good fit technically, with fewer ready components |
| SPA + API | Next.js or TanStack Start | If public, indexable pages were needed. They are not |
| SQLite | PostgreSQL | If many concurrent writers or several app instances become real |
| better-sqlite3 | `node:sqlite` | Once stable. It is still a release candidate in Node 26 |
| Better Auth | Hand-written sessions and tokens | If its schema feels too heavy. Smaller now, but MCP OAuth later becomes much harder |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Drizzle ORM/Kit on SQLite | Reproduced silent child-row deletion in migrations | Kysely plus SQL migrations |
| `@modelcontextprotocol/sdk` | v1 line, near the end of its stated support window | `@modelcontextprotocol/server` |
| `@modelcontextprotocol/hono`, `@hono/mcp` | First is limited to Hono 4; second depends on the v1 SDK | `createMcpHandler` directly |
| HTTP+SSE transport, MCP sessions | Superseded and removed from the spec | Stateless Streamable HTTP |
| A separate MCP process | Second deployable, and rules can drift from the web app | `/mcp` route in the same process |
| Tokens in the MCP URL | Spec forbids access tokens in query strings; they leak into logs | `Authorization` header |
| Raw Trilium HTML or a Trilium iframe | Script injection, token exposure and login problems | Server-side fetch and sanitize |
| `openapi-typescript` for ETAPI | Peer range is TypeScript 5 only; five endpoints do not justify it | Small hand-written client |
| Postgres, Redis, microservices | More for each homelabber to run, with no v1 benefit | One container and SQLite |

## Stack Patterns by Variant

**If OAuth-only MCP clients must work in v1:**
- Add `@better-auth/mcp` and `@better-auth/cimd`, and make an HTTPS public URL mandatory
- Because the token issuer and resource identifiers depend on that URL; keep API keys for local clients

**If multi-user access is added:**
- Enable the organization plugin and add membership checks in the service layer
- Because `owner_id` and the actor argument already exist, this is additive

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| hono@5.0.6 | @hono/node-server@2.2.0, @hono/zod-validator@0.9.3 | Installs without peer conflicts |
| hono@5.0.6 | @modelcontextprotocol/hono@2.0.2 | **Conflict**: needs Hono 4 |
| better-auth@1.7.32 | kysely 0.28.17+ or 0.29.x | Kysely 0.30 is in beta; do not jump ahead of Better Auth |
| better-auth@1.7.32 | @better-auth/* 1.7.32 | Upgrade together |
| zod@4.6.7 | MCP SDK, Better Auth, Hono validator | A single deduplicated copy installs |
| typescript@7.1.2 | Vite 8.4.6, TanStack, Hono client | Type-check and build passed, with `skipLibCheck: true` |
| hono@5 | Node 22.12+ | ESM only; use `moduleResolution: bundler` |

## What Was Tested, and What Was Not

**Passed in throwaway projects outside the repo:** Better Auth tables, sign-up, username sign-in and API key; bearer-protected MCP tool call from a v2 client; a 2025-era handshake; 401 without a token; the safe migration order; sanitizing sample HTML; a type-checked React build; and the backend running in a Node 26 container on amd64.

**Not tested:** a live Trilium server, real Claude clients, shadcn components, arm64, the MCP OAuth flow, or production image size. The unoptimized spike image showed as 505 MB in Docker, so measure and trim it in the packaging phase.

## Open Questions

1. Which AI clients must work first? Claude Code needs only an API key; claude.ai may need OAuth and public access.
2. Is a full-access Trilium token acceptable to users? There is no read-only option today.
3. Which Trilium content beyond text and images matters (included notes, Mermaid, math)?
4. Is one currency per install enough?

## Sources

- npm registry, Docker Hub and GitHub releases, queried 2026-12-29: versions, dates and peer ranges (HIGH)
- https://nodejs.org/api/sqlite.html and the nodejs/Release schedule: `node:sqlite` status, LTS dates (HIGH)
- https://modelcontextprotocol.io/specification/2026-07-28 (changelog, Streamable HTTP, authorization) (HIGH)
- https://github.com/modelcontextprotocol/typescript-sdk (README; Hono, legacy-client and authorization guides) (HIGH)
- https://better-auth.com/docs (MCP, API key, Hono, SQLite) (HIGH)
- https://hono.dev/docs/guides/migrating-to-v5 (HIGH)
- https://github.com/drizzle-team/drizzle-orm/discussions/6684: bug report, then reproduced locally (HIGH)
- https://orm.drizzle.team/docs/upgrade-v1 and third-party upgrade guides: 1.0 status (MEDIUM)
- https://github.com/TriliumNext/Trilium (ETAPI OpenAPI file, ETAPI source, sanitizers, user guide) (HIGH)
- https://claude.com/docs/connectors/building/authentication and https://code.claude.com/docs/en/mcp (HIGH); beta status of request headers from third-party pages and a GitHub issue (MEDIUM)
- https://ui.shadcn.com/docs/changelog and Vikunja's `frontend/package.json` (HIGH)

---
*Stack research for: self-hosted project tracker with MCP*
*Researched: 2026-12-29*
