---
project: "parent control"
version: 1
status: draft
created: 2026-12-07
updated: 2026-12-07
prd_version: 1
main_goal: speed
top_blocker: time
milestone_id: first-medication-handoff
milestone_seq: 1
milestone_status: open
---

# Roadmap: parent control

> Derived from `context/foundation/prd.md` (v1) + auto-researched codebase baseline.
> Edit-in-place; the next milestone continues this file. Archive only when an independent roadmap replaces it.
> Slices below are listed in dependency order. The "At a glance" table is the index.

## Milestone

**M-1: Pierwsze przekazanie opieki lekowej** — Status: open

- **Intent:** Dostarczyć kompletny przepływ od utworzenia wspólnego gospodarstwa i profili dzieci po definiowanie chorób z lekami oraz jednoznaczne odhaczanie i podgląd dzisiejszych dawek przez oboje rodziców bez dzwonienia do siebie.
- **Source materials:** `context/foundation/prd.md` (v1)
- **Done when:** every F-NN and S-NN below is `done`.
- **Scope anchors:** `FR-001`..`FR-007`, `US-01`

## Vision recap

Rodzice pracujący zmianowo lub w różnych godzinach potrzebują w momencie przekazywania opieki nad chorym dzieckiem natychmiastowej, jednoznacznej pewności, czy zaplanowana dawka leku została już podana, bez dzwonienia i przeszukiwania czatów. Wyróżnik produktu polega na połączeniu izolowanego konta gospodarstwa domowego dla dwojga rodziców z prostym, zawsze aktualnym widokiem dzisiejszych dawek (z autorem i godziną podania oraz możliwością cofnięcia pomyłki), co eliminuje ryzyko pominięcia lub zdublowania dawki.

## North star

**S-05: rodzic może odhaczyć zaplanowaną dawkę leku (z zapisem autora i godziny) lub cofnąć omyłkowe kliknięcie, a drugi rodzic po otwarciu widzi aktualny dzienny status „co dziś podać / podano” zgodnie z NFR świeżości** — ten wycinek bezpośrednio potwierdza `US-01` oraz główne kryterium sukcesu i przy celu `speed` wyznacza najkrótszą ścieżkę prowadzącą do realnego sprawdzenia przekazania opieki między rodzicami.

> Co oznacza tu „gwiazda przewodnia” (`north star`, czyli pierwszy kamień walidacji produktu): to najmniejszy przepływ od początku do końca, którego dostarczenie dowodzi głównej hipotezy produktu (że dwoje rodziców może przekazać sobie stan podania leków bez kontaktu telefonicznego) — umieszczony tak wcześnie, jak pozwalają zależności, ponieważ cała reszta ma znaczenie tylko wtedy, gdy ten element działa.

## At a glance

| ID   | Change ID                              | Outcome (user can …)                                                                                                                                                                     | Prerequisites | PRD refs                                                                      | Status   |
| ---- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ----------------------------------------------------------------------------- | -------- |
| F-01 | household-rls-baseline                 | (foundation) bazowy kontrakt gospodarstw i członkostwa z izolacją danych egzekwowaną przez bazę oraz potokiem migracji gotowym do użycia przez pierwszy wycinek użytkownika                | —             | Access Control, NFR (izolacja gospodarstw), FR-006, FR-007                    | ready    |
| S-01 | create-household-and-session           | rodzic po zalogowaniu na indywidualne konto może utworzyć własne gospodarstwo domowe (z wymuszeniem limitu maksymalnie jednego gospodarstwa na konto) i utrzymać sesję na zaufanym urządzeniu zgodnie z wymaganiami produktu | F-01          | FR-005, FR-006, NFR (sesja >= 30 dni, mobile + desktop), Access Control       | proposed |
| S-02 | invite-and-join-household              | założyciel gospodarstwa może zaprosić drugiego rodzica e-mailem, a zaproszony rodzic po zaakceptowaniu zaproszenia uzyskuje równy dostęp do wspólnego gospodarstwa (bez możliwości zapraszania kolejnych osób) | S-01          | FR-005, FR-007, Access Control                                                | proposed |
| S-03 | manage-child-profiles                  | rodzic może utworzyć profil dziecka w swoim gospodarstwie i przeglądać wspólną listę dzieci widoczną dla obojga rodziców                                                                 | S-01          | FR-001                                                                        | proposed |
| S-04 | create-illness-and-medication-schedule | rodzic może utworzyć aktywną chorobę bezpośrednio dla wybranego dziecka, definiując leki, przypisane pory podawania (rano / południe / wieczór) oraz liczbę dni terapii dla każdego leku | S-03          | FR-002, Business Logic                                                        | proposed |
| S-05 | daily-dose-handoff-and-status          | rodzic może odhaczyć zaplanowaną dawkę leku na dany dzień (z zapisem kto i kiedy podał) lub cofnąć przypadkowe kliknięcie, a drugi rodzic po otwarciu lub odświeżeniu widoku otrzymuje zawsze aktualny status „co dziś podać / podano” bez nieaktualnych danych | S-02, S-04    | US-01, FR-003, FR-004, NFR (świeżość < 5 s, brak stale data, mobile + desktop), Business Logic, Guardrails | proposed |

## Baseline

What's already in place in the codebase as of `2026-12-07` (auto-researched + user-confirmed).
Foundations below assume these are present and do NOT re-scaffold them.

- **Frontend:** present — Astro 7 + React 19 + Tailwind CSS 4 + shadcn/ui (`package.json`, `astro.config.mjs`, `src/pages/`, `src/components/ui/button.tsx`).
- **Backend / API:** partial — serwer SSR i endpointy auth (`/api/auth/signin`, `/api/auth/signup`, `/api/auth/signout` w `src/pages/api/auth/`) są obecne; brak tras domenowych i logiki w `src/lib/services/`.
- **Data:** partial — klient `@supabase/ssr` i konfiguracja lokalna są obecne (`src/lib/supabase.ts`, `supabase/config.toml`), ale brak katalogu migracji `supabase/migrations/`, schematu tabel, polityk izolacji oraz wygenerowanych typów bazy.
- **Auth:** present — Supabase Auth z sesjami cookie, formularzami logowania/rejestracji oraz middleware chroniącym trasy (`src/lib/supabase.ts`, `src/middleware.ts`).
- **Deploy / infra:** present — konfiguracja Cloudflare Workers i workflow CI/CD + smoke test są obecne (`wrangler.jsonc`, `.github/workflows/ci.yml`).
- **Observability:** absent — brak biblioteki logowania, śledzenia błędów i metryk w kodzie aplikacji (`src/`).

## Foundations

### F-01: Kontrakt gospodarstw i izolacja danych w bazie

- **Outcome:** (foundation) bazowy kontrakt gospodarstw i członkostwa z izolacją danych egzekwowaną przez bazę oraz potokiem migracji gotowym do użycia przez pierwszy wycinek użytkownika.
- **Change ID:** household-rls-baseline
- **PRD refs:** Access Control, NFR (izolacja gospodarstw), FR-006, FR-007
- **Unlocks:** S-01, S-02
- **Prerequisites:** —
- **Parallel with:** —
- **Blockers:** —
- **Unknowns:** —
- **Risk:** Sekwencjonowane jako pierwsze, bo PRD wymaga ścisłej izolacji gospodarstw egzekwowanej również po stronie bazy oraz ograniczenia jednego konta do jednego gospodarstwa; zakres jest celowo ograniczony do samego kontraktu gospodarstwa i członkostwa, bez przedwczesnego tworzenia tabel dzieci i leków.
- **Status:** ready

## Slices

### S-01: Założenie gospodarstwa domowego i długotrwała sesja rodzica

- **Outcome:** rodzic po zalogowaniu na indywidualne konto może utworzyć własne gospodarstwo domowe (z wymuszeniem limitu maksymalnie jednego gospodarstwa na konto) i utrzymać sesję na zaufanym urządzeniu zgodnie z wymaganiami produktu.
- **Change ID:** create-household-and-session
- **PRD refs:** FR-005, FR-006, NFR (sesja >= 30 dni, mobile + desktop), Access Control
- **Prerequisites:** F-01
- **Parallel with:** —
- **Blockers:** —
- **Unknowns:** —
- **Risk:** Sekwencjonowane przed pozostałymi wycinkami, ponieważ każdy zapis dotyczący dziecka lub leku wymaga aktywnego gospodarstwa użytkownika oraz potwierdzonej trwałości logowania w codziennym użyciu na telefonie i komputerze.
- **Status:** proposed

### S-02: Zaproszenie i dołączenie drugiego rodzica do gospodarstwa

- **Outcome:** założyciel gospodarstwa może zaprosić drugiego rodzica e-mailem, a zaproszony rodzic po zaakceptowaniu zaproszenia uzyskuje równy dostęp do wspólnego gospodarstwa (bez możliwości zapraszania kolejnych osób).
- **Change ID:** invite-and-join-household
- **PRD refs:** FR-005, FR-007, Access Control
- **Prerequisites:** S-01
- **Parallel with:** S-03, S-04
- **Blockers:** —
- **Unknowns:**
  - Czy dostarczanie zaproszeń e-mailowych w produkcji oprze się wyłącznie na wbudowanej poczcie dostawcy auth, czy również na bezpiecznym linku akceptacji w aplikacji — Owner: team. Block: no.
- **Risk:** Oznaczone jako równoległe względem profili dzieci i chorób, aby przy napiętym harmonogramie po godzinach ewentualne doprecyzowanie wysyłki e-maili nie blokowało prac nad modelem opieki; jest natomiast konieczne przed S-05 do przetestowania współdzielenia między dwoma kontami.
- **Status:** proposed

### S-03: Zarządzanie profilami dzieci w gospodarstwie

- **Outcome:** rodzic może utworzyć profil dziecka w swoim gospodarstwie i przeglądać wspólną listę dzieci widoczną dla obojga rodziców.
- **Change ID:** manage-child-profiles
- **PRD refs:** FR-001
- **Prerequisites:** S-01
- **Parallel with:** S-02
- **Blockers:** —
- **Unknowns:** —
- **Risk:** Wspólna lista dzieci w gospodarstwie od razu ogranicza ryzyko duplikatów zakładanych niezależnie przez oboje rodziców; wycinek nie zależy od zaproszeń S-02, więc może być realizowany równolegle.
- **Status:** proposed

### S-04: Dodanie choroby i harmonogramu leków u dziecka

- **Outcome:** rodzic może utworzyć aktywną chorobę bezpośrednio dla wybranego dziecka, definiując leki, przypisane pory podawania (rano / południe / wieczór) oraz liczbę dni terapii dla każdego leku.
- **Change ID:** create-illness-and-medication-schedule
- **PRD refs:** FR-002, Business Logic
- **Prerequisites:** S-03
- **Parallel with:** S-02
- **Blockers:** —
- **Unknowns:** —
- **Risk:** Tworzenie choroby bezpośrednio przy dziecku upraszcza przepływ i zamyka regułę automatycznego wygaszania leku po upływie zadeklarowanych dni kuracji przed wejściem w sam moment odhaczania dawek.
- **Status:** proposed

### S-05: Odhaczanie, cofanie i wspólny podgląd dzisiejszych dawek leków

- **Outcome:** rodzic może odhaczyć zaplanowaną dawkę leku na dany dzień (z zapisem kto i kiedy podał) lub cofnąć przypadkowe kliknięcie, a drugi rodzic po otwarciu lub odświeżeniu widoku otrzymuje zawsze aktualny status „co dziś podać / podano” bez nieaktualnych danych.
- **Change ID:** daily-dose-handoff-and-status
- **PRD refs:** US-01, FR-003, FR-004, NFR (świeżość < 5 s, brak stale data, mobile + desktop), Business Logic, Guardrails
- **Prerequisites:** S-02, S-04
- **Parallel with:** —
- **Blockers:** —
- **Unknowns:** —
- **Risk:** To główny wycinek sprawdzający sens produktu i ochronę przed podwójną dawką; wymaga zarówno wspólnego dostępu drugiego rodzica (S-02), jak i aktywnych terapii lekowych (S-04), aby zweryfikować pełne przekazanie opieki na telefonie i komputerze.
- **Status:** proposed

## Backlog Handoff

| Roadmap ID | Change ID                              | Suggested issue title                                                   | Ready for `/10x-plan` | Notes                                                      |
| ---------- | -------------------------------------- | ----------------------------------------------------------------------- | --------------------- | ---------------------------------------------------------- |
| F-01       | household-rls-baseline                 | Establish household membership schema and DB-level isolation baseline   | yes                   | Run `/10x-plan household-rls-baseline`                     |
| S-01       | create-household-and-session           | Allow authenticated parent to create household with 30-day session      | no                    | Waiting on `F-01`                                          |
| S-02       | invite-and-join-household              | Allow household creator to invite second parent by email and accept     | no                    | Waiting on `S-01` (parallel with `S-03`, `S-04`)           |
| S-03       | manage-child-profiles                  | Allow parents to create and view shared child profiles in household     | no                    | Waiting on `S-01` (parallel with `S-02`)                   |
| S-04       | create-illness-and-medication-schedule | Allow parent to add illness with daily medication schedule for a child  | no                    | Waiting on `S-03` (parallel with `S-02`)                   |
| S-05       | daily-dose-handoff-and-status          | Track, undo, and display live daily medication doses across parents     | no                    | Waiting on `S-02`, `S-04` (north star)                     |

## Open Roadmap Questions

Brak otwartych pytań blokujących cały plan działań (PRD nie zawiera nierozstrzygniętych pytań otwartych).

## Parked

- **Śledzenie dziennego czasu oglądania TV i innych aktywności dzieci** — Why parked: PRD §Poza zakresem (`Non-Goals`); odłożone do kolejnej wersji (v2), aby w wyznaczonym czasie po godzinach dowieźć krytyczny przepływ lekowy.
- **Harmonogramy interwałowe (co X godzin), leki doraźne i powiadomienia push/SMS** — Why parked: PRD §Poza zakresem (`Non-Goals`); MVP ogranicza się do stałych pór dnia (rano / południe / wieczór) i sprawdzania statusu na żądanie.
- **Członkostwo jednego konta w wielu gospodarstwach oraz dodatkowe poziomy uprawnień dla opiekunów** — Why parked: PRD §Poza zakresem (`Non-Goals`); jedno konto należy najwyżej do jednego gospodarstwa, a zapraszać może wyłącznie założyciel.
- **Baza leków, weryfikacja interakcji medycznych i porady zdrowotne** — Why parked: PRD §Poza zakresem (`Non-Goals`); aplikacja służy wyłącznie do koordynacji między rodzicami.
- **Tryb offline-first z synchronizacją konfliktów oraz natywne aplikacje iOS/Android** — Why parked: PRD §Poza zakresem (`Non-Goals`); MVP działa jako aplikacja webowa przy założeniu dostępu do sieci.

## Milestone History

## Done
