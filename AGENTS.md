## Quick Reference

- **Format code**: `bun fix`
- **Check for issues**: `bun check`
- **Typecheck**: `bun check-types`

When adding new imports, always add the code that uses the import before or in the same edit as the import statement. Never add an import in isolation — the linter will strip unused imports, causing failures on the next pass.

## Architecture

Bun monorepo with Turborepo. Cloud dev environment product — users connect GitHub repos, provision E2B sandboxes, and interact via chat sessions, terminals, and port previews.

**Data flow:** User action → React UI (`packages/app`) → Convex (`packages/backend`) for persistent data OR RivetKit actor (`apps/server`) for live session state → E2B sandbox (runs sandbox-agent for AI chat, PTY for terminals, port forwarding for previews).

## Monorepo Layout

```
apps/
  web/              Vite + React frontend, deployed to Cloudflare Pages
  server/           Cloudflare Worker + Durable Objects (RivetKit actors)
  desktop/          Electron app (currently unused) 

packages/
  app/              Shared React components, hooks, routes, and stores
  backend/          Convex backend (schema, queries, mutations, actions)
  infra/            Cloudflare infrastructure-as-code (Alchemy)
  config/           Shared tsconfig, runtime stage config
  env/              Typed environment variables (web + server)
  logger/           Pino logger
```

## Frontend — `packages/app/`

TanStack Router (file-based routing in `src/routes/`), TanStack Query, Zustand stores, shadcn/ui. Auth via Better-Auth client. Connects to RivetKit actors for live session/terminal/preview state.

## Convex Backend — `packages/backend/convex/`

Persistent data: repositories, environments, spaces, snapshots. Schema in `schema.ts`. Use `authedQuery`/`authedMutation` wrappers from `functions.ts` — not raw `query`/`mutation`. Actions in `sandboxActions.ts` and `snapshotActions.ts` provision E2B sandboxes and build snapshots. Webhooks in `http.ts`.

## Cloudflare Server — `apps/server/`

Hono API (`src/app.ts`) + one RivetKit Durable Object actor per space (`src/space.ts`). The actor manages live state — sessions, terminals, and previews — via drivers in `src/space/`. Local Drizzle SQLite for transient tab metadata (`src/db/`).

## Key External Services

- **Convex** — database, real-time queries, auth (Better-Auth integration)
- **E2B** — sandboxed Linux environments for code execution
- **sandbox-agent** — AI agent SDK running inside E2B (chat, tool use, code editing)
- **RivetKit** — actor framework on Cloudflare Durable Objects
- **Nango** — User OAuth token management
- **Alchemy** — Cloudflare infrastructure-as-code (`packages/infra/alchemy.run.ts`)

## Cursor Cloud specific instructions

### Prerequisites

The VM update script handles `bun install`. The following system tools must also be present (installed once at VM image level, not by the update script):

- **Bun 1.3.8** — `curl -fsSL https://bun.sh/install | bash -s "bun-v1.3.8"` (add `~/.bun/bin` to PATH)
- **1Password CLI (`op`)** — needed for `bun secrets:inject`; installed via the 1password-cli apt package
- **cloudflared** — needed by the Alchemy dev server to create a quick tunnel for E2B sandbox callbacks

### Environment setup

Secrets are injected via `bun secrets:inject --dev` which uses the `OP_SERVICE_ACCOUNT_TOKEN` secret (must be configured in Cursor Cloud secrets). This writes `.env` files for all services.

After secret injection, you must also add `CONVEX_DEPLOY_KEY` to `packages/backend/.env` because it is not listed in `.env.example` but is required for non-interactive `convex dev`:
```bash
echo -e "\n# Convex\nCONVEX_DEPLOY_KEY=$(op read 'op://corporation-dev/Convex/deploy-key')" >> packages/backend/.env
```

### Running the dev stack

`bun dev` (runs `turbo dev`) starts three services:

| Service | Port | What |
|---------|------|------|
| Convex backend | cloud | `convex dev` — pushes functions to shared dev deployment `hip-impala-208` |
| Agent server (Alchemy/Worker) | 3000 | Cloudflare Worker via Miniflare + cloudflared tunnel |
| Vite frontend | 3001 | React app with proxy to server and Convex |

### Caveats

- The `convex dev` command in dev mode connects to the shared cloud deployment. Avoid running concurrent `convex dev` sessions against the same deployment as they will conflict.
- The Alchemy dev server spawns a `cloudflared` quick tunnel process. If the tunnel fails to establish, E2B sandbox callbacks won't reach the local server, but the rest of the app (frontend, auth, Convex) still works.
- `bun check` runs Biome linting/formatting. `bun check-types` runs TypeScript checks across all packages (excluding `desktop`).
