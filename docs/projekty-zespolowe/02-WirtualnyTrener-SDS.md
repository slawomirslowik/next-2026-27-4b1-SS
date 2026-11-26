# SDS: Wirtualny Trener — planer treningów

## 1. Cel projektu
Aplikacja do planowania i śledzenia treningów: katalog ćwiczeń, plan tygodniowy, zapisywanie wykonanych treningów. Ćwiczy: listy i filtrowanie, API routes, stany ładowania/błędu, formularze z Server Actions, bazę danych i prostą autoryzację.

## 2. Zakres funkcjonalny (MVP)
1. Lista ćwiczeń (`/cwiczenia`) z filtrowaniem po grupie mięśniowej (klient, `useState`).
2. Widok planu tygodniowego (`/plan`) — 7 dni, przypisane ćwiczenia.
3. Formularz "Zaloguj trening" (`/trening/nowy`) — wybór ćwiczenia, liczba serii/powtórzeń, data.
4. Historia wykonanych treningów przypisana do zalogowanego użytkownika.
5. Stany ładowania/błędu/404 dla widoków opartych na danych z API.
6. Dane trwałe w bazie (ćwiczenia, plany, wpisy treningowe).
7. Logowanie użytkownika (prosty login/hasło lub magic-link — do ustalenia z zespołem).

## 3. Model danych (propozycja — Prisma)
```prisma
model Uzytkownik {
  id        Int       @id @default(autoincrement())
  email     String    @unique
  haslo     String
  treningi  Trening[]
}

model Cwiczenie {
  id          Int      @id @default(autoincrement())
  nazwa       String
  grupaMiesni String
  opis        String
  wpisy       Wpis[]
}

model Trening {
  id            Int      @id @default(autoincrement())
  data          DateTime
  uzytkownikId  Int
  uzytkownik    Uzytkownik @relation(fields: [uzytkownikId], references: [id])
  wpisy         Wpis[]
}

model Wpis {
  id           Int        @id @default(autoincrement())
  serie        Int
  powtorzenia  Int
  cwiczenieId  Int
  cwiczenie    Cwiczenie  @relation(fields: [cwiczenieId], references: [id])
  treningId    Int
  trening      Trening    @relation(fields: [treningId], references: [id])
}
```

## 4. Struktura tras (routing)
| Trasa | Typ | Opis |
|---|---|---|
| `/cwiczenia` | page | Lista ćwiczeń z filtrowaniem |
| `/plan` | page | Widok tygodnia |
| `/plan/loading` | loading | Stan ładowania planu |
| `/trening/nowy` | page | Formularz zalogowania treningu |
| `/trening/historia` | page | Lista odbytych treningów |
| `/api/cwiczenia` | route (GET) | Zwraca listę ćwiczeń w JSON |

## 5. Podział ról w zespole (3-4 osoby)

### Osoba A — UI ćwiczeń i filtrowanie (instrukcje 04, 05, 07)
- `app/cwiczenia/page.js` — lista ćwiczeń (karty Tailwind) + pole filtra grupy mięśniowej (`useState`).
- Dane testowe jako tablica statyczna do czasu podłączenia API.
- Kryterium ukończenia: filtrowanie działa płynnie po stronie klienta, UI responsywne.

### Osoba B — plan tygodniowy i API (instrukcje 08, 09)
- `app/api/cwiczenia/route.js` — zwraca listę ćwiczeń (mock → docelowo baza, koordynacja z D).
- `app/plan/page.js` — siatka 7 dni z przypisanymi ćwiczeniami.
- `app/plan/loading.js`, `error.js`.
- Kryterium ukończenia: plan renderuje się poprawnie, widać stan ładowania przy sztucznym opóźnieniu.

### Osoba C — formularz logowania treningu (instrukcja 10)
- `app/trening/nowy/page.js` + `actions.js` — Server Action zapisująca trening (mock → baza, koordynacja z D).
- `app/trening/historia/page.js` — lista zapisanych treningów.
- Kryterium ukończenia: po zapisaniu trening pojawia się w historii.

### Osoba D — baza danych i logowanie użytkownika (instrukcje 11, 12)
- Konfiguracja Prisma + baza, implementacja modelu z sekcji 3.
- Podłączenie zapytań w API (B) i Server Action (C) do bazy.
- Prosty system logowania (rejestracja/login, sesja użytkownika).
- Kryterium ukończenia: dane treningowe są przypisane do konkretnego zalogowanego użytkownika i przeżywają restart serwera.

> **Zespół 5-osobowy:** rozbijcie tę rolę na dwie — **D (instrukcja 11)**: tylko konfiguracja Prisma, baza i zapytania; **E (instrukcja 12)**: tylko logowanie/rejestracja i sesja użytkownika. Patrz `00-Wstep.md`, sekcja "Zespół 5-osobowy — rola E".

## 6. Kryteria akceptacji całości
- [ ] Lista ćwiczeń z działającym filtrem.
- [ ] Plan tygodniowy pokazuje przypisane ćwiczenia.
- [ ] Zalogowanie treningu zapisuje dane trwale w bazie.
- [ ] Historia treningów pokazuje tylko treningi zalogowanego użytkownika.
- [ ] Każdy członek zespołu potrafi wytłumaczyć swoją część kodu.

## 7. Poza zakresem (nie wymagane w MVP)
- Wykresy postępów / statystyki.
- Edycja istniejącego planu treningowego.
- Integracja z urządzeniami fitness (np. API smartwatchy).
