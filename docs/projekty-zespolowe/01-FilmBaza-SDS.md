# SDS: FilmBaza — katalog filmów z recenzjami

## 1. Cel projektu
Aplikacja webowa pozwalająca przeglądać katalog filmów, wyświetlać szczegóły filmu oraz dodawać do niego recenzje. Projekt ćwiczy: listy/grid danych, dynamiczne trasy, API routes, stany ładowania/błędu, formularze z Server Actions, integrację z bazą danych i prostą autoryzację.

## 2. Zakres funkcjonalny (MVP)
1. Lista filmów na stronie głównej (`/filmy`) — tytuł, plakat (placeholder), rok, gatunek.
2. Strona szczegółów filmu (`/filmy/[id]`) — opis, ocena średnia, lista recenzji.
3. Formularz dodawania recenzji (`/filmy/[id]/recenzja`) — imię recenzenta, treść, ocena 1-5.
4. Obsługa stanu ładowania i błędu przy pobieraniu danych filmu.
5. Strona 404, gdy film o danym ID nie istnieje.
6. Dane filmów i recenzji trwale zapisane w bazie danych.
7. Prosta identyfikacja recenzenta (imię zapisywane w cookie/localStorage — bez pełnego logowania hasłem, chyba że zespół chce rozszerzyć zakres).

## 3. Model danych (propozycja — Prisma)
```prisma
model Film {
  id        Int        @id @default(autoincrement())
  tytul     String
  rok       Int
  gatunek   String
  opis      String
  recenzje  Recenzja[]
}

model Recenzja {
  id         Int      @id @default(autoincrement())
  autor      String
  tresc      String
  ocena      Int      // 1-5
  filmId     Int
  film       Film     @relation(fields: [filmId], references: [id])
  utworzono  DateTime @default(now())
}
```

## 4. Struktura tras (routing)
| Trasa | Typ | Opis |
|---|---|---|
| `/filmy` | page | Lista wszystkich filmów |
| `/filmy/[id]` | page | Szczegóły filmu + lista recenzji |
| `/filmy/[id]/loading` | loading | Stan ładowania szczegółów |
| `/filmy/[id]/error` | error | Obsługa błędu pobierania |
| `/filmy/[id]/not-found` | not-found | Film nie istnieje |
| `/filmy/[id]/recenzja` | page | Formularz dodania recenzji |
| `/api/filmy` | route (GET) | Zwraca listę filmów w JSON |

## 5. Podział ról w zespole (3-4 osoby)

### Osoba A — UI listy i szczegółów (instrukcje 04, 07)
- `app/filmy/page.js` — grid kart filmów (Tailwind), dane tymczasowo z tablicy statycznej do czasu podłączenia API.
- `app/filmy/[id]/page.js` — layout strony szczegółów (statyczny szkielet, potem podłączony do danych z API).
- Kryterium ukończenia: lista i szczegóły wyglądają poprawnie na danych testowych, responsywne (mobile/desktop).

### Osoba B — API i stany ładowania/błędu (instrukcje 08, 09)
- `app/api/filmy/route.js` — zwraca listę filmów (na początku z mockowych danych, docelowo z bazy — koordynacja z osobą D).
- `app/filmy/[id]/loading.js`, `error.js`, `not-found.js`.
- Kryterium ukończenia: przy sztucznym opóźnieniu (`setTimeout`) widać stan ładowania; przy błędnym ID — strona 404; przy wymuszonym błędzie — error boundary.

### Osoba C — formularz recenzji (instrukcja 10)
- `app/filmy/[id]/recenzja/page.js` — formularz (imię, treść, ocena).
- `actions.js` — Server Action zapisująca recenzję (na początku `console.log`, docelowo zapis do bazy — koordynacja z osobą D).
- Kryterium ukończenia: po wysłaniu formularza użytkownik widzi potwierdzenie i zostaje przekierowany do `/filmy/[id]`.

### Osoba D — baza danych i identyfikacja recenzenta (instrukcje 11, 12)
- Konfiguracja Prisma + baza (Neon/Supabase), implementacja modelu z sekcji 3.
- Podłączenie zapytań w `route.js` (osoba B) i `actions.js` (osoba C) do prawdziwej bazy.
- Prosta identyfikacja recenzenta — zapis imienia w cookie przy pierwszej wizycie, odczyt przy kolejnych.
- Kryterium ukończenia: dane przeżywają restart serwera (są w bazie, nie w pamięci).

> **Zespół 5-osobowy:** rozbijcie tę rolę na dwie — **D (instrukcja 11)**: tylko konfiguracja Prisma, baza i zapytania; **E (instrukcja 12)**: tylko identyfikacja recenzenta (cookie/sesja). Patrz `00-Wstep.md`, sekcja "Zespół 5-osobowy — rola E".

## 6. Kryteria akceptacji całości
- [ ] Lista filmów ładuje się bez błędów.
- [ ] Szczegóły filmu pokazują realne dane z bazy.
- [ ] Dodanie recenzji faktycznie zapisuje się i jest widoczne po odświeżeniu strony.
- [ ] Nieistniejący film pokazuje stronę 404.
- [ ] Każdy członek zespołu potrafi wytłumaczyć swoją część kodu.

## 7. Poza zakresem (nie wymagane w MVP)
- Prawdziwe logowanie z hasłem.
- Upload prawdziwych plakatów (wystarczy URL lub placeholder).
- Edycja/usuwanie recenzji.
