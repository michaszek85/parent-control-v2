---
project: "parent control"
context_type: greenfield
product_type: web-app
target_scale:
  users: small
  qps: low
  data_volume: small
created: 2026-11-26
updated: 2026-12-05
timeline_budget:
  mvp_weeks: 3
  hard_deadline: 2026-12-24
  after_hours_only: true
checkpoint:
  current_phase: 8
  phases_completed: [1, 2, 3, 4, 5, 6, 7]
  gray_areas_resolved:
    - topic: "pain category"
      decision: "Narzut koordynacyjny, dane uwięzione u drugiej osoby, tarcie w codziennym workflow, paraliż decyzyjny / ryzyko błędu"
    - topic: "insight vs status quo"
      decision: "Wiadomości giną w czacie i brakuje prostego, jednoznacznego statusu tu i teraz"
    - topic: "primary persona scope"
      decision: "Każdy użytkownik może utworzyć gospodarstwo lub dołączyć do niego na zaproszenie; jedno konto może należeć najwyżej do jednego gospodarstwa"
    - topic: "auth strategy"
      decision: "Indywidualne konta; założyciel zaprasza członków e-mailem; członkowie mają równe prawa do danych, ale tylko założyciel może zapraszać"
    - topic: "mvp scope & timeline"
      decision: "Przepływ MVP skupiony na chorobach i podawaniu leków (rano/południe/wieczór); 3 tygodnie po godzinach; czas TV w Secondary"
    - topic: "socratic fr refinement"
      decision: "Połączono tworzenie choroby bezpośrednio z profilem dziecka (zamiast osobnego kroku przypisywania); doprecyzowano cofanie odhaczenia oraz widoczność autora i godziny podania dawki"
    - topic: "business rule & nfrs"
      decision: "Reguła wyznaczania aktywnych/podanych/zakończonych dawek na dany dzień; NFR: świeżość < 5 s, sesja ≥ 30 dni, mobile+desktop, ścisła prywatność danych zdrowotnych"
    - topic: "product framing & non-goals"
      decision: "web-app, users: small, hard_deadline: 2026-12-24, after_hours_only: true; wiele odizolowanych gospodarstw, jedno gospodarstwo na konto; 5 jawnych Non-Goals (bez TV, bez interwałów/push, bez wielu gospodarstw na konto i dodatkowych poziomów uprawnień, bez bazy medycznej, bez offline-first/natywnych aplikacji)"
    - topic: "household ownership and invitations"
      decision: "Użytkownik bez gospodarstwa może je utworzyć albo dołączyć do jednego przez zaproszenie e-mailowe; wyłącznie założyciel może zapraszać kolejnych członków"
  frs_drafted: 7
  quality_check_status: accepted
---

# Shape Notes

## Seed Idea

> aplikacja dla  rodzicow ktorzy czesto mijaja sie w domu  do wymiany informacji o czynnosciach ktore wykonywaly dzieci , pilnowania podawania lekow

## Vision & Problem Statement

Rodzice pracujący w różnych godzinach, którzy często mijają się w domu w ciągu dnia, przy przekazywaniu opieki nad dziećmi (np. jeden rodzic wychodzi do pracy o 14:00, drugi wraca chwilę po 14:00) nie mają pewnej informacji, czy dziecko otrzymało już zaplanowaną dawkę leku podczas choroby ani czy wykorzystało już ustalony czas oglądania telewizji. Dzisiaj muszą dzwonić do drugiego rodzica będącego już w pracy, co generuje narzut koordynacyjny, tarcie w codziennym workflow, stres i ryzyko pominięcia lub zdublowania dawki leku.

Istniejące kanały (czat, SMS) zawodzą, ponieważ wiadomości giną w natłoku innych rozmów i brakuje w nich prostego, jednoznacznego statusu „tu i teraz” (podano / nie podano, obejrzano / nie obejrzano), który można sprawdzić w sekundę bez kontaktu z drugim rodzicem.

*Notatka skali (100x):* Sama reguła domenowa wyznaczania dawek na dzień nie zmienia się przy większej liczbie rodzin — przy ewentualnym skalowaniu kluczowa staje się izolacja danych między gospodarstwami i prosty onboarding drugiego rodzica.

## User & Persona

**Primary persona:** Rodzic pracujący zmianowo / w różnych godzinach niż drugi rodzic, w ramach jednego konkretnego gospodarstwa domowego (dwoje rodziców: użytkownik i partner/ka).

- **Kontekst:** Opieka nad dziećmi w trakcie choroby (pilnowanie dawek leków) oraz codzienne pilnowanie aktywności dzieci (np. limit czasu przed telewizorem).
- **Moment użycia:** Przekazanie opieki w ciągu dnia (wyjście jednego rodzica do pracy, powrót drugiego do domu) oraz moment podania leku lub zakończenia aktywności dziecka.

## Success Criteria

### Primary
- Rodzic 1 wprowadza chorobę dla wybranego dziecka, definiuje lek z dawkowaniem (rano / południe / wieczór) i odhacza podanie dawki, a Rodzic 2 po otwarciu profilu tego samego dziecka widzi aktualny status podania leku bez konieczności dzwonienia.

### Secondary
- Śledzenie dziennego czasu oglądania telewizji przez dzieci.
- Historia zakończonych chorób i podanych dawek leków.
- Widoczność autora (który rodzic) oraz godziny podania dawki.

### Guardrails
- Brak ryzyka podwójnej dawki — stan podania leku musi być zawsze aktualny i jednoznaczny dla obojga rodziców.

## User Stories

### US-01: Sprawdzenie i odhaczenie podania leku między rodzicami

- **Given** zalogowany Rodzic 1 utworzył profil dziecka i przypisał mu aktywną chorobę z lekiem (dawkowanie: rano / południe / wieczór, określona liczba dni)
- **When** Rodzic 1 odhacza podanie dawki leku przed wyjściem do pracy, a Rodzic 2 po powrocie otwiera profil tego samego dziecka i wybraną chorobę
- **Then** Rodzic 2 widzi aktualny status dawki jako „podano” bez konieczności dzwonienia do Rodzica 1

#### Acceptance Criteria
- Odhaczenie dawki przez jednego rodzica jest widoczne dla drugiego rodzica na jego urządzeniu
- Status każdej zaplanowanej dawki na dany dzień (rano / południe / wieczór) jest jednoznaczny (podano / nie podano)

## Functional Requirements

- FR-001: Parent can create a child profile. Priority: must-have
  > Socrates: Counter-argument considered: "Ryzyko duplikatów profili utworzonych przez oboje rodziców." Resolution: kept; współdzielona lista dzieci w gospodarstwie domowym pozwala od razu zobaczyć istniejące profile i uniknąć duplikatów.
- FR-002: Parent can create an illness directly for a selected child, defining its medications, dosing schedule (morning / noon / evening), and treatment duration in days per medication. Priority: must-have
  > Socrates: Counter-arguments considered: (1) "Stałe pory (rano/południe/wieczór) nie pokryją leków branych co X godzin lub doraźnie." (2) "Osobny krok przypisywania choroby do dziecka to zbędna złożoność — lepiej tworzyć chorobę od razu u dziecka." Resolution: połączono tworzenie choroby z wyborem dziecka (usunięto osobny FR przypisywania); stałe pory zostają w MVP dla prostoty, z jawną świadomością ograniczenia dla leków interwałowych/doraźnych.
- FR-003: Parent can mark a scheduled medication dose as given (recording who gave it and when) and undo an accidental mark. Priority: must-have
  > Socrates: Counter-arguments considered: (1) "Brak możliwości cofnięcia przypadkowego kliknięcia grozi pominięciem dawki." (2) "Brak godziny i autora podania obniża zaufanie drugiego rodzica." Resolution: rozszerzono FR o możliwość cofnięcia odhaczenia oraz zapis autora i czasu podania.
- FR-004: Parent can view the current daily medication administration status (given / not given) for their children without stale data. Priority: must-have
  > Socrates: Counter-arguments considered: (1) "Konieczność wchodzenia w profil każdego dziecka osobno spowalnia szybki rzut oka «co dziś?»." (2) "Nieaktualny (zcache’owany) widok grozi podaniem podwójnej dawki." Resolution: kept; widok musi zapewniać zawsze aktualny status i szybki wgląd w dzisiejsze dawki.
- FR-005: Parent can sign in to their individual account and access the shared household data. Priority: must-have
  > Socrates: Counter-argument considered: "Zbyt krótkie sesje logowania zabiją użyteczność «w biegu»." Resolution: kept; wymaganie utrzymania sesji między wizytami ujęte jako oczekiwanie jakościowe (NFR).
- FR-006: An authenticated user without a household can create one; each account can belong to at most one household. Priority: must-have
- FR-007: Only the household creator can invite additional members by email; invitees must accept the invitation to access that household. Priority: must-have

## Non-Functional Requirements

- Zmiana statusu podania dawki zapisana przez jednego rodzica jest widoczna dla drugiego rodzica w czasie poniżej 5 sekund od zapisu po otwarciu lub odświeżeniu widoku, bez prezentowania nieaktualnych danych.
- Zalogowany rodzic pozostaje zalogowany na swoim zaufanym urządzeniu przez co najmniej 30 dni bez konieczności ponownego podawania poświadczeń, aby możliwe było szybkie sprawdzenie i odhaczenie dawki w pośpiechu.
- Produkt jest w pełni użyteczny zarówno na urządzeniach mobilnych, jak i na komputerach w dwóch najnowszych głównych wersjach popularnych przeglądarek.
- Dane dotyczące dzieci, ich chorób i podawanych leków są dostępne wyłącznie dla uwierzytelnionych członków przypisanych do danego gospodarstwa domowego. Dane różnych gospodarstw są od siebie odizolowane i nie są udostępniane osobom spoza danego gospodarstwa.

## Business Logic

Na podstawie daty rozpoczęcia choroby, zdefiniowanego dawkowania (rano / południe / wieczór), liczby dni trwania terapii oraz dotychczasowych odhaczeń aplikacja wyznacza na dany dzień, które dawki leków należy jeszcze podać dziecku, a które zostały już podane i nie wolno ich powtarzać.

Rodzic wprowadza dla wybranego dziecka chorobę wraz z listą leków, przypisanymi porami podawania (rano, południe, wieczór) oraz liczbą dni kuracji dla każdego leku, a następnie w ciągu dnia odhacza (lub w razie pomyłki cofa) podanie konkretnej dawki.

W rezultacie oboje rodzice widzą na dany dzień jednoznaczny stan każdej zaplanowanej dawki: „do podania”, „podano” (wraz z informacją, który rodzic i o której godzinie podał lek) oraz automatyczne wygaszenie leku po upływie zadeklarowanej liczby dni terapii. Pozwala to rodzicowi przejmującemu opiekę od razu ocenić, co należy jeszcze zrobić, a czego nie wolno powtórzyć.

## Access Control

- **Konta i gospodarstwa:** Użytkownik może zarejestrować własne konto i utworzyć gospodarstwo albo dołączyć do istniejącego gospodarstwa po zaakceptowaniu zaproszenia e-mailowego. Konto może należeć najwyżej do jednego gospodarstwa.
- **Role:** Założyciel gospodarstwa może zapraszać członków e-mailem. Członkowie mają równe uprawnienia do danych gospodarstwa (dodawanie, edycja, odhaczanie leków i aktywności dzieci), ale nie mogą zapraszać kolejnych osób.
- **Izolacja i ochrona:** Niezalogowany użytkownik nie ma dostępu do danych. Uwierzytelnienie samo w sobie nie daje dostępu do gospodarstwa — wymagane jest członkostwo. Dostęp do danych musi być ograniczony do gospodarstwa użytkownika i egzekwowany również po stronie bazy danych.

## Non-Goals

- **Brak śledzenia czasu oglądania TV i innych aktywności dzieci w MVP** — odłożone do kolejnej wersji (v2 / Secondary), aby w 3 tygodnie dowieźć krytyczny przepływ lekowy.
- **Brak harmonogramów interwałowych (co X godzin), leków doraźnych i automatycznych powiadomień push/SMS** — MVP ogranicza się do prostych pór dnia (rano / południe / wieczór) i sprawdzania statusu na żądanie.
- **Brak członkostwa jednego konta w wielu gospodarstwach oraz dodatkowych poziomów uprawnień dla opiekunów** — każde konto należy najwyżej do jednego gospodarstwa; członkowie mają równe uprawnienia do danych, a zapraszać może tylko założyciel.
- **Brak bazy leków, weryfikacji interakcji medycznych i porad zdrowotnych** — aplikacja służy wyłącznie do koordynacji między rodzicami i nie zastępuje lekarza ani farmaceuty.
- **Brak trybu offline-first z synchronizacją konfliktów oraz natywnych aplikacji mobilnych (iOS/Android)** — MVP działa jako aplikacja webowa przy założeniu dostępu do sieci.

## Open Questions

Brak blokujących pytań otwartych na etapie kształtowania.

## Quality cross-check

- **Status:** `accepted` (wszystkie 5 kontroli greenfield spełnione; brak luk).
  - Access Control: present
  - Business Logic: present
  - Project artifacts: present
  - Timeline-cost ack: present (`mvp_weeks: 3`, `hard_deadline: 2026-12-24`)
  - Non-Goals: present (5 pozycji)
  - Preserved behavior: n/a (greenfield)
