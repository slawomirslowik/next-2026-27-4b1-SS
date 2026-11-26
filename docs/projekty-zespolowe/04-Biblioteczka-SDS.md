# SDS: Biblioteczka — wypożyczalnia książek

## 1. Cel projektu
Aplikacja do przeglądania katalogu książek, rezerwacji egzemplarzy i śledzenia historii wypożyczeń. Ćwiczy: wyszukiwanie/filtrowanie, API routes, stany ładowania/błędu, formularze z Server Actions, bazę danych, logowanie.

## 2. Zakres funkcjonalny (MVP)
1. Lista książek (`/ksiazki`) z wyszukiwarką po tytule/autorze (`useState`).
2. Szczegóły książki (`/ksiazki/[id]`) — opis, status dostępności.
3. Formularz rezerwacji (`/ksiazki/[id]/rezerwuj`).
4. Historia wypożyczeń zalogowanego użytkownika.
5. Stany ładowania/błędu/404.
6. Dane trwałe w bazie (książki, rezerwacje).
7. Logowanie użytkownika.

## 3. Model danych (propozycja — Prisma)
```prisma
model Uzytkownik {
  id          Int          @id @default(autoincrement())
  email       String       @unique
  haslo       String
  rezerwacje  Rezerwacja[]
}

model Ksiazka {
  id          Int          @id @default(autoincrement())
  tytul       String
  autor       String
  dostepna    Boolean      @default(true)
  rezerwacje  Rezerwacja[]
}

model Rezerwacja {
  id            Int        @id @default(autoincrement())
  data          DateTime   @default(now())
  ksiazkaId     Int
  ksiazka       Ksiazka    @relation(fields: [ksiazkaId], references: [id])
  uzytkownikId  Int
  uzytkownik    Uzytkownik @relation(fields: [uzytkownikId], references: [id])
}
```

## 4. Struktura tras (routing)
| Trasa | Typ | Opis |
|---|---|---|
| `/ksiazki` | page | Lista + wyszukiwarka |
| `/ksiazki/[id]` | page | Szczegóły książki |
| `/ksiazki/[id]/loading` | loading | Stan ładowania |
| `/ksiazki/[id]/error` | error | Obsługa błędu |
| `/ksiazki/[id]/not-found` | not-found | Książka nie istnieje |
| `/ksiazki/[id]/rezerwuj` | page | Formularz rezerwacji |
| `/api/ksiazki` | route (GET) | Zwraca listę książek w JSON |

## 5. Podział ról w zespole (3-4 osoby)

### Osoba A — lista i wyszukiwarka (instrukcje 04, 05, 07)
- `app/ksiazki/page.js` — lista (Tailwind) + pole wyszukiwania filtrujące po tytule/autorze.
- Dane testowe jako tablica statyczna do czasu podłączenia API.
- Kryterium ukończenia: wpisanie frazy natychmiast filtruje widoczne książki.

### Osoba B — szczegóły i API (instrukcje 08, 09)
- `app/api/ksiazki/route.js` (mock → baza, koordynacja z D).
- `app/ksiazki/[id]/page.js`, `loading.js`, `error.js`, `not-found.js`.
- Kryterium ukończenia: status dostępności widoczny na stronie szczegółów, poprawna obsługa brakującego ID.

### Osoba C — formularz rezerwacji (instrukcja 10)
- `app/ksiazki/[id]/rezerwuj/page.js` + `actions.js` — Server Action (mock → baza, koordynacja z D).
- Kryterium ukończenia: po rezerwacji status książki zmienia się na "niedostępna".

### Osoba D — baza danych i logowanie (instrukcje 11, 12)
- Konfiguracja Prisma + baza, model z sekcji 3.
- Podłączenie API (B) i Server Action (C) do bazy.
- Logowanie użytkownika, historia rezerwacji przypisana do użytkownika.
- Kryterium ukończenia: rezerwacje są trwałe i widoczne tylko dla właściwego użytkownika.

> **Zespół 5-osobowy:** rozbijcie tę rolę na dwie — **D (instrukcja 11)**: tylko konfiguracja Prisma, baza i zapytania; **E (instrukcja 12)**: tylko logowanie i historia rezerwacji użytkownika. Patrz `00-Wstep.md`, sekcja "Zespół 5-osobowy — rola E".

## 6. Kryteria akceptacji całości
- [ ] Lista książek z działającą wyszukiwarką.
- [ ] Szczegóły pokazują aktualny status dostępności.
- [ ] Rezerwacja zapisuje się trwale i zmienia status książki.
- [ ] Nieistniejąca książka pokazuje 404.
- [ ] Każdy członek zespołu potrafi wytłumaczyć swoją część kodu.

## 7. Poza zakresem (nie wymagane w MVP)
- Automatyczne przypomnienia o zwrocie (e-mail/SMS).
- System kar za przetrzymanie książki.
- Skanowanie kodów kreskowych.
