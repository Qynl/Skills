# Freebuff Sites Deployment Playbook

Use Freebuff Sites for compatible companion web apps, dashboards, documentation portals, lightweight admin tools, APIs, and prototypes. It is not a Roblox game runtime and does not replace Roblox publishing.

## What Sites provides

The documented Sites platform runs on Cloudflare Workers plus static assets. It separates:
- **Saved project:** the site record and its code.
- **Dev preview:** a running development server, not a publication.
- **Sites Preview:** a published, internet-reachable environment.
- **Production:** a separate published environment for real visitors.

Optional resources include a D1 SQLite-compatible database, R2 object storage, secrets, sign-in, and managed realtime. Preview and Production have separate resources and must be provisioned/deployed separately.

## Suitable Roblox-adjacent projects

- Game companion website and patch notes.
- Public documentation and help centre.
- Private development dashboard.
- Playtest feedback collector.
- Community event schedule.
- Server-side leaderboard or analytics viewer, if data source and privacy rules allow.
- Internal asset/catalogue browser.
- Small admin interface with server-authorised actions.

Do not use Sites as a substitute for Roblox DataStores or as an authoritative runtime for in-game state unless a deliberate architecture and security model justify it.

## Build and deployment workflow

1. Read the actual project and determine whether it fits Workers-compatible hosting.
2. Check starter templates before building from an empty project. A template is a starting point, not verified production code.
3. Define routes, data model, auth requirements, abuse controls, and acceptance criteria.
4. Implement locally/in the workspace and run the project's build.
5. Inspect the prepared deployment artifacts. Sites receives prepared artifacts; it does not run arbitrary project build commands for you.
6. Publish to **Preview** only when the user has authorised an internet-reachable preview.
7. Open the published preview and test pages, API routes, authentication, database reads/writes, file handling, and error states.
8. Inspect logs/analytics and repair issues.
9. Ask for explicit approval before publishing **Production**.
10. After production publication, verify the live address and critical user journeys.

## Runtime compatibility

Sites is designed for Workers-compatible code and static assets. It is not a general persistent VM:
- Do not assume a long-running Node/Python server, container, daemon, or persistent local filesystem will work.
- Check every framework/library against the supported Workers adapter.
- A local dev preview does not prove deployment compatibility.
- A successful upload/deploy does not prove the site works. Open it and test the actual routes.

## Data architecture

- D1 is for relational rows and application state.
- R2 is for binary objects and uploads.
- Store object metadata in D1; do not put large base64 files into SQL.
- Keep secrets in the platform's secret manager, never in source code or chat.
- Use parameterised SQL and idempotent migrations.
- Scope every query by authenticated user and verify ownership on the server.
- Preview and Production databases/buckets are isolated. Provision each intentionally.
- Realtime is ephemeral: it does not provide permanent history, missed-event replay, or automatic database change subscriptions. Persist durable messages/state in the database and reload after reconnect.
- Realtime tickets and room membership must be authorised server-side. Never trust a client-supplied user or room identity.

## Security gates

- Sign-in alone does not authorise access. Check user identity and resource ownership on every server request.
- Rate-limit writes and sensitive endpoints.
- Validate all client input and enforce server-side permissions.
- Keep Preview free of real customer data and live secrets because its address is publicly reachable once published.
- Ask before connecting billing, payments, external accounts, or production data.
- Never put credentials into public assets, logs, or repository files.

## Quota and portability review

Before choosing Sites for a real project, inspect current limits for invocations, CPU time, D1 row writes/reads, object operations, storage, realtime, and publication slots. Quotas are shared across sites and environments; do not hardcode old numbers into application logic.

Document the exit path:
- Export D1 through the documented authenticated export process.
- Download object files and copy them to the intended destination.
- Recreate secrets and bindings manually in the destination.
- Test the migrated deployment before changing traffic.

## Completion evidence

Report:
- Framework and Workers compatibility evidence.
- Build command and result.
- Preview and Production states separately.
- Exact URLs only when returned by the platform.
- Routes and user journeys tested.
- Database, storage, auth, and realtime checks.
- Quota assumptions and known limits.
- Whether production publishing was explicitly approved.
