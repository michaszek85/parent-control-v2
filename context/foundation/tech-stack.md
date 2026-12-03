---
starter_id: 10x-astro-starter
package_manager: npm
project_name: parent-control
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-workers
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
---

## Why this stack

Aplikacja webowa dla małego gospodarstwa domowego (dwoje rodziców), realizowana w 3-tygodniowym harmonogramie po godzinach i wymagająca indywidualnego logowania z długotrwałą sesją (FR-005) oraz zawsze aktualnego odczytu stanu dawek leków, potrzebuje spójnego, gotowego do wdrożenia stosu z uwierzytelnianiem i bazą danych od pierwszego dnia. 10x-astro-starter (Astro 7 + React 19 + TypeScript + Tailwind CSS 4 + Supabase + Cloudflare Workers) jest zalecanym wyborem domyślnym dla aplikacji webowych w JavaScript/TypeScript i spełnia wszystkie cztery kryteria przyjazności dla agentów AI, zapewniając jednocześnie PostgreSQL, autoryzację i lekkie wdrożenie na Cloudflare Workers. Poziom pewności tworzenia szkieletu to first-class (zarejestrowany starter z prawidłowym CLI, oczekiwany w większości płynny start z ewentualnymi okazjonalnymi krokami ręcznymi). Wdrożenie docelowe to Cloudflare Workers, z automatycznym wdrażaniem przez GitHub Actions po merge do gałęzi głównej; płatności, realtime, AI i zadania w tle pozostają poza zakresem MVP zgodnie z PRD.
