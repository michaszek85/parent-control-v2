# Rules for AI

## Roadmap and GitHub issues

- When working on a roadmap item, find its GitHub issue using the roadmap ID or Change ID in `context/foundation/roadmap.md`; verify the match before updating it. Do not guess if the match is ambiguous.
- Keep the issue aligned with actual work: record meaningful progress or blockers, update an existing status field or label when applicable, and link related pull requests. Create a pull request only when requested or required by the agreed workflow.
- Close the issue only when its scope is complete and verified, including merge if a pull request is required. Keep the roadmap's item status consistent with the verified progress.
- If the issue cannot be identified or GitHub cannot be updated, report this to the user rather than claiming synchronization succeeded.

## Key conventions

- **Path alias**: use `@/` for imports from `src/`; the mapping is configured in @tsconfig.json.
- **Components**: use Astro components for pages, layouts, and server-rendered UI. Use React for interactive UI; add an Astro `client:*` directive only when browser-side hydration is required.
- **Tailwind class merging**: use the `cn()` helper from `@/lib/utils` (clsx + tailwind-merge) for conditional/merged class names. Do not concatenate class strings manually.
- **shadcn/ui**: components live in `src/components/ui/`, "new-york" style variant. Install new ones with `npx shadcn@latest add [name]`.
- **API routes**: use uppercase `GET`, `POST` exports; validate input with zod.
- **Supabase migrations**: use `supabase/migrations/` and the `YYYYMMDDHHmmss_short_description.sql` naming format. Enable RLS on every new table. Define policies explicitly for each allowed operation and intended role; do not use `FOR ALL`.
- **React**: no Next.js directives ("use client" etc.). Extract hooks to `src/components/hooks/`.
- **Services/helpers**: put business logic in `src/lib/services/` and reusable stateless helpers in `src/lib/`.
- **Shared types** (entities, DTOs) go in `src/types.ts`.

## Architecture

**Astro 7 SSR app** with React 19 islands, Tailwind 4, Supabase auth, and shadcn/ui components. Deployed to Cloudflare Workers.

### Rendering mode

Full server-side rendering (`output: "server"` in astro.config.mjs). All pages are server-rendered by default. API routes must export `const prerender = false`.

### Auth flow

- `src/lib/supabase.ts` — creates a Supabase SSR client using `@supabase/ssr` with cookie-based sessions. Uses `astro:env/server` for `SUPABASE_URL` and `SUPABASE_KEY` (server-only secrets declared in astro.config.mjs `env.schema`).
- `src/middleware.ts` — runs on every request, resolves the current user, attaches to `context.locals.user`. Redirects unauthenticated users away from routes listed in `PROTECTED_ROUTES`.
- API endpoints: `src/pages/api/auth/{signin,signup,signout}.ts`
- Auth pages: `src/pages/auth/{signin,signup,confirm-email}.astro`
- Protected page example: `src/pages/dashboard.astro`

## Commands

- Available npm scripts and their definitions are listed in @package.json.
- `npm run smoke` runs the dependency-free auth-flow smoke test (`scripts/smoke.mjs`) against a running server. Set `BASE_URL` to override the default `http://localhost:4321`. Run it after dependency upgrades.

## Environment

- Use the Node.js version in @.nvmrc.
- Set `SUPABASE_URL` and `SUPABASE_KEY` in `.env` for Node or `.dev.vars` for local Cloudflare development; do not commit secrets.
- Local Supabase: `npm run supabase:start` (requires Podman; uses the experimental stack runtime)
- Cloudflare local dev: secrets go in `.dev.vars` (gitignored)
- Deploy: `npx wrangler deploy` (requires Cloudflare account + `wrangler` auth)

## CI

CI checks and required secrets are defined in @.github/workflows/ci.yml.
