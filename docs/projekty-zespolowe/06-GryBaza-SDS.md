# SDS: GryBaza — katalog gier z rankingiem

## 1. Cel projektu
Serwis do przeglądania katalogu gier, oceniania ich i tworzenia osobistej listy "do zagrania". Ćwiczy: filtrowanie, API routes, stany ładowania/błędu, formularze z Server Actions, bazę danych, logowanie.

## 2. Zakres funkcjonalny (MVP)
1. Grid gier (`/gry`) z filtrowaniem po kategorii (`useState`).
2. Szczegóły gry (`/gry/[id]`) — opis, średnia ocena, lista ocen.
3. Formularz wystawienia oceny (`/gry/[id]/ocen`).
4. Stany ładowania/błędu/404.
5. Dane trwałe w bazie (gry, oceny).
6. Logowanie użytkownika (każdy może ocenić grę raz).

## 3. Model danych (propozycja — Prisma)
```prisma
model Uzytkownik {
  id      Int     @id @default(autoincrement())
  email   String  @unique
  haslo   String
  oceny   Ocena[]
}

model Gra {
  id        Int     @id @default(autoincrement())
  tytul     String
  kategoria String
  opis      String
  oceny     Ocena[]
}

model Ocena {
  id            Int        @id @default(autoincrement())
  wartosc       Int        // 1-5
  graId         Int
  gra           Gra        @relation(fields: [graId], references: [id])
  uzytkownikId  Int
  uzytkownik    Uzytkownik @relation(fields: [uzytkownikId], references: [id])

  @@unique([graId, uzytkownikId]) // jeden użytkownik = jedna ocena na grę
}
```

## 4. Struktura tras (routing)
| Trasa | Typ | Opis |
|---|---|---|
| `/gry` | page | Grid gier + filtrowanie po kategorii |
| `/gry/[id]` | page | Szczegóły gry, lista ocen |
| `/gry/[id]/loading` | loading | Stan ładowania |
| `/gry/[id]/error` | error | Obsługa błędu |
| `/gry/[id]/not-found` | not-found | Gra nie istnieje |
| `/gry/[id]/ocen` | page | Formularz wystawienia oceny |
| `/api/gry` | route (GET) | Zwraca listę gier w JSON |

## 5. Podział ról w zespole (3-4 osoby)

### Osoba A — grid gier i filtrowanie (instrukcje 04, 07)
- `app/gry/page.js` — grid (Tailwind) + filtr kategorii.
- Dane testowe jako tablica statyczna do czasu podłączenia API.
- Kryterium ukończenia: filtrowanie po kategorii działa płynnie po stronie klienta.

### Osoba B — szczegóły gry i API (instrukcje 08, 09)
- `app/api/gry/route.js` (mock → baza, koordynacja z D).
- `app/gry/[id]/page.js`, `loading.js`, `error.js`, `not-found.js`.
- Kryterium ukończenia: średnia ocena i lista ocen wyświetlają się poprawnie.

### Osoba C — formularz oceny (instrukcja 10)
- `app/gry/[id]/ocen/page.js` + `actions.js` — Server Action (mock → baza, koordynacja z D).
- Kryterium ukończenia: po wystawieniu oceny średnia na stronie gry się aktualizuje.

### Osoba D — baza danych i logowanie (instrukcje 11, 12)
- Konfiguracja Prisma + baza, model z sekcji 3.
- Podłączenie API (B) i Server Action (C) do bazy.
- Logowanie użytkownika, wymuszenie unikalności oceny (jeden użytkownik = jedna ocena na grę).
- Kryterium ukończenia: próba ponownego ocenienia tej samej gry przez tego samego użytkownika nadpisuje poprzednią ocenę (lub jest blokowana z komunikatem).

> **Zespół 5-osobowy:** rozbijcie tę rolę na dwie — **D (instrukcja 11)**: tylko konfiguracja Prisma, baza i zapytania; **E (instrukcja 12)**: tylko logowanie i wymuszenie unikalności oceny. Patrz `00-Wstep.md`, sekcja "Zespół 5-osobowy — rola E".

## 6. Kryteria akceptacji całości
- [ ] Grid gier z działającym filtrem kategorii.
- [ ] Szczegóły gry pokazują realną średnią ocen z bazy.
- [ ] Wystawienie oceny działa i wpływa na średnią.
- [ ] Nieistniejąca gra pokazuje 404.
- [ ] Każdy członek zespołu potrafi wytłumaczyć swoją część kodu.

## 7. Poza zakresem (nie wymagane w MVP)
- Recenzje tekstowe (tylko ocena liczbowa w MVP, tekst jako rozszerzenie dla chętnych).
- Integracja z zewnętrznym API gier (np. RAWG, Steam).
- Ranking globalny "Top 10" (można dodać jako rozszerzenie).
