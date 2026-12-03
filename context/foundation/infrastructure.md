---
project: parent-control
researched_at: 2026-12-03
recommended_platform: Cloudflare Workers
runner_up: Vercel
context_type: mvp
tech_stack:
  language: TypeScript
  framework: Astro 7.4.14 with React 19
  runtime: Cloudflare Workers (the stack notes currently say Cloudflare Pages)
  database: Supabase (external)
---

## Recommendation

**Deploy on Cloudflare Workers.**

The interview confirmed a cost-first, single-region MVP with no persistent-process requirement and external services allowed. Workers preserves the project's existing Astro Cloudflare adapter and keeps a low monthly floor: the free tier may suffice if every invocation stays within its 10 ms CPU limit; the paid plan starts at $5/month. The repository's stack notes say Pages, while Astro's current SSR deployment guide targets Workers, so settle that target explicitly before the first deployment. The user chose Workers after reviewing the anti-bias findings.

## Platform Comparison

Scores use Pass = 2, Partial = 1, Fail = 0. Interview responses weighted cost and fit for this small, single-region workload; familiarity, global reach, and co-located services did not break ties. Cloudflare, Vercel, Railway, and Render tied on the five agent-friendly criteria, so the ranking also considers the current adapter and realistic MVP cost. Prices below are platform-only estimates checked on 2026-12-03; they exclude Supabase and depend on actual compute, bandwidth, and plan limits.

| Platform | CLI-first | Managed / serverless | Agent-readable docs | Stable deploy API | MCP / integration | Score |
|---|---|---|---|---|---|---:|
| Cloudflare Workers | Pass | Pass | Pass | Pass | Pass | 10/10 |
| Vercel | Pass | Pass | Pass | Pass | Pass | 10/10 |
| Netlify | Pass | Pass | Partial | Pass | Pass | 9/10 |
| Fly.io | Pass | Partial | Pass | Pass | Partial | 8/10 |
| Railway | Pass | Pass | Pass | Pass | Pass | 10/10 |
| Render | Pass | Pass | Pass | Pass | Pass | 10/10 |

**Cloudflare Workers — 10/10.** CLI-first passes because Wrangler handles deploys, versions, rollback, and live logs; managed/serverless passes because Cloudflare operates the Worker runtime; docs pass through the published agent-readable corpus; the versioned deployment/rollback workflow is scriptable; MCP passes through Cloudflare's official API server. The paid Workers plan starts at $5/month, includes 10 million monthly requests and 30 million CPU milliseconds; the free plan allows 100,000 requests per day but only 10 ms CPU per invocation. The current Astro guide deploys SSR sites to Workers, and the repository already uses `@astrojs/cloudflare`. The target mismatch is the main caveat. [Astro deployment guide](https://docs.astro.build/en/guides/deploy/cloudflare/), [Cloudflare pricing](https://developers.cloudflare.com/workers/platform/pricing/), [versions and deployments](https://developers.cloudflare.com/workers/versions-and-deployments/), [Cloudflare MCP](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/).

**Vercel — 10/10.** CLI and API pass with preview deploys and instant rollback; managed/serverless passes for Astro SSR functions; docs pass through Markdown/MDX; deploys and rollback are scriptable; MCP passes through its official OAuth server. Hobby is free and includes up to one million function invocations per month, subject to Hobby limits and its personal/non-commercial terms. Astro SSR is supported, but this project would need `@astrojs/vercel` instead of its current Cloudflare adapter. Vercel's MCP documentation did not state a beta/preview label when checked on 2026-12-03; status is therefore recorded as undocumented, not assumed. [Astro on Vercel](https://vercel.com/docs/frameworks/frontend/astro), [Hobby plan](https://vercel.com/docs/plans/hobby), [CLI](https://vercel.com/docs/cli), [Vercel MCP](https://vercel.com/docs/agent-resources/vercel-mcp).

**Netlify — 9/10.** CLI, REST API, and deploy previews pass for scripted operations; managed functions pass for Astro SSR; its public docs are usable, but the reviewed sources did not establish a canonical Markdown/`llms.txt` corpus, so agent-readable docs are Partial; the API is scriptable; official remote MCP passes. Free includes 300 monthly credits: 100,000 requests use 20 credits, before compute (10 credits/GB-hour), bandwidth, and production deploys (15 credits each). Astro SSR is supported through Netlify's adapter; migrating from Cloudflare still means changing the adapter. [Pricing and credit rates](https://www.netlify.com/pricing/), [Astro guide](https://docs.netlify.com/build/frameworks/framework-setup-guides/astro/), [CLI guide](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/), [Netlify MCP](https://docs.netlify.com/welcome/build-with-ai/netlify-mcp-server/).

**Fly.io — 8/10.** `flyctl` and the platform API pass for CLI-first scripted deploys/logs/rollback; managed Machines require more image/network configuration than this stateless MVP needs, so managed/serverless is Partial; docs pass through the public docs/agent-readable index; the API is scriptable; MCP is Partial because the reviewed MCP coverage was less clearly an end-to-end app deployment/operations interface than other providers. A 256 MB always-on shared Machine is listed at about $2.19/month; external Supabase avoids needing Fly Postgres. [Pricing](https://fly.io/pricing/), [documentation](https://docs.fly.io/), [Fly MCP](https://mcp.fly.io).

**Railway — 10/10.** CLI deploy/log/rollback operations pass; managed services pass; public Markdown docs pass; deploys use a stable CLI/API workflow; and its official MCP manages projects, environments, and deployments. Hobby costs $5/month and includes $5 of resource usage; an always-on service can consume more than the included amount. Astro can run there with a Node-compatible adapter, which means replacing the current Cloudflare adapter. [Pricing plans](https://docs.railway.com/pricing/plans), [CLI deploys](https://docs.railway.com/cli/deploying), [MCP server](https://docs.railway.com/ai/mcp-server), [Astro on Railway](https://docs.astro.build/en/guides/deploy/railway/).

**Render — 10/10.** CLI and API cover deploys/logs; managed web services pass; the public `llms.txt` docs pass; deploy operations are scriptable; and an official MCP server covers platform actions. An Astro SSR app must use the Node adapter and a web service; the free web service can spin down while idle, so an always-on SSR service starts around $7/month. That is a higher floor than the shortlisted options for this MVP. [Astro on Render](https://render.com/docs/deploy-astro), [CLI](https://render.com/docs/cli), [MCP server](https://render.com/docs/mcp-server), [documentation index](https://render.com/llms.txt).

No reviewed deployment capability needed for this MVP was explicitly labelled beta, preview, or region-limited in its official source. Where a source did not state a feature's lifecycle status (including Vercel MCP), that status remains undocumented rather than being inferred as GA.

### Shortlisted Platforms

#### 1. Cloudflare Workers (Recommended)

It preserves the existing Cloudflare adapter and avoids introducing a Node/container runtime. Its request-based pricing is a good match for a small app, provided CPU usage is measured; the decision is to use Workers, not to assume the existing Pages hint is interchangeable.

#### 2. Vercel

Vercel is the strongest low-cost alternate: Hobby can be $0 at this request scale and Astro SSR is supported. It requires changing the adapter and accepting Hobby plan limits.

#### 3. Netlify

Netlify's free credit allowance may cover this MVP and its official MCP is useful for operations. Credit use depends on server compute and deploy frequency, so it is less predictable than a simple request-only estimate.

## Anti-Bias Cross-Check: Cloudflare Workers

### Devil's Advocate — Weaknesses

1. The stack notes say Cloudflare Pages, while Astro's current SSR deployment guide shows Workers. Reusing the Pages target without checking build output, routes, assets, and environment bindings can produce a deploy that builds but does not behave correctly.
2. The free plan's 10 ms CPU ceiling is per invocation. SSR, middleware, or serialization may exceed it even when monthly request volume is tiny; moving to the $5 plan changes the cost assumption.
3. Supabase remains a separate provider in one region. Cloudflare's edge does not make database reads local, and an unsafe cache could show one parent an outdated medication status.
4. A Worker rollback does not roll back Supabase schema/data changes or restore deleted bindings. Code and data recovery need separate procedures.
5. Cloudflare's official MCP server exposes a broad API surface. Giving it an unrestricted token would grant more authority than routine app deployment needs.

### Pre-Mortem — How This Could Fail

Po sześciu miesiącach decyzja okazała się kosztowną pułapką. Zespół potraktował zapis „Cloudflare Pages” w dokumentacji stosu jako równoważny aktualnemu wdrożeniu Astro na Workers, więc pierwszy pipeline publikował poprawne assety, ale SSR, zmienne środowiskowe i routing skonfigurowano inną ścieżką. Gdy wyszły rozbieżności, migrację na Workers zrobiono w pośpiechu, bez rozdzielenia sekretów i bindingów preview oraz produkcji; testy lokalne nie odtworzyły produkcyjnych ustawień. Aplikacja korzystała z Supabase poza Cloudflare, w jednym regionie, a zespół założył, że edge automatycznie oznacza szybsze odczyty. Przy odświeżeniu statusu dawki opóźnienie bazy przekroczyło cel PRD, a błędne cache spersonalizowanej strony pokazało drugiemu rodzicowi nieaktualny stan. Darmowy limit CPU zaskoczył po dodaniu middleware i większej liczby operacji SSR; awarie wyglądały na losowe, więc zespół podniósł plan, nie mierząc kosztów. Wreszcie rollback przywrócił kod, ale nie cofnął zmiany schematu ani bindingów; starsza wersja Workera przestała działać. Brak testu migracji i odtwarzalnego rollbacku wydłużył przerwę. Zespół musiał poprawiać target Pages/Workers, przenosić sekrety i naprawiać historię deployów właśnie wtedy, gdy rodzina najbardziej polegała na aktualnym statusie leków.

### Unknown Unknowns

- The lockfile resolves Astro 7.4.14, `@astrojs/cloudflare` 14.4.10, and Wrangler 4.170.0. The installed adapter declares peers `astro: ^7.4.0` and `wrangler: ^4.125.0`, so these locked versions satisfy its declared compatibility. However, the stack's Pages target still needs an explicit decision against Astro's current Workers deployment guide.
- This adapter uses Cloudflare's Vite plugin: Astro's `dev`/`preview` workflow runs against the Workers `workerd` runtime, rather than ordinary Node. Prefer that existing framework workflow for local fidelity; do not add a separate `wrangler dev` path without a specific need.
- The adapter can infer a Worker name from `package.json`; this repository's package name is `10x-astro-starter`, while the project is `parent-control`. Set the deployed Worker name explicitly to avoid an accidental starter name.
- Worker previews have separate URLs and settings, but not every binding/resource is isolated. Point preview builds to a separate Supabase project and secrets; never assume preview traffic is harmless to production data.
- Worker versions do not snapshot external database state. Rollback is also limited to retained versions and can be blocked if a required binding/resource has been removed or changed.

## Operational Story

- **Preview deploys**: `npx wrangler preview` creates or updates a branch Preview with a stable preview URL and a deployment-specific URL. Use separate preview bindings/secrets; GitHub does not provide repository secrets to forked pull requests by default.
- **Secrets**: Store production `SUPABASE_URL` and `SUPABASE_KEY` as Worker secrets with `npx wrangler secret put <NAME>`; keep local values in ignored `.dev.vars`. Store the deploy token and account ID in GitHub Actions secrets, scoped to only the Worker and required resources. Rotate tokens through the platform and CI secret stores, never in committed config.
- **Rollback**: `npx wrangler rollback <version-id>` creates a new deployment using a retained Worker version. Verify the app after rollback; it does not revert Supabase migrations or shared resource state.
- **Approval**: A protected pull request/merge is the human gate before production deploy. An agent may build and deploy a preview and read logs; a human must approve production promotion, primary-secret rotation, database deletion/schema-destructive changes, or project deletion.
- **Logs**: Read GitHub Actions build/deploy logs in the CI run; use `npx wrangler tail <worker-name>` for live Worker logs and `npx wrangler deployments list` to inspect deployed versions. Keep normal log access read-only.

## Risk Register

| Risk | Source | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| Pages hint and Workers deployment path are treated as interchangeable | Unknown unknowns | M | H | Confirm Workers as the target; test SSR, assets, routes, auth callbacks, and bindings on a preview before production. |
| Free-tier CPU limit causes intermittent SSR errors | Research finding / Devil's advocate | M | M | Measure Worker CPU per route under realistic auth/data calls; set a billing alert and budget for the $5 plan if needed. |
| Preview points to production Supabase or exposes family data | Unknown unknowns | M | H | Use separate Supabase preview project and secrets; disable personalized-response caching; verify bindings before publishing a Preview URL. |
| Code rollback leaves database schema or binding incompatible | Devil's advocate / Pre-mortem | M | H | Make migrations backward-compatible, test rollback with a previous Worker version, and require a human for destructive DB changes. |
| Broad MCP/API credentials permit unrelated account changes | Devil's advocate | L | H | Prefer Wrangler CLI for MVP; use a narrowly scoped API token, store it only in CI secrets, and keep destructive operations human-only. |

## Getting Started

1. Resolve the existing `cloudflare-pages` hint in favor of Cloudflare Workers for this Astro SSR deployment; follow the current [Astro Cloudflare deployment guide](https://docs.astro.build/en/guides/deploy/cloudflare/) rather than a Pages-specific deploy command.
2. Keep the currently locked Astro 7.4.14, `@astrojs/cloudflare` 14.4.10, and Wrangler 4.170.0 for the first compatibility check; their declared peer ranges match. The adapter is already configured, so do not rerun `astro add cloudflare` blindly. Set the Worker name explicitly to `parent-control`.
3. For local secrets, use the ignored `.dev.vars`; for deployed secrets, run `npx wrangler secret put SUPABASE_URL` and `npx wrangler secret put SUPABASE_KEY`. Do not commit either value.
4. Validate with the adapter's Cloudflare-aware `npm run dev`, then `npm run build && npm run preview`; test sign-in, callback redirects, and current medication status.
5. Deploy with `npm run build && npx wrangler deploy`. Create a branch preview with `npx wrangler preview`, inspect `npx wrangler tail <worker-name>`, and only promote production after the protected merge.

## Out of Scope

The following were not evaluated in this research:

- Docker image configuration
- CI/CD pipeline setup
- Production-scale architecture (multi-region, HA, DR)

## Sources

All sources were checked on 2026-12-03. Platform documentation and prices can change; recheck them before deployment.

- [Astro Cloudflare integration](https://docs.astro.build/en/guides/integrations-guide/cloudflare/)
- [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Cloudflare Previews](https://developers.cloudflare.com/workers/previews/)
- [Cloudflare rollbacks](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/)
- [Cloudflare secrets](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Cloudflare GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)
- [Vercel pricing](https://vercel.com/pricing)
- [Netlify pricing](https://www.netlify.com/pricing/)
- [Fly.io pricing](https://fly.io/pricing/)
- [Railway pricing](https://docs.railway.com/pricing/plans)
- [Render pricing](https://render.com/hosting/astro)
