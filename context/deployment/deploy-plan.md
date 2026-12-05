# Plan testowego wdrożenia startera

**Status:** testowe wdrożenie zweryfikowane; produkt nie jest gotowy do użytku rodzinnego.

**Cel:** ręczne, testowe wdrożenie obecnego startera Astro SSR z logowaniem na docelowy produkcyjny Cloudflare Worker, z produkcyjnym Supabase.

**Źródła projektu:** [infrastructure.md](../foundation/infrastructure.md), [tech-stack.md](../foundation/tech-stack.md), [PRD](../foundation/prd.md).

Checkbox oznacza zadanie wykonane i zweryfikowane. Zatwierdzenie tego planu nie zastępuje osobnej zgody na zmiany produkcyjne.

## Zakres i ograniczenia

- CI/CD, połączenie GitHub z Cloudflare i automatyczne wdrożenia odkładamy na później. Nie są warunkiem pierwszego wdrożenia.
- Istniejący [ci.yml](../../.github/workflows/ci.yml) pozostaje bez zmian; jego ręczny workflow wdrożeniowy nie jest używany w tym planie. Nie włączać równoległego auto-deploy.
- Przed wdrożeniem wymagane są lokalne kontrole, w tym smoke test z **lokalnym** Supabase. Lokalne sprawdzenia nie są automatyczną bramką GitHuba.
- Preview Cloudflare ani osobny zdalny testowy Supabase nie są wymagane do tego wdrożenia. Dotychczasowe środowiska pozostają bez zmian.
- Wdrażamy istniejący starter ze stronami, rejestracją i logowaniem, bez implementowania nowych funkcji produktu. Nie jest to pusta strona ani wdrożenie gotowego produktu.
- Worker i Supabase są produkcyjnymi zasobami, ale na tym etapie służą wyłącznie do testów. Używać tylko danych i kont testowych; nie wprowadzać rzeczywistych danych rodzinnych ani nie traktować aplikacji jako gotowej do koordynacji leków.
- Funkcje lekowe, gospodarstwa, zaproszenia i pozostałe wymagania produktu nie są częścią tego wdrożenia ani jego kryterium ukończenia.
- Nie umieszczać sekretów w repozytorium, logach ani rozmowie. Operacje niszczące, rotacja głównych sekretów i zmiany produkcyjne wymagają człowieka.

## Faza 1 — walidacja lokalna

Dotychczasowe wykonane kroki:

- [x] Ustawiono nazwę Workera `parent-control` i blok `previews` w [wrangler.jsonc](../../wrangler.jsonc).
- [x] Uzgodniono [tech-stack.md](../foundation/tech-stack.md) z decyzją o Workers.
- [x] Uruchomiono lint, Astro check, build i smoke test z lokalnym Supabase; sprawdzono build i preview w runtime Cloudflare.

Przed właściwym wdrożeniem powtórzyć walidację dla dokładnie tego stanu kodu, który zostanie wdrożony:

- [x] Użyć Node.js z [.nvmrc](../../.nvmrc), uruchomić lokalny Supabase (`SUPABASE_EXPERIMENTAL_STACK=1 npx --yes supabase@3.5.0 start --runtime podman`; wymaga Podmana i experimental stack) i skonfigurować lokalne `SUPABASE_URL` oraz `SUPABASE_KEY` w `.env` i `.dev.vars`. Nie używać danych produkcyjnych.
- [x] Uruchomić:

  ```bash
  npx astro sync
  npm run lint
  npx astro check
  npm run build
  ```

- [x] Uruchomić `npm run preview` i w drugim terminalu `BASE_URL=http://localhost:4321 npm run smoke`. Po teście zatrzymać serwer preview. Smoke test tworzy użytkownika i wymaga wyłączonego potwierdzania e-maila; **nie uruchamiać go na produkcji**.
- [x] Zanotować w tym planie sprawdzony commit lub stan drzewa roboczego i wyniki. Jeśli kod zmieni się przed wdrożeniem, powtórzyć odpowiednie kontrole.

**Kryterium ukończenia:** wszystkie kontrole przechodzą dla wdrażanego kodu.

**Wynik wykonania (2026-12-05; baza commit `3de9331`, sprawdzony stan roboczy):** uruchomiono lokalny Supabase przez CLI 3.5.0 z runtime Podman. Zmieniono przestarzałą sekcję `[inbucket]` na `[local_smtp]` w [config.toml](../../supabase/config.toml), aby CLI v3 mógł odczytać konfigurację. `astro sync`, lint, `astro check` (29 plików, 0 błędów i ostrzeżeń), build oraz wszystkie 8 kroków smoke testu przeszły na Node.js 26.13.0 z lokalnym Supabase. Build zgłosił ostrzeżenie o braku `site` w konfiguracji sitemap. Test korzystał z lokalnych sekretów w ignorowanych `.env` i `.dev.vars`, bez danych produkcyjnych.

## Faza 2 — przygotowanie produkcji (zakończona dla zakresu testowego logowania)

Dotychczas odnotowano:

- [x] Przygotowano konto Cloudflare oraz oddzielne projekty Supabase dla produkcji i testów.
- [x] Wybrano planowany adres produkcyjny `https://parent-control.parent-control.workers.dev`.
- [x] Użytkownik zgłosił konfigurację produkcyjnego SMTP 2026-12-05; wysyłka nie została jeszcze przetestowana.
- [x] Dla testowego preview zgłoszono poprawny powrót z e-maila i logowanie. Ten wynik nie potwierdza działania produkcji.

Przed zmianami produkcyjnymi:

- [x] **Człowiek (potwierdzono 2026-12-05):** potwierdzono właściwe konto Cloudflare, projekt produkcyjny Supabase, koszty, limity i możliwości odtwarzania kopii.
- [x] **Potwierdzone przez użytkownika 2026-12-05:** produkcyjny Site URL i dozwolone redirect URLs w Supabase są poprawne.
- [x] Potwierdzono w Fazie 4 na koncie testowym: produkcyjne potwierdzanie e-maila działa, a link wraca do aplikacji. Endpoint rejestracji nie przekazuje jawnego `redirectTo`.
- [x] Zakres wdrożenia obejmuje wyłącznie starter i testy uwierzytelniania; nie wdrożono funkcji PRD wymagających własnego schematu aplikacji, więc migracje aplikacyjne nie są potrzebne na tym etapie. Schemat/migracje produkcyjnej bazy nie zostały wykonane i baza nie była zmieniana. Zaprojektować oraz osobno zatwierdzić migracje i plan odzyskiwania przed wdrożeniem funkcji PRD zapisujących własne dane.
- [x] Przygotowano produkcyjny Project URL `https://dxjxjvsvrmynsvsxsjfn.supabase.co` i identyfikację klucza publishable produkcyjnego projektu. Pełna wartość klucza nie została zapisana ani ujawniona w tym planie; wpisuje ją człowiek w Fazy 3. Nie używać `sb_secret_...` ani `service_role`, które omijają RLS.
- [x] Sprawdzono wersję Wrangler i konto:

  ```bash
  npx wrangler --version
  npx wrangler login
  npx wrangler whoami
  ```

- [x] Potwierdzono, że konfiguracja wskazuje Worker `parent-control` na właściwym koncie i nie nadpisze istniejącego wdrożenia.

**Pozostałe do zamknięcia w Fazie 2:** brak dla testowego wdrożenia logowania. Schemat i migracje aplikacyjne pozostają poza zakresem do czasu wdrażania funkcji PRD, które wymagają własnych tabel.

**Wynik częściowy (2026-12-05):** Wrangler 4.171.0 jest zalogowany do konta `Gawlinski.michal@gmail.com's Account`, account ID `229b19b0fe2885c126f2efcd0eebb0db`. [wrangler.jsonc](../../wrangler.jsonc) jawnie definiuje Worker `parent-control`; lista wdrożeń i wersji nie zwróciła wcześniejszych wdrożeń, więc pierwsze wdrożenie nie nadpisze istniejącej wersji pod tą nazwą. Dostępne projekty Supabase to aktywny produkcyjny `parent-control-v2` (`dxjxjvsvrmynsvsxsjfn`) oraz oddzielny testowy `parent-control-v2-test` (`ilgoczcvnbtopcowmnxl`). Repozytorium nie zawiera plików migracji ani instrukcji SQL dla Supabase. Użytkownik potwierdził poprawność produkcyjnego Site URL i redirect URLs; potwierdził też, że schemat/migracje produkcyjnej bazy nie zostały wykonane. Nie wprowadzono zmian w produkcyjnym projekcie.

## Faza 3 — ręczne wdrożenie produkcyjne

- [x] **Człowiek (potwierdzono 2026-12-05):** po przejrzeniu wyników lokalnych testów i konfiguracji udzielono osobnej zgody na pierwsze wdrożenie oraz ustawienie sekretów produkcyjnych.
- [x] Ustawiono `SUPABASE_URL` i `SUPABASE_KEY` z produkcyjnego projektu jako sekrety Workera. Wartości wprowadzono przez niewyświetlające się w terminalu strumienie CLI; nie zapisano ich w repozytorium ani logach.
- [x] Wdrożono ręcznie zweryfikowany kod z katalogu głównego repozytorium:

  ```bash
  npm run build
  npx wrangler deploy
  ```

- [x] Pierwszy Worker utworzył się przed sekretami, po czym oba sekrety zostały ustawione bez użycia aplikacji lub danych prywatnych w trakcie konfiguracji.
- [x] Rzeczywisty adres: `https://parent-control.parent-control.workers.dev`; ostatnia wersja po ustawieniu obu sekretów: `2442eb94-eb80-45d4-8d68-c6cd25efbfa3`; wdrożony stan roboczy oparty na bazie commit `3de9331`, z dokumentacją fazy 3 w tym commicie planu.

**Bramka:** `wrangler secret put` tworzy i natychmiast wdraża nową wersję Workera; zapis sekretów w panelu również może wymagać wdrożenia. Żadnej z tych zmian nie wykonywać przed zgodą człowieka.

## Faza 4 — weryfikacja testowego wdrożenia

- [x] Sprawdzić strony, assety, HTTPS oraz odmowę dostępu niezalogowanym.
- [x] Zalogować dedykowane konto testowe, otworzyć chroniony dashboard i wylogować się. Potwierdzić skonfigurowanie sekretów produkcyjnego Supabase bez ujawniania ich wartości.
- [x] Potwierdzić dostarczenie wiadomości na skrzynkę spoza zespołu Supabase oraz powrót z linku potwierdzającego do aplikacji (potwierdzenie użytkownika).
- [x] Użytkownik potwierdził użycie współdzielonego nadawcy SMTP; kontrola SPF/DKIM/DMARC własnej domeny nie dotyczy.
- [x] Sprawdzić błędy Workera podczas własnych testów; nie logować danych zdrowotnych, tokenów ani cookies.

**Wynik (2026-12-05):** test obejmował wyłącznie starter i uwierzytelnianie; nie wdrożono żadnych funkcji PRD poza testowaniem logowania. Publiczne strony `/`, `/auth/signin`, `/auth/signup` i `/auth/confirm-email` zwróciły HTTP 200; favicon i arkusz CSS zwróciły HTTP 200. HTTPS działa, a anonimowe żądanie `/dashboard` przekierowuje do `/auth/signin`. Użytkownik potwierdził test wiadomości e-mail na zewnętrznej skrzynce i użycie linku potwierdzającego; używany jest współdzielony nadawca SMTP. Zalogowana sesja otworzyła `/dashboard`; po wylogowaniu strona główna pokazała stan niezalogowany, a kolejne żądanie `/dashboard` przekierowało do `/auth/signin`. W Workerze istnieją sekrety `SUPABASE_URL` i `SUPABASE_KEY`; ich wartości nie były odczytywane. Ogonek Cloudflare ograniczony do błędów i własnego IP nie zwrócił błędów podczas sprawdzanych żądań; nie jest to przegląd historycznych logów ani ruchu innych użytkowników. Konto testowe pozostaje w Supabase.

**Kryterium ukończenia:** starter działa pod docelowym adresem i przechodzi powyższe kontrole z użyciem kont testowych. Nie oznacza to gotowości produktu do użycia rodzinnego.

## Instrukcja ręczna — od testów do produkcji

Polecenia wykonuj w Bashu, w katalogu głównym repozytorium. Zatrzymaj się przy pierwszym błędzie; nie wdrażaj kodu, dopóki wszystkie kontrole lokalne nie przejdą. To instrukcja kolejnego wdrożenia istniejącego Workera, a nie potwierdzenie, że zostało ono wykonane.

### 1. Przygotowanie i lokalny Supabase

Wymagane są Node.js z [.nvmrc](../../.nvmrc), npm, uruchomiony Podman i konto Cloudflare z dostępem do właściwego Workera. Jeśli używasz `nvm`:

```bash
nvm install
nvm use
node --version
git status --short
git log -1 --oneline
npm ci
```

Sprawdź zmiany w drzewie roboczym: Wrangler wdroży również niezacommitowane zmiany. Zanotuj commit i stan drzewa, aby dało się ustalić, co przetestowano i wdrożono. `npm ci` odtwarza lokalne zależności na podstawie lockfile.

Uruchom lokalny Supabase; wynik zawiera **lokalny** adres API oraz klucz `anon`:

```bash
SUPABASE_EXPERIMENTAL_STACK=1 npx --yes supabase@3.5.0 start --runtime podman
```

Wynik może zawierać także inne klucze: nie kopiuj go do rozmowy ani logów. Ręcznie ustaw w ignorowanych plikach `.env` i `.dev.vars` te same lokalne wartości `SUPABASE_URL` (API URL) i `SUPABASE_KEY` (klucz `anon`); nie używaj klucza `service_role`. Jeśli pliki już istnieją, sprawdź je i zachowaj ich zawartość przed zmianą — nie nadpisuj ich bez potrzeby. Potwierdź, że `SUPABASE_URL` wskazuje lokalny serwer, a w [config.toml](../../supabase/config.toml) lokalne `auth.email.enable_confirmations` ma wartość `false`. Nie zmieniaj tego ustawienia w produkcyjnym Supabase na potrzeby testu.

### 2. Kontrole i smoke test

```bash
npx astro sync &&
npm run lint &&
npx astro check &&
npm run build
```

W pierwszym terminalu uruchom preview z tego builda:

```bash
npm run preview -- --port 4321
```

Po komunikacie o gotowości, w drugim terminalu, z katalogu repozytorium:

```bash
BASE_URL=http://localhost:4321 npm run smoke
```

Wszystkie kroki muszą mieć wynik `PASS`. Smoke test tworzy użytkownika, dlatego **uruchamiaj go wyłącznie na lokalnym preview z lokalnym Supabase, nigdy na produkcji**. Zatrzymaj preview przez `Ctrl+C` w pierwszym terminalu. Lokalnego Supabase nie wyłączaj, jeśli korzystają z niego inne procesy lub osoby.

### 3. Sprawdzenie produkcji i wdrożenie

Sprawdź konto, konfigurację [wrangler.jsonc](../../wrangler.jsonc), stan wdrożeń i nazwy skonfigurowanych sekretów:

```bash
npx wrangler --version
npx wrangler whoami
npx wrangler deployments list
npx wrangler secret list
```

Jeśli nie jesteś zalogowany, wykonaj `npx wrangler login` i ponownie `npx wrangler whoami`. Przed wdrożeniem człowiek musi potwierdzić właściwe konto, Worker `parent-control`, projekt produkcyjny Supabase oraz zgodę na zmianę produkcyjną. Istniejące sekrety `SUPABASE_URL` i `SUPABASE_KEY` pozostaw bez zmian, jeśli są poprawne.

Jeśli sekrety trzeba **utworzyć lub zmienić**, po osobnym zatwierdzeniu użyj interaktywnych poleceń poniżej. Wprowadź produkcyjny Project URL i klucz publishable/anon właściwego projektu, bez wpisywania wartości w samym poleceniu ani w historii powłoki. Nie używaj `service_role` ani `sb_secret_...`.

```bash
npx wrangler secret put SUPABASE_URL
npx wrangler secret put SUPABASE_KEY
```

Każde `secret put` natychmiast wdraża nową wersję Workera; nie jest to operacja tylko lokalna. Unikaj jej, jeśli sekrety nie wymagają zmiany. Lokalnych `.env` i `.dev.vars` nie wysyłaj do Cloudflare.

Jeżeli kod lub konfiguracja aplikacji zmieniły się po testach, wróć do kroku 2. Po zatwierdzeniu wdróż przetestowany build:

```bash
npx wrangler deploy
npx wrangler deployments list
```

Zapisz w wyniku wdrożenia commit, istotne niezacommitowane zmiany, wyniki testów oraz identyfikator wdrożonej wersji. `git push` nie wdraża aplikacji w tym planie; publikacja odbywa się poleceniem `wrangler deploy`.

### 4. Weryfikacja produkcji

Sprawdź publiczne strony i przekierowanie niezalogowanego użytkownika:

```bash
curl -sS -o /dev/null -w 'Strona główna: HTTP %{http_code}\n' https://parent-control.parent-control.workers.dev/
curl -sS -o /dev/null -w 'Logowanie: HTTP %{http_code}\n' https://parent-control.parent-control.workers.dev/auth/signin
curl -sS -o /dev/null -w 'Dashboard: HTTP %{http_code}, przekierowanie: %{redirect_url}\n' https://parent-control.parent-control.workers.dev/dashboard
```

Oczekiwane wyniki to odpowiednio `200`, `200` oraz `302` do `/auth/signin`. Następnie w przeglądarce użyj wyłącznie konta testowego: sprawdź logowanie, dashboard, wylogowanie i ponowną odmowę dostępu do dashboardu; w razie potrzeby sprawdź również rejestrację i link potwierdzający e-mail. Przy błędach sprawdź logi Workera, nie ujawniając tokenów ani cookies. Nie używaj automatycznego smoke testu na produkcji.

## Dokumentacja zewnętrzna

- [Astro na Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)
- [Sekrety Workers](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Przekierowania Supabase Auth](https://supabase.com/docs/guides/auth/redirect-urls)
- [Supabase SMTP](https://supabase.com/docs/guides/auth/auth-smtp)
- [Rollback Workers](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/)
