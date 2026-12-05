# Plan integracji i wdrożenia

**Status:** do zatwierdzenia; 0/6 faz zakończonych  
**Cel:** pierwsze techniczne wdrożenie Astro SSR na Cloudflare Workers, z osobnym Supabase dla produkcji i preview.  
**Źródła projektu:** [infrastructure.md](../foundation/infrastructure.md), [tech-stack.md](../foundation/tech-stack.md), [PRD](../foundation/prd.md).

Checkbox oznacza zadanie wykonane i zweryfikowane. Zatwierdzenie planu nie zastępuje osobnej zgody na zmiany produkcyjne.

## Stan i ograniczenia

- Repozytorium zawiera starter z logowaniem, ale nie zawiera jeszcze funkcji lekowych. Pierwsze wdrożenie jest techniczne i nie powinno zawierać rzeczywistych danych rodzinnych.
- Docelowa platforma to **Cloudflare Workers**, nie Pages. Plik stosu nadal wskazuje Pages i wymaga aktualizacji.
- Istniejący CI uruchamia lint, Astro check, build oraz smoke test z lokalnym Supabase. Nie wdraża aplikacji.
- Wartości sekretów nie trafiają do repozytorium, logów ani rozmowy. Operacje niszczące, rotacja głównych sekretów i zmiany produkcyjne wymagają człowieka.

## Faza 1 — konfiguracja i walidacja lokalna

- [x] Zmienić nazwę Workera z `10x-astro-starter` na `parent-control` w [wrangler.jsonc](../../wrangler.jsonc).
- [x] Dodać blok `previews` i sprawdzić, czy wersja Wrangler z lockfile obsługuje Workers Previews.
- [x] Uzgodnić [tech-stack.md](../foundation/tech-stack.md) z decyzją o Workers.
- [x] Uruchomić `npm run lint`, `npx astro check`, `npm run build` i `npm run smoke` z lokalnym Supabase.
- [x] Sprawdzić build i preview w runtime Cloudflare oraz działanie obecnego logowania.

**Kryterium ukończenia:** testy przechodzą i istniejące uwierzytelnianie działa bez regresji.

## Faza 2 — konta i integracje zewnętrzne

- [x] **Człowiek:** przygotować konto Cloudflare, dostęp do repozytorium GitHub oraz uprawnienia do konfiguracji środowisk.
- [x] **Człowiek:** przygotować oddzielne projekty Supabase dla produkcji i testów; potwierdzić region, koszty, limity i możliwości odtwarzania kopii.
- [ ] Skonfigurować Site URL i dozwolone adresy przekierowań osobno dla obu projektów. Zweryfikować przepływ potwierdzenia e-maila; obecny kod nie przekazuje jawnego `redirectTo`.
  - 2026-12-05: w projekcie testowym ustawiono Site URL i dozwolony adres `https://main-parent-control.parent-control.workers.dev`. Użytkownik potwierdził otrzymanie e-maila, powrót do aplikacji i poprawne logowanie.
  - W projekcie produkcyjnym ustawiono jako planowany Site URL i dozwolony adres `https://parent-control.parent-control.workers.dev`. Produkcja nie jest jeszcze wdrożona; po wdrożeniu należy potwierdzić adres oraz przetestować e-mail i logowanie. W razie zmiany adresu zaktualizować oba ustawienia.
- [x] **Człowiek:** skonfigurować dostawcę SMTP w produkcyjnym projekcie Supabase. Konfiguracja zgłoszona przez użytkownika 2026-12-05; wysyłka nie została jeszcze przetestowana.
- [ ] Po wdrożeniu produkcji przetestować wysyłkę zaproszenia e-mailowego, jego akceptację i logowanie na adresie spoza zespołu Supabase. Samodzielna rejestracja może utworzyć nowe, odizolowane gospodarstwo; dołączenie do istniejącego wymaga zaproszenia. Jeśli używana jest własna domena nadawcza, zweryfikować także SPF/DKIM/DMARC.
- [x] Wybrać adres aplikacji: `workers.dev`; produkcja: `https://parent-control.parent-control.workers.dev`.
- [ ] Wdrożyć model gospodarstw zgodnie z [PRD](../foundation/prd.md): nowy użytkownik może utworzyć własne gospodarstwo, konto należy najwyżej do jednego gospodarstwa, a do istniejącego gospodarstwa można dołączyć wyłącznie po zaproszeniu e-mailowym od jego założyciela. Sprawdzić izolację danych między gospodarstwami; sam formularz rejestracji nie może dawać dostępu do cudzych danych.

**Kryterium ukończenia:** konta testowe potwierdzają e-mail, mogą utworzyć gospodarstwo lub dołączyć do niego przez zaproszenie i logują się we właściwym środowisku; preview nie korzysta z produkcyjnego Supabase.

## Instrukcja: połączenie Supabase i Wrangler

Poniższe czynności wykonuj z katalogu głównego repozytorium. Wszystkie wartości wpisuj samodzielnie w lokalnym edytorze, interaktywnym terminalu lub panelu dostawcy — nie wklejaj ich do rozmowy ani do tego planu. Pola i nazwy projektów poniżej są przykładami, a nie rzeczywistymi danymi.

### 1. Przygotuj projekty Supabase

- [ ] Zaloguj się do [Supabase Dashboard](https://supabase.com/dashboard) i utwórz dwa projekty, np. `parent-control-preview` i `parent-control-prod`. Potwierdź region oraz ewentualny koszt drugiego projektu przed utworzeniem.
- [ ] W każdym projekcie otwórz **Connect** lub ustawienia API i znajdź **Project URL** oraz **Publishable key**. Dla tej aplikacji używaj klucza publishable albo starszego `anon`; nigdy nie używaj `sb_secret_...` ani `service_role`, które omijają RLS.
- [ ] Zapisz sobie, który URL i klucz należą do którego projektu. W konfiguracji aplikacji nazwy pól to `SUPABASE_URL` i `SUPABASE_KEY`; nie zamieniaj wartości między środowiskami.
- [ ] W **Authentication → URL Configuration** ustaw Site URL produkcji na rzeczywisty adres aplikacji, a w projekcie testowym na właściwy adres preview. Dodaj dozwolone adresy przekierowań osobno dla każdego projektu, ograniczając produkcję do konkretnych adresów.
- [ ] W **Authentication → Email** sprawdź konfigurację potwierdzania adresu. Dla produkcji zachowaj potwierdzanie i po wdrożeniu przetestuj skonfigurowane SMTP, wysyłając wiadomość na adres, do którego masz dostęp. Domyślna usługa wysyła tylko do członków zespołu projektu i ma niskie limity.
- [ ] Po otrzymaniu adresu preview zweryfikuj link w wiadomości, powrót do właściwego środowiska i logowanie. Obecny endpoint rejestracji nie przekazuje `redirectTo`, więc sprawdź również Site URL i szablon wiadomości; nie zakładaj, że sam wpis na liście przekierowań wystarczy.

### 2. Skonfiguruj lokalne połączenie

- [ ] Użyj Node.js w wersji wskazanej w [.nvmrc](../../.nvmrc). Jeśli zależności nie są jeszcze zainstalowane, uruchom `npm ci`; nie instaluj ponownie adaptera Cloudflare ani Wranglera.
- [ ] Jeśli `.dev.vars` nie istnieje, utwórz go w katalogu głównym, na podstawie [.env.example](../../.env.example). Jeśli już istnieje, edytuj go bez nadpisywania pozostałych wartości:

  ```dotenv
  SUPABASE_URL=<URL-testowego-projektu>
  SUPABASE_KEY=<publishable-key-testowego-projektu>
  ```

- [ ] Zastąp oba znaczniki właściwymi wartościami **testowego** projektu. `.dev.vars` jest ignorowany przez Git; nie dodawaj go do repozytorium. Gdy istnieje `.dev.vars`, Wrangler wybiera go zamiast `.env` — umieść w nim obie wymagane wartości.
- [ ] Uruchom `npm run dev`, otwórz wskazany przez terminal adres i sprawdź utworzenie gospodarstwa przez testowe konto, zaproszenie drugiego konta e-mailem, akceptację zaproszenia oraz odmowę dostępu do danych innemu, niezaproszonemu kontu. Zamknij serwer po teście. Dla smoke testu użyj lokalnego Supabase zgodnie z [README](../../README.md), nie produkcyjnego projektu.

**Weryfikacja:** brak komunikatu o niepoprawnej konfiguracji nie dowodzi połączenia; poprawne logowanie testowego użytkownika potwierdza, że aplikacja może korzystać z Auth.

### 3. Zaloguj Wrangler do Cloudflare

- [ ] Zaloguj się do [Cloudflare Dashboard](https://dash.cloudflare.com/) i przygotuj właściwe konto Workers. Wrangler jest już zależnością projektu.
- [ ] W terminalu uruchom:

  ```bash
  npx wrangler --version
  npx wrangler login
  npx wrangler whoami
  ```

- [ ] Zatwierdź logowanie w przeglądarce i sprawdź w wyniku `whoami`, czy widoczne jest właściwe konto. Jeśli przeglądarka nie otworzy się automatycznie, użyj adresu podanego przez Wrangler. Do CI używany będzie osobny token, a nie lokalna sesja logowania.
- [ ] Przed pierwszym preview wykonaj zmiany z fazy 1 w [wrangler.jsonc](../../wrangler.jsonc): nazwa `parent-control` oraz `"previews": {}`. Sprawdź, czy nazwa nie należy już do innego Workera na wybranym koncie. Preview wymaga Wrangler **4.135.0 lub nowszego**.

### 4. Podłącz testowy Supabase do preview

- [ ] Po zatwierdzeniu publikacji preview uruchom `npm run build`, a następnie `npx wrangler preview`. Pierwszy preview może zostać utworzony bez wcześniejszego wdrożenia produkcyjnego. Jeśli Worker jeszcze nie istnieje i nie da się ustawić Preview Base, ten pierwszy preview może chwilowo działać bez konfiguracji Supabase; nie umieszczaj w nim danych prywatnych.
- [ ] Ustaw testowe wartości dla nowych preview, uruchamiając po kolei poniższe polecenia. Po każdym poleceniu Wrangler poprosi interaktywnie o wartość — wpisz odpowiednio **testowy** Project URL i **testowy** publishable key:

  ```bash
  npx wrangler preview base-config secret put SUPABASE_URL
  npx wrangler preview base-config secret put SUPABASE_KEY
  ```

- [ ] Jeśli preview z bieżącej gałęzi istniał przed ustawieniem Base, ustaw mu obie wartości osobno. Bez `--name` Wrangler wybiera bieżącą gałąź:

  ```bash
  npx wrangler preview secret put SUPABASE_URL
  npx wrangler preview secret put SUPABASE_KEY
  ```

- [ ] Ponownie wykonaj `npx wrangler preview`, otwórz zwrócony Preview URL, skonfiguruj odpowiedni URL w **testowym** Supabase i przetestuj logowanie oraz potwierdzenie e-maila. Jeśli logowanie nie działa, sprawdź środowisko projektu, adresy przekierowań oraz to, czy oba sekrety ustawiono dla właściwego preview — bez wypisywania ich wartości.

### 5. Przygotuj połączenie produkcyjne i CI

- [ ] **Dopiero po osobnej zgodzie na produkcję:** w Cloudflare Workers & Pages wybierz `parent-control` → **Settings → Variables and Secrets** i dodaj `SUPABASE_URL` oraz `SUPABASE_KEY` z **produkcyjnego** projektu, jako sekrety; zapisz i wdróż zmianę zgodnie z bramką fazy 5. Panel może wymagać istniejącego Workera.
- [ ] Alternatywnie użyj `npx wrangler secret put SUPABASE_URL` i `npx wrangler secret put SUPABASE_KEY`, wpisując wartości interaktywnie. **Każde polecenie natychmiast wdraża nową wersję**, więc nie uruchamiaj go przed zgodą na zmianę produkcyjną.
- [ ] Dla GitHub Actions w Cloudflare utwórz ograniczony do właściwego konta i niezbędnych operacji token API; skopiuj też account ID. W repozytorium GitHub otwórz **Settings → Secrets and variables → Actions** i dodaj `CLOUDFLARE_API_TOKEN` oraz `CLOUDFLARE_ACCOUNT_ID`. Nie wpisuj tokenu w pliku workflow.
- [ ] Po wdrożeniu workflow z fazy 4 sprawdź, że produkcyjne sekrety Workera pozostają niezależne od sekretów GitHub i preview, a produkcyjne logowanie korzysta z właściwego projektu.

**Rozwiązywanie problemów:** błędy uprawnień Wrangler sprawdzaj przez `npx wrangler whoami` i zakres tokenu; błędy logowania przez właściwy Project URL, klucz publishable, konfigurację Auth i SMTP. Nigdy nie publikuj wartości sekretów w logach ani zgłoszeniach.

## Faza 3 — bezpieczne preview

- [ ] Skonfigurować sekrety Preview Base wartościami testowego Supabase, bez kopiowania produkcyjnych. Zmiany Base nie aktualizują istniejących preview; dla pierwszego preview postępować zgodnie z instrukcją powyżej.
- [ ] Zbudować i wdrożyć gałąź testową:

  ```bash
  npm run build
  npx wrangler preview
  ```

- [ ] Sprawdzić SSR, assety, przekierowania, logowanie, wylogowanie i ochronę `/dashboard`; potwierdzić środowisko Supabase bez ujawniania sekretów.
- [ ] Zabezpieczyć dostęp do preview lub korzystać wyłącznie z danych syntetycznych. Adresy preview są domyślnie publiczne.
- [ ] Nie udostępniać sekretów ani uprawnień wdrożeniowych niezaufanemu kodowi, w szczególności PR-om z forków.

**Kryterium ukończenia:** preview działa na osobnym Supabase i przechodzi testy.

**Ograniczenie smoke testu:** [smoke.mjs](../../scripts/smoke.mjs) tworzy użytkownika i wymaga wyłączonego potwierdzania e-maila. Nie uruchamiać go na produkcji.

## Faza 4 — GitHub Actions i bramka produkcyjna

- [ ] Rozszerzyć [ci.yml](../../.github/workflows/ci.yml) tak, aby deployment następował dopiero po powodzeniu obu zadań CI.
- [ ] **Człowiek:** utworzyć token Cloudflare o minimalnych dostępnych uprawnieniach i zapisać go wraz z account ID w sekretach GitHub Actions.
- [ ] Zabezpieczyć gałąź `main`: wymagane zielone testy i zatwierdzenie PR. Zapewnić osobną jawną bramkę człowieka przed publikacją produkcyjną.
- [ ] Nie włączać równoległego auto-deploy przez Workers Builds; GitHub Actions pozostaje jednym źródłem wdrożeń.

**Przygotowany workflow:** [ci.yml](../../.github/workflows/ci.yml) obejmuje także domyślną gałąź `main`. Wdrożenie uruchamia się wyłącznie ręcznie (`workflow_dispatch`) dla `main`, po powodzeniu `ci` i `smoke`, a następnie po zatwierdzeniu środowiska `production`. Workflow przerywa, jeśli środowisko nie ma wymaganych recenzentów, administratorzy mogą omijać jego reguły albo `main` zmienił się przed wdrożeniem. Sam push i PR nie wdrażają aplikacji. Przed użyciem należy:

1. W ustawieniach GitHub utworzyć środowisko `production`, ustawić **Required reviewers** i wyłączyć możliwość omijania reguł przez administratorów.
2. W tym środowisku dodać sekrety `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `SUPABASE_URL` i `SUPABASE_KEY`. Dwa ostatnie muszą pochodzić z produkcyjnego projektu Supabase; klucz musi być typu publishable/anon.
3. Zabezpieczyć **`main`** przez PR i wymagane kontrole `ci` oraz `smoke`. Zmiany workflow wprowadzić przez PR, a po scaleniu uruchomić CI i potwierdzić jego wynik przed uruchomieniem wdrożenia.

Workflow i reguły środowiska nie zostały jeszcze zweryfikowane w GitHub Actions; przygotowanie pliku nie oznacza wdrożenia.

**Kryterium ukończenia:** niezatwierdzona lub nieprzetestowana zmiana nie może trafić na produkcję.

## Faza 5 — pierwsze wdrożenie produkcyjne

- [ ] **Człowiek:** zatwierdzić plan, adres i konfigurację produkcyjną przed zmianami na platformie.
- [ ] Skonfigurować produkcyjne `SUPABASE_URL` i `SUPABASE_KEY` jako sekrety Workera; użyć klucza `anon`/publishable, nie `service_role`.
- [ ] Wdrożyć zatwierdzony build przez CI; podstawowe polecenia wdrożeniowe:

  ```bash
  npm run build
  npx wrangler deploy
  ```

- [ ] Sprawdzić stronę, assety, HTTPS, logowanie, potwierdzenie e-maila, wylogowanie i odmowę dostępu niezalogowanym.
- [ ] Zapisać adres wdrożenia oraz identyfikator wersji; sprawdzić logi i błędy.

**Kryterium ukończenia:** techniczne wdrożenie działa i przeszło powyższe kontrole.

**Bramka:** `wrangler secret put` tworzy i natychmiast wdraża nową wersję Workera. Produkcyjne ustawianie i rotacja sekretów również wymagają zgody człowieka.

## Faza 6 — utrzymanie i gotowość produktu

- [ ] Ustawić monitoring błędów, zużycia CPU i kosztów; nie logować danych zdrowotnych, tokenów ani cookies.
- [ ] Udokumentować i przećwiczyć rollback w środowisku testowym:

  ```bash
  npx wrangler deployments list
  npx wrangler rollback <version-id>
  ```

- [ ] Dla przyszłych migracji Supabase stosować zgodność wsteczną i osobny plan odzyskiwania danych. Rollback Workera nie cofa bazy.
- [ ] Przed użyciem prawdziwych danych wdrożyć i przetestować funkcje lekowe, RLS i izolację danych między gospodarstwami, ograniczenie do jednego gospodarstwa na konto, zapraszanie wyłącznie przez założyciela, brak cache danych osobistych, dostęp członków oraz aktualność stanu poniżej **5 sekund** zgodnie z PRD.
- [ ] Osobno potwierdzić 30-dniową sesję i scenariusze awarii sieci. Do spełnienia tych warunków aplikacja nie powinna służyć do koordynacji leków.

**Kryterium ukończenia:** utrzymanie i rollback są sprawdzone, a przed użyciem rodzinnym spełniono wszystkie warunki produktowe.

## Dokumentacja zewnętrzna

- [Astro na Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)
- [Konfiguracja Workers Previews](https://developers.cloudflare.com/workers/previews/configuration/)
- [Sekrety Workers](https://developers.cloudflare.com/workers/configuration/secrets/)
- [GitHub Actions dla Workers](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)
- [Przekierowania Supabase Auth](https://supabase.com/docs/guides/auth/redirect-urls)
- [Supabase SMTP](https://supabase.com/docs/guides/auth/auth-smtp)
- [Rollback Workers](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/)
