# SDS: PrzepisyBaza — katalog przepisów kulinarnych

## 1. Cel projektu
Serwis do przeglądania przepisów kulinarnych, zapisywania ulubionych i dodawania własnych komentarzy/ocen do przepisów. Ćwiczy: listy i wyszukiwanie, API routes, stany ładowania/błędu, formularze z Server Actions, bazę danych, logowanie.

## 2. Zakres funkcjonalny (MVP)
1. Lista przepisów (`/przepisy`) z wyszukiwarką po nazwie/składniku (`useState`).
2. Szczegóły przepisu (`/przepisy/[id]`) — składniki, kroki przygotowania, średnia ocena, lista komentarzy.
3. Formularz dodania komentarza/oceny (`/przepisy/[id]/komentarz`).
4. Stany ładowania/błędu/404.
5. Dane trwałe w bazie (przepisy, komentarze).
6. Logowanie użytkownika (autor komentarza).

## 3. Model danych (propozycja — Prisma)
```prisma
model Uzytkownik {
  id          Int          @id @default(autoincrement())
  email       String       @unique
  haslo       String
  komentarze  Komentarz[]
}

model Przepis {
  id          Int          @id @default(autoincrement())
  nazwa       String
  skladniki   String       // np. lista oddzielona przecinkami
  kroki       String
  kategoria   String
  komentarze  Komentarz[]
}

model Komentarz {
  id            Int        @id @default(autoincrement())
  tresc         String
  ocena         Int        // 1-5
  przepisId     Int
  przepis       Przepis    @relation(fields: [przepisId], references: [id])
  uzytkownikId  Int
  uzytkownik    Uzytkownik @relation(fields: [uzytkownikId], references: [id])
  utworzono     DateTime   @default(now())
}
```

## 4. Struktura tras (routing)
| Trasa | Typ | Opis |
|---|---|---|
| `/przepisy` | page | Lista przepisów + wyszukiwarka |
| `/przepisy/[id]` | page | Szczegóły przepisu, lista komentarzy |
| `/przepisy/[id]/loading` | loading | Stan ładowania |
| `/przepisy/[id]/error` | error | Obsługa błędu |
| `/przepisy/[id]/not-found` | not-found | Przepis nie istnieje |
| `/przepisy/[id]/komentarz` | page | Formularz dodania komentarza/oceny |
| `/api/przepisy` | route (GET) | Zwraca listę przepisów w JSON |

## 5. Podział ról w zespole (3-4 osoby)

### Osoba A — lista i wyszukiwarka (instrukcje 04, 05, 07)
- `app/przepisy/page.js` — lista (Tailwind, karty z nazwą i kategorią) + pole wyszukiwania filtrujące po nazwie/składniku.
- Dane testowe jako tablica statyczna do czasu podłączenia API.
- Kryterium ukończenia: wpisanie frazy natychmiast filtruje widoczne przepisy po stronie klienta.

### Osoba B — szczegóły przepisu i API (instrukcje 08, 09)
- `app/api/przepisy/route.js` (mock → baza, koordynacja z D).
- `app/przepisy/[id]/page.js` — składniki, kroki, średnia ocena; `loading.js`, `error.js`, `not-found.js`.
- Kryterium ukończenia: szczegóły przepisu poprawnie obsługują brak danych i błędy.

### Osoba C — formularz komentarza (instrukcja 10)
- `app/przepisy/[id]/komentarz/page.js` + `actions.js` — Server Action zapisująca komentarz i ocenę (mock → baza, koordynacja z D).
- Kryterium ukończenia: po dodaniu komentarza pojawia się on na liście pod przepisem, a średnia ocena się aktualizuje.

### Osoba D — baza danych i logowanie (instrukcje 11, 12)
- Konfiguracja Prisma + baza, model z sekcji 3.
- Podłączenie API (B) i Server Action (C) do bazy.
- Logowanie użytkownika, przypisanie komentarzy do autora.
- Kryterium ukończenia: komentarze są trwałe i widoczne z poprawnym autorem po odświeżeniu strony.

> **Zespół 5-osobowy:** rozbijcie tę rolę na dwie — **D (instrukcja 11)**: tylko konfiguracja Prisma, baza i zapytania; **E (instrukcja 12)**: tylko logowanie i przypisanie autora komentarza. Patrz `00-Wstep.md`, sekcja "Zespół 5-osobowy — rola E".

## 6. Kryteria akceptacji całości
- [ ] Lista przepisów z działającą wyszukiwarką.
- [ ] Szczegóły przepisu pokazują realne dane z bazy (składniki, kroki, średnia ocena).
- [ ] Dodanie komentarza/oceny zapisuje się trwale i wpływa na średnią.
- [ ] Nieistniejący przepis pokazuje stronę 404.
- [ ] Każdy członek zespołu potrafi wytłumaczyć swoją część kodu.

## 7. Poza zakresem (nie wymagane w MVP)
- Zdjęcia dań (wystarczy sam tekst lub placeholder).
- Lista zakupów generowana ze składników.
- Kategoryzacja dietetyczna (wege, bezglutenowe itp.) — można dodać jako rozszerzenie.
