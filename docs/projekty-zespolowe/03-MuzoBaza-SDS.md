# SDS: MuzoBaza — katalog playlist i utworów

## 1. Cel projektu
Serwis do przeglądania gatunków muzycznych, tworzenia playlist i dodawania do nich utworów. Ćwiczy: Context API (ulubione), API routes, stany ładowania/błędu, formularze z Server Actions, bazę danych, logowanie.

## 2. Zakres funkcjonalny (MVP)
1. Lista gatunków muzycznych (`/gatunki`).
2. Lista playlist (`/playlisty`) + oznaczanie ulubionych (Context API, zapisane w pamięci sesji).
3. Szczegóły playlisty (`/playlisty/[id]`) z listą utworów.
4. Formularz dodawania utworu do playlisty (`/playlisty/[id]/dodaj`).
5. Stany ładowania/błędu/404 dla widoków opartych na danych z API.
6. Dane trwałe w bazie (utwory, playlisty).
7. Logowanie użytkownika — właściciel playlisty.

## 3. Model danych (propozycja — Prisma)
```prisma
model Uzytkownik {
  id         Int         @id @default(autoincrement())
  email      String      @unique
  haslo      String
  playlisty  Playlista[]
}

model Playlista {
  id           Int        @id @default(autoincrement())
  nazwa        String
  wlascicielId Int
  wlasciciel   Uzytkownik @relation(fields: [wlascicielId], references: [id])
  utwory       Utwor[]
}

model Utwor {
  id          Int        @id @default(autoincrement())
  tytul       String
  wykonawca   String
  gatunek     String
  playlistaId Int
  playlista   Playlista  @relation(fields: [playlistaId], references: [id])
}
```

## 4. Struktura tras (routing)
| Trasa | Typ | Opis |
|---|---|---|
| `/gatunki` | page | Lista gatunków muzycznych |
| `/playlisty` | page | Lista playlist + ulubione (Context) |
| `/playlisty/[id]` | page | Szczegóły playlisty, lista utworów |
| `/playlisty/[id]/loading` | loading | Stan ładowania |
| `/playlisty/[id]/error` | error | Obsługa błędu |
| `/playlisty/[id]/not-found` | not-found | Playlista nie istnieje |
| `/playlisty/[id]/dodaj` | page | Formularz dodania utworu |
| `/api/utwory` | route (GET) | Zwraca listę utworów w JSON |

## 5. Podział ról w zespole (3-4 osoby)

### Osoba A — UI gatunków i playlist + Context ulubionych (instrukcje 04, 06, 07)
- `app/gatunki/page.js`, `app/playlisty/page.js` — listy (Tailwind).
- `FavoritesProvider` (Context) — oznaczanie/odznaczanie ulubionych playlist.
- Kryterium ukończenia: oznaczenie ulubionej playlisty utrzymuje się przy nawigacji między stronami (stan w Context).

### Osoba B — szczegóły playlisty i API (instrukcje 08, 09)
- `app/api/utwory/route.js` (mock → baza, koordynacja z D).
- `app/playlisty/[id]/page.js`, `loading.js`, `error.js`, `not-found.js`.
- Kryterium ukończenia: szczegóły playlisty poprawnie obsługują brak danych i błędy.

### Osoba C — formularz dodawania utworu (instrukcja 10)
- `app/playlisty/[id]/dodaj/page.js` + `actions.js` — Server Action (mock → baza, koordynacja z D).
- Kryterium ukończenia: dodany utwór pojawia się na liście playlisty bez przeładowania całej strony (rewalidacja).

### Osoba D — baza danych i logowanie (instrukcje 11, 12)
- Konfiguracja Prisma + baza, model z sekcji 3.
- Podłączenie API (B) i Server Action (C) do bazy.
- Logowanie użytkownika, przypisanie playlist do właściciela.
- Kryterium ukończenia: tylko zalogowany właściciel może dodawać utwory do swojej playlisty.

> **Zespół 5-osobowy:** rozbijcie tę rolę na dwie — **D (instrukcja 11)**: tylko konfiguracja Prisma, baza i zapytania; **E (instrukcja 12)**: tylko logowanie i przypisanie właściciela playlisty. Patrz `00-Wstep.md`, sekcja "Zespół 5-osobowy — rola E".

## 6. Kryteria akceptacji całości
- [ ] Lista gatunków i playlist wyświetla się poprawnie.
- [ ] Oznaczanie ulubionych działa i utrzymuje stan w obrębie sesji.
- [ ] Dodanie utworu zapisuje się trwale w bazie.
- [ ] Nieistniejąca playlista pokazuje 404.
- [ ] Każdy członek zespołu potrafi wytłumaczyć swoją część kodu.

## 7. Poza zakresem (nie wymagane w MVP)
- Odtwarzanie prawdziwego dźwięku.
- Udostępnianie playlist innym użytkownikom.
- Import utworów ze Spotify/YouTube API.
