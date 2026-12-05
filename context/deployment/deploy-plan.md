# Plan testowego wdrożenia startera

**Status:** zmiana planu do zatwierdzenia; wdrożenie produkcyjne niepotwierdzone.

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

## Faza 2 — przygotowanie produkcji

Dotychczas odnotowano:

- [x] Przygotowano konto Cloudflare oraz oddzielne projekty Supabase dla produkcji i testów.
- [x] Wybrano planowany adres produkcyjny `https://parent-control.parent-control.workers.dev`.
- [x] Użytkownik zgłosił konfigurację produkcyjnego SMTP 2026-12-05; wysyłka nie została jeszcze przetestowana.
- [x] Dla testowego preview zgłoszono poprawny powrót z e-maila i logowanie. Ten wynik nie potwierdza działania produkcji.

Przed zmianami produkcyjnymi:

- [x] **Człowiek (potwierdzono 2026-12-05):** potwierdzono właściwe konto Cloudflare, projekt produkcyjny Supabase, koszty, limity i możliwości odtwarzania kopii.
- [ ] W Supabase zweryfikować Site URL i dozwolone adresy przekierowań dla rzeczywistego adresu produkcyjnego oraz zachować potwierdzanie e-maila. Planowany adres ustawiono wcześniej; potwierdzić go po wdrożeniu. Endpoint rejestracji nie przekazuje jawnego `redirectTo`.
- [ ] Sprawdzić stan schematu i migracji produkcyjnego Supabase. Jeśli wymagane są migracje, przygotować i osobno zatwierdzić ich zastosowanie oraz plan odzyskiwania danych. Rollback Workera nie cofa bazy.
- [ ] Przygotować produkcyjny Project URL i klucz publishable albo `anon` do wpisania przez człowieka. Nie używać `sb_secret_...` ani `service_role`, które omijają RLS.
- [ ] Sprawdzić wersję Wrangler i konto:

  ```bash
  npx wrangler --version
  npx wrangler login
  npx wrangler whoami
  ```

- [ ] Potwierdzić, że `parent-control` wskazuje właściwy Worker na właściwym koncie i nie spowoduje nadpisania innej aplikacji.

**Kryterium ukończenia:** konto, adres, schemat i wartości konfiguracji zostały sprawdzone, a zakres ewentualnych migracji jest znany.

## Faza 3 — ręczne wdrożenie produkcyjne

- [ ] **Człowiek:** po przejrzeniu wyników lokalnych testów i konfiguracji udzielić osobnej zgody na pierwsze wdrożenie oraz ustawienie sekretów produkcyjnych.
- [ ] Ustawić `SUPABASE_URL` i `SUPABASE_KEY` z produkcyjnego projektu jako sekrety Workera w **Workers & Pages → parent-control → Settings → Variables and Secrets**. Alternatywnie użyć `npx wrangler secret put SUPABASE_URL` i `npx wrangler secret put SUPABASE_KEY`, wpisując wartości interaktywnie. Panel może wymagać istniejącego Workera.
- [ ] Wdrożyć ręcznie zweryfikowany kod z katalogu głównego repozytorium:

  ```bash
  npm run build
  npx wrangler deploy
  ```

- [ ] Jeśli pierwszy Worker musi powstać przed ustawieniem sekretów, ustalić kolejność z człowiekiem przed publikacją. Do czasu skonfigurowania obu sekretów uwierzytelnianie może nie działać; nie używać wtedy aplikacji ani danych prywatnych.
- [ ] Zapisać rzeczywisty adres, identyfikator wdrożenia oraz wdrożony commit lub stan drzewa roboczego.

**Bramka:** `wrangler secret put` tworzy i natychmiast wdraża nową wersję Workera; zapis sekretów w panelu również może wymagać wdrożenia. Żadnej z tych zmian nie wykonywać przed zgodą człowieka.

## Faza 4 — weryfikacja testowego wdrożenia

- [ ] Sprawdzić stronę, assety, HTTPS, logowanie, potwierdzenie e-maila, wylogowanie i odmowę dostępu niezalogowanym. Potwierdzić, że używany jest produkcyjny Supabase, bez ujawniania wartości konfiguracji.
- [ ] Przetestować wysyłkę potwierdzenia e-maila na adres spoza zespołu Supabase oraz powrót do właściwego adresu aplikacji. Jeśli używana jest własna domena nadawcza, zweryfikować SPF/DKIM/DMARC.
- [ ] Sprawdzić logi i błędy; nie logować danych zdrowotnych, tokenów ani cookies.

**Kryterium ukończenia:** starter działa pod docelowym adresem i przechodzi powyższe kontrole z użyciem kont testowych. Nie oznacza to gotowości produktu do użycia rodzinnego.

## Dokumentacja zewnętrzna

- [Astro na Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)
- [Sekrety Workers](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Przekierowania Supabase Auth](https://supabase.com/docs/guides/auth/redirect-urls)
- [Supabase SMTP](https://supabase.com/docs/guides/auth/auth-smtp)
- [Rollback Workers](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/)
