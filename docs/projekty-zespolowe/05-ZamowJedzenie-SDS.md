# SDS: ZamówJedzenie — mini food-delivery

## 1. Cel projektu
Aplikacja do przeglądania menu restauracji, zarządzania koszykiem i składania zamówień. Ćwiczy: Context API (koszyk), API routes, stany ładowania/błędu, formularze z Server Actions, bazę danych, logowanie.

## 2. Zakres funkcjonalny (MVP)
1. Menu dań (`/menu`) z możliwością dodania do koszyka (Context).
2. Widok koszyka (`/koszyk`) — lista dodanych dań, suma, usuwanie pozycji.
3. Złożenie zamówienia (Server Action) — zapis do bazy.
4. Podgląd statusu zamówienia (`/zamowienia/[id]`).
5. Stany ładowania/błędu/404.
6. Dane trwałe w bazie (dania, zamówienia).
7. Logowanie klienta.

## 3. Model danych (propozycja — Prisma)
```prisma
model Klient {
  id          Int          @id @default(autoincrement())
  email       String       @unique
  haslo       String
  zamowienia  Zamowienie[]
}

model Danie {
  id      Int     @id @default(autoincrement())
  nazwa   String
  cena    Float
  opis    String
  pozycje PozycjaZamowienia[]
}

model Zamowienie {
  id         Int                 @id @default(autoincrement())
  status     String              @default("nowe") // nowe, w przygotowaniu, dostarczone
  klientId   Int
  klient     Klient              @relation(fields: [klientId], references: [id])
  pozycje    PozycjaZamowienia[]
  utworzono  DateTime            @default(now())
}

model PozycjaZamowienia {
  id            Int        @id @default(autoincrement())
  ilosc         Int
  daniaId       Int
  danie         Danie      @relation(fields: [daniaId], references: [id])
  zamowienieId  Int
  zamowienie    Zamowienie @relation(fields: [zamowienieId], references: [id])
}
```

## 4. Struktura tras (routing)
| Trasa | Typ | Opis |
|---|---|---|
| `/menu` | page | Lista dań + dodawanie do koszyka |
| `/koszyk` | page | Podgląd koszyka + złożenie zamówienia |
| `/zamowienia/[id]` | page | Status zamówienia |
| `/zamowienia/[id]/loading` | loading | Stan ładowania |
| `/zamowienia/[id]/error` | error | Obsługa błędu |
| `/zamowienia/[id]/not-found` | not-found | Zamówienie nie istnieje |
| `/api/dania` | route (GET) | Zwraca listę dań w JSON |

## 5. Podział ról w zespole (3-4 osoby)

### Osoba A — menu i koszyk (Context) (instrukcje 04, 06, 07)
- `app/menu/page.js` — lista dań (Tailwind), przycisk "Dodaj do koszyka".
- `CartProvider` (Context) — przechowuje pozycje koszyka, dostępny w całej aplikacji.
- `app/koszyk/page.js` — lista pozycji, suma, usuwanie.
- Kryterium ukończenia: koszyk aktualizuje się natychmiast po dodaniu dania, suma liczona poprawnie.

### Osoba B — status zamówienia i API (instrukcje 08, 09)
- `app/api/dania/route.js` (mock → baza, koordynacja z D).
- `app/zamowienia/[id]/page.js`, `loading.js`, `error.js`, `not-found.js`.
- Kryterium ukończenia: status zamówienia pobierany z API, poprawna obsługa błędnego ID.

### Osoba C — składanie zamówienia (instrukcja 10)
- `actions.js` w `app/koszyk/` — Server Action przyjmująca zawartość koszyka i zapisująca zamówienie (mock → baza, koordynacja z D).
- Po złożeniu — przekierowanie do `/zamowienia/[id]`.
- Kryterium ukończenia: złożenie zamówienia czyści koszyk i przenosi na stronę statusu.

### Osoba D — baza danych i logowanie (instrukcje 11, 12)
- Konfiguracja Prisma + baza, model z sekcji 3.
- Podłączenie API (B) i Server Action (C) do bazy.
- Logowanie klienta, przypisanie zamówień do klienta.
- Kryterium ukończenia: zamówienia są trwałe i przypisane do właściwego klienta.

> **Zespół 5-osobowy:** rozbijcie tę rolę na dwie — **D (instrukcja 11)**: tylko konfiguracja Prisma, baza i zapytania; **E (instrukcja 12)**: tylko logowanie klienta i przypisanie zamówień. Patrz `00-Wstep.md`, sekcja "Zespół 5-osobowy — rola E".

## 6. Kryteria akceptacji całości
- [ ] Menu i koszyk działają płynnie (Context).
- [ ] Złożenie zamówienia zapisuje dane trwale.
- [ ] Status zamówienia wyświetla się poprawnie.
- [ ] Nieistniejące zamówienie pokazuje 404.
- [ ] Każdy członek zespołu potrafi wytłumaczyć swoją część kodu.

## 7. Poza zakresem (nie wymagane w MVP)
- Płatności online (wystarczy symulacja "zamówienie złożone").
- Śledzenie kuriera na mapie.
- Panel administracyjny restauracji.
