---
bootstrapped_at: 2026-12-01T23:59:00Z
starter_id: 10x-astro-starter
starter_name: "10x Astro Starter (Astro + Supabase + Cloudflare)"
project_name: parent-control
language_family: js
package_manager: npm
cwd_strategy: git-clone
bootstrapper_confidence: first-class
phase_3_status: ok
audit_command: "npm audit --json"
---

## Hand-off

```yaml
starter_id: 10x-astro-starter
package_manager: npm
project_name: parent-control
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: false
```

### Why this stack

Aplikacja webowa dla małego gospodarstwa domowego (dwoje rodziców), realizowana w 3-tygodniowym harmonogramie po godzinach i wymagająca indywidualnego logowania z długotrwałą sesją (FR-005) oraz zawsze aktualnego odczytu stanu dawek leków, potrzebuje spójnego, gotowego do wdrożenia stosu z uwierzytelnianiem i bazą danych od pierwszego dnia. 10x-astro-starter (Astro 7 + React 19 + TypeScript + Tailwind CSS 4 + Supabase + Cloudflare Pages) jest zalecanym wyborem domyślnym dla aplikacji webowych w JavaScript/TypeScript i spełnia wszystkie cztery kryteria przyjazności dla agentów AI, zapewniając jednocześnie PostgreSQL, autoryzację i lekkie wdrożenie na Cloudflare Pages. Poziom pewności tworzenia szkieletu to first-class (zarejestrowany starter z prawidłowym CLI, oczekiwany w większości płynny start z ewentualnymi okazjonalnymi krokami ręcznymi). Wdrożenie docelowe to Cloudflare Pages z automatycznym wdrażaniem przez GitHub Actions po merge do gałęzi głównej; płatności, realtime, AI i zadania w tle pozostają poza zakresem MVP zgodnie z PRD.

## Pre-scaffold verification

| Signal      | Value                                                              | Severity | Notes                                                                                     |
| ----------- | ------------------------------------------------------------------ | -------- | ----------------------------------------------------------------------------------------- |
| npm package | not run                                                            | n/a      | `cmd_template` starts with `git clone` (no `create-*` npm CLI package)                    |
| GitHub repo | `przeprogramowani/10x-astro-starter` last pushed `2026-10-29`      | fresh    | from `card.docs_url` (`2026-10-29T22:28:56Z`; fetched via GitHub REST API, `gh` absent)   |

## Scaffold log

**Resolved invocation**: `git clone https://github.com/przeprogramowani/10x-astro-starter .bootstrap-scaffold && cd .bootstrap-scaffold && npm install`
**Strategy**: git-clone
**Exit code**: 0
**Files moved**: 52 (51 files/symlinks + `node_modules/`)
**Conflicts (.scaffold siblings)**: none
**.gitignore handling**: moved silently
**.bootstrap-scaffold cleanup**: deleted (cloned `.bootstrap-scaffold/.git/` removed prior to move-up; `context/` preserved untouched)

Notes:
- `npm install` completed with exit code 0 (added 641 packages in 54s) with `EBADENGINE` warnings (`astro@7.4.4`, `@astrojs/prism@4.1.2`, `@astrojs/react@7.1.2`, `@astrojs/telemetry@3.4.2` declare `node >=22.23.4`, local Node is `v22.23.1`).
- Moved entries: `node_modules/`, `.env.example`, `.github/workflows/ci.yml`, `.gitignore`, `.husky/pre-commit`, `.nvmrc`, `.prettierrc.json`, `.vscode/extensions.json`, `.vscode/launch.json`, `.vscode/settings.json`, `AGENTS.md` (symlink to `CLAUDE.md`), `CLAUDE.md`, `README.md`, `astro.config.mjs`, `components.json`, `eslint.config.js`, `package-lock.json`, `package.json`, `public/.assetsignore`, `public/favicon.png`, `public/template.png`, `scripts/smoke.mjs`, `src/components/Banner.astro`, `src/components/Topbar.astro`, `src/components/Welcome.astro`, `src/components/auth/FormField.tsx`, `src/components/auth/PasswordToggle.tsx`, `src/components/auth/ServerError.tsx`, `src/components/auth/SignInForm.tsx`, `src/components/auth/SignUpForm.tsx`, `src/components/auth/SubmitButton.tsx`, `src/components/ui/LibBadge.astro`, `src/components/ui/button.tsx`, `src/env.d.ts`, `src/layouts/Layout.astro`, `src/lib/config-status.ts`, `src/lib/supabase.ts`, `src/lib/utils.ts`, `src/middleware.ts`, `src/pages/api/auth/signin.ts`, `src/pages/api/auth/signout.ts`, `src/pages/api/auth/signup.ts`, `src/pages/auth/confirm-email.astro`, `src/pages/auth/signin.astro`, `src/pages/auth/signup.astro`, `src/pages/dashboard.astro`, `src/pages/index.astro`, `src/styles/global.css`, `supabase/.gitignore`, `supabase/config.toml`, `tsconfig.json`, `wrangler.jsonc`.

## Post-scaffold audit

**Tool**: `npm audit --json` (exit code 1; informational only)
**Summary**: 1 CRITICAL, 5 HIGH, 10 MODERATE, 0 LOW (16 total across 780 dependencies)
**Direct vs transitive**: 0/2/3/0 direct of total 1/5/10/0

#### CRITICAL findings

- **`cross-spawn`** (`7.0.0 - 7.0.6`, transitive) — Advisory `GHSA-ghv9-86vm-4v8m` (source `1250823`): Command injection on Windows when spawning batch files. Fix available: yes (`>=7.1.0` via `npm audit fix`).

#### HIGH findings

- **`ws`** (`8.0.0 - 8.22.2`, transitive) — Advisory `GHSA-37g9-w4hg-h9qr` (source `1251030`): Memory exhaustion DoS via unbounded automatic pong responses. Fix available: `@astrojs/cloudflare@12.6.13` (breaking/major).
- **`miniflare`** (`<=0.0.0-fff677e35 || >=3.20250204.0`, transitive) — Via `ws`. Fix available: `@astrojs/cloudflare@12.6.13` (breaking/major).
- **`@cloudflare/vite-plugin`** (`<=0.0.0-fff677e35 || >=0.0.7`, transitive) — Via `miniflare`, `wrangler`, `ws`. Fix available: `@astrojs/cloudflare@12.6.13` (breaking/major).
- **`@astrojs/cloudflare`** (`>=12.2.4`, direct) — Via `@cloudflare/vite-plugin`, `wrangler`. Fix available: `@astrojs/cloudflare@12.6.13` (breaking/major).
- **`wrangler`** (`<=0.0.0-kickoff-demo || >=3.108.0`, direct) — Via `miniflare`. Fix available: `wrangler@3.107.3` (breaking/major).

#### MODERATE findings

- **`astro`** (`<=7.4.6`, direct) — Advisories `GHSA-r3h5-4585-7x3w` (moderate: Image endpoint in `@astrojs/node` can read files from a case-variant sibling of the output directory on case-sensitive filesystems) and `GHSA-mh32-jxcr-mh9f` (low: XSS via attribute injection in dynamic tag names). Fix available: yes.
- **`minimatch`** (`7.0.0 - 11.0.7`, transitive) — Advisories `GHSA-g3hv-75wg-m249` (moderate: potential DoS via globparts amplification) and `GHSA-c859-jr93-m5j4` (moderate: `minimatch.escape()` output mismatch). Fix available: yes.
- **`eslint`** (`10.0.0-alpha.0 - 10.14.0`, direct) — Via `minimatch`. Fix available: yes.
- **`typescript-eslint`** (`<=8.72.2`, direct) — Via `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser`, `@typescript-eslint/typescript-estree`, `@typescript-eslint/utils`. Fix available: yes.
- **`@eslint/config-array`** (`0.23.0 - 0.23.5`, transitive) — Via `minimatch`. Fix available: yes.
- **`@typescript-eslint/eslint-plugin`** (`6.16.0 - 8.72.2`, transitive) — Via `@typescript-eslint/type-utils`, `@typescript-eslint/utils`. Fix available: yes.
- **`@typescript-eslint/parser`** (`6.16.0 - 8.72.2`, transitive) — Via `@typescript-eslint/typescript-estree`. Fix available: yes.
- **`@typescript-eslint/type-utils`** (`6.16.0 - 8.72.2`, transitive) — Via `@typescript-eslint/typescript-estree`, `@typescript-eslint/utils`. Fix available: yes.
- **`@typescript-eslint/typescript-estree`** (`6.16.0 - 8.72.2`, transitive) — Via `minimatch`. Fix available: yes.
- **`@typescript-eslint/utils`** (`6.16.0 - 8.72.2`, transitive) — Via `@typescript-eslint/typescript-estree`. Fix available: yes.

#### LOW / INFO findings

None (note: `astro` carries one low-severity advisory `GHSA-mh32-jxcr-mh9f` rolled up under its moderate-severity entry above).

## Hints recorded but not acted on

| Hint                    | Value                |
| ----------------------- | -------------------- |
| bootstrapper_confidence | first-class          |
| quality_override        | false                |
| path_taken              | standard             |
| self_check_answers      | null                 |
| team_size               | solo                 |
| deployment_target       | cloudflare-pages     |
| ci_provider             | github-actions       |
| ci_default_flow         | auto-deploy-on-merge |
| has_auth                | true                 |
| has_payments            | false                |
| has_realtime            | false                |
| has_ai                  | false                |
| has_background_jobs     | false                |

## Next steps

Next: a future skill will set up agent context (CLAUDE.md, AGENTS.md). For now, your project is scaffolded and verified — happy hacking.

Useful manual steps in the meantime:
- `git init` (if you have not already) to start your own repo history.
- Review any `.scaffold` siblings the conflict policy created and decide which version of each file to keep.
- Address audit findings per your project's risk tolerance — the full breakdown is in this log.
