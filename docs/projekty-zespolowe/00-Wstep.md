# Projekty zespołowe — wprowadzenie

## 👋 Witajcie!

Gratulacje — ukończyliście samodzielnie instrukcje 01-10 i opanowaliście podstawy Next.js (komponenty, stan, hooki, stylowanie, API, formularze). Czas na coś ambitniejszego: **prawdziwy projekt zespołowy**, w którym każdy z Was odpowiada za konkretny, realny fragment aplikacji — dokładnie tak, jak wygląda to w pracy programisty.

### Na czym polega zadanie

1. **Dobierzcie się w zespoły** 3-5 osobowe (patrz zasady niżej — najlepiej 4 osoby, 5 też jest w porządku).
2. **Wybierzcie jeden projekt** z listy 6 propozycji poniżej (każdy ma gotową specyfikację SDS).
3. **Podzielcie się rolami A-D** (lub A-E przy 5 osobach) — każda rola odpowiada za inny, niezależny fragment aplikacji.
4. **Skonfigurujcie wspólne repozytorium na GitHubie** (instrukcja krok po kroku w dalszej części tego dokumentu).
5. **Zbudujcie działającą aplikację** zgodnie z zakresem MVP opisanym w specyfikacji — bez wychodzenia poza "Poza zakresem", żeby zdążyć na czas.

### Projekty do wyboru — skrócony opis

| Projekt | O co chodzi |
|---|---|
| 🎬 **FilmBaza** | Katalog filmów — przeglądacie listę, wchodzicie w szczegóły, dodajecie recenzje z oceną. |
| 🏋️ **Wirtualny Trener** | Planer treningów — katalog ćwiczeń, plan tygodniowy, logowanie wykonanych treningów. |
| 🎵 **MuzoBaza** | Katalog playlist i utworów — przeglądanie gatunków, playlisty, dodawanie utworów, ulubione. |
| 📚 **Biblioteczka** | Wypożyczalnia książek — katalog z wyszukiwarką, rezerwacja egzemplarza, status dostępności. |
| 🍔 **ZamówJedzenie** | Mini food-delivery — menu restauracji, koszyk, składanie zamówienia, status realizacji. |
| 🎮 **GryBaza** | Katalog gier z rankingiem — przeglądanie, filtrowanie po kategorii, wystawianie ocen. |
| 🍲 **PrzepisyBaza** | Katalog przepisów kulinarnych — wyszukiwarka, składniki i kroki, komentarze z ocenami. |

Każdy projekt ćwiczy dokładnie ten sam zakres umiejętności (instrukcje 04-12), więc wybierzcie temat, który najbardziej Was interesuje — to Wy będziecie w nim spędzać kolejne kilka godzin.

---

Ten katalog zawiera gotowe specyfikacje (SDS) prostych projektów do realizacji w zespołach 4-5 osobowych. Każdy projekt wykorzystuje zakres materiału z instrukcji 04-12 (komponenty/stan, hooki/Context, stylowanie, API routes, loading/error/not-found, formularze/Server Actions, integracja z bazą danych i autoryzacja).

## Jak wybrać projekt

Wybierzcie **jeden** projekt z listy poniżej. Wszystkie wykorzystują ten sam zakres materiału i strukturę pracy, ale różnią się nieco złożonością — zobaczcie tabelę niżej, żeby dobrać projekt do poziomu zespołu.

| # | Projekt | Plik SDS | Złożoność |
|---|---|---|---|
| 1 | 🎬 FilmBaza — katalog filmów z recenzjami | `01-FilmBaza-SDS.md` | Standardowa |
| 2 | 🏋️ Wirtualny Trener — planer treningów | `02-WirtualnyTrener-SDS.md` | Wyższa |
| 3 | 🎵 MuzoBaza — katalog playlist/utworów | `03-MuzoBaza-SDS.md` | Standardowa |
| 4 | 📚 Biblioteczka — wypożyczalnia książek | `04-Biblioteczka-SDS.md` | Niższa (najłatwiejszy) |
| 5 | 🍔 ZamówJedzenie — mini food-delivery | `05-ZamowJedzenie-SDS.md` | Wyższa |
| 6 | 🎮 GryBaza — katalog gier z rankingiem | `06-GryBaza-SDS.md` | Standardowa + |
| 7 | 🍲 PrzepisyBaza — katalog przepisów kulinarnych | `07-PrzepisyBaza-SDS.md` | Niższa |

**Dlaczego różnice w złożoności:**
- **Biblioteczka** jest najprostsza — model danych ma tylko pole logiczne (`dostepna: Boolean`), bez liczenia sum czy agregacji.
- **Wirtualny Trener** i **ZamówJedzenie** mają model danych z 4 tabelami (zamiast 3) i bardziej złożoną logikę po stronie klienta (Context z liczeniem sumy/ilości w koszyku, podwójne relacje w bazie) — polecane dla mocniejszych zespołów.
- **GryBaza** ma dodatkową złożoność w bazie danych (`@@unique` — ograniczenie "jedna ocena na użytkownika na grę" + logika nadpisywania oceny).
- **PrzepisyBaza** jest prosta — model danych ma tylko 3 tabele z pojedynczą relacją, podobnie jak FilmBaza, ale bez dodatkowych ograniczeń czy agregacji poza prostą średnią oceną.

## Jak czytać specyfikację (SDS)

Każdy plik SDS ma tę samą strukturę:
1. **Cel projektu** — jednym zdaniem, co robi aplikacja.
2. **Zakres funkcjonalny (MVP)** — lista konkretnych funkcji do zrobienia. Nic ponad to nie jest wymagane.
3. **Model danych** — gotowy schemat Prisma, który możecie skopiować i dostosować.
4. **Struktura tras** — tabela wszystkich stron/endpointów, które trzeba utworzyć.
5. **Podział ról (A-D)** — konkretne zadania przypisane do 4 osób, z odniesieniem do numeru instrukcji, w której się danej techniki uczyliście.
6. **Kryteria akceptacji** — checklist, po czym poznacie, że projekt jest gotowy.
7. **Poza zakresem** — rzeczy, których świadomie NIE robicie w tej wersji (żeby nie rozbudowywać projektu w nieskończoność).

## Workload między rolami (A-D) — nie są równe i to jest celowe

W każdym projekcie role A-D **nie mają identycznej ilości pracy** — to zamierzone, bo odzwierciedla realny rozkład trudności w typowym projekcie webowym:

| Rola | Workload | Dlaczego |
|---|---|---|
| **A** (UI list/stylowanie) | Najmniejszy | Głównie stylowanie i prosty stan klienta (`useState`), praca na gotowych, statycznych danych |
| **B** (szczegóły + API) | Średni | Podłączenie API, obsługa loading/error/not-found — kilka plików, ale każdy prosty |
| **C** (formularz + Server Action) | Średni | Formularz + logika zapisu, zależna od modelu danych przygotowanego przez D |
| **D** (baza danych + logowanie) | **Największy** | Dwa duże tematy naraz: konfiguracja i zapytania do bazy (instrukcja 11) **oraz** logowanie/autoryzacja (instrukcja 12), plus podłączenie swojej pracy do kodu napisanego przez B i C |

**Co z tym zrobić jako nauczyciel/zespół:**
- To nie błąd w specyfikacji — w prawdziwych projektach praca nad bazą danych i bezpieczeństwem zazwyczaj zajmuje więcej czasu niż UI. Zespoły powinny być tego świadome przy planowaniu czasu.
- **Osoba A kończy swoją część najszybciej** — naturalny kandydat do pomocy osobie D (np. przy UI logowania/rejestracji, które i tak trzeba gdzieś wyświetlić).
- Jeśli chcecie wyrównać obciążenie, możecie **podzielić rolę D na dwie osoby** (jedna robi tylko bazę danych, druga tylko logowanie) — wymaga to jednak zespołu 5-osobowego albo przesunięcia kogoś z roli A.
- Alternatywnie: rola D może zacząć pracę **wcześniej niż B i C** (bo nie jest zależna od ich kodu, tylko odwrotnie) — dzięki temu ma więcej czasu na swoją część, zanim inni będą gotowi do integracji.

## Zespół 5-osobowy — rola E

Jeśli zespół liczy 5 osób, **nie dokładajcie piątej osoby do ról A-C** (i tak są lekkie/średnie) — zamiast tego **rozbijcie rolę D na dwie osoby: D i E**. To jedyny podział, który faktycznie wyrównuje obciążenie całego zespołu, bo D było już wcześniej zidentyfikowane jako najcięższa rola.

| Rola | Zakres | Instrukcja |
|---|---|---|
| **D** (baza danych) | Konfiguracja Prisma, schemat bazy z sekcji "Model danych", napisanie zapytań (create/read/update), podłączenie ich do API (rola B) i Server Action (rola C) | 11 |
| **E** (logowanie/autoryzacja) | Formularz logowania/rejestracji, zapis sesji (cookie lub prosty mechanizm), przypisanie zalogowanego użytkownika do odpowiednich rekordów (np. "czyj to komentarz/zamówienie/rezerwacja") | 12 |

**Jak D i E ze sobą współpracują:**
- D przygotowuje model `Uzytkownik`/`Klient` w schemacie bazy (potrzebny też E).
- E może zacząć pisać UI logowania i logikę sesji **równolegle** z D — potrzebuje tylko wiedzieć, jak wygląda model użytkownika (ustalcie to na samym początku, w 10 minut).
- Pod koniec E podłącza swoją logikę sesji do zapytań D (np. "zapisz recenzję przypisaną do zalogowanego użytkownika").

**Efekt:** zamiast "D ma dwa razy więcej pracy niż każdy inny", każda z 5 ról ma zbliżony zakres — A nadal najlżejsza, ale B, C, D, E są już w miarę porównywalne.

## Zasady pracy zespołowej

1. **Podział na role jest sugestią, nie sztywną zasadą** — jeśli ktoś skończy szybciej, pomaga koledze/koleżance zamiast czekać bezczynnie.
2. **Pracujcie na mockowych danych na starcie.** Osoby A, B, C mogą zacząć od razu na przykładowych/statycznych danych lub prostych funkcjach (`console.log` zamiast zapisu do bazy). Podłączenie do prawdziwej bazy (osoba D) następuje jako ostatni krok integracji — dzięki temu nikt nie czeka bezczynnie na innych.
3. **Commitujcie często, małymi krokami.** Każda osoba pracuje głównie we własnych plikach/folderach, co minimalizuje konflikty w Git — ale mimo to commitujcie regularnie, żeby łatwiej było się dogadać, kto co zmienił.
4. **Jedna osoba = jeden branch (jeśli ogarniacie Git).** Jeśli czujecie się pewnie z Gitem, każdy member pracuje na osobnym branchu i robi Pull Request do `main`. Jeśli to zbyt dużo na raz — wystarczy praca bezpośrednio na `main`, ale z częstymi, małymi commitami i komunikacją, kto aktualnie edytuje który plik.
5. **Uproszczona autoryzacja jest w porządku.** Jeśli czasu jest mało, logowanie można sprowadzić do minimum (np. zapis imienia/nazwy użytkownika w cookie zamiast pełnego systemu haseł) — ważne, żeby działała reszta funkcjonalności z MVP.
6. **Trzymajcie się zakresu MVP.** Sekcja "Poza zakresem" w każdym SDS to świadoma decyzja, żeby dało się skończyć projekt w kilka godzin — dodatkowe funkcje tylko jeśli zostanie czas i wszystko z MVP już działa.

## Konfiguracja pracy zespołowej na GitHubie — krok po kroku

Jedna osoba z zespołu pełni rolę **team leadera** — to ona zakłada wspólne repozytorium i dodaje resztę zespołu jako kontrybutorów. Poniżej pełna instrukcja.

### Krok 1: Team leader zakłada repozytorium

1. Zaloguj się na [github.com](https://github.com).
2. Kliknij zielony przycisk **"New"** (lub ikonę **+** w prawym górnym rogu → **"New repository"**).
3. Wypełnij formularz:
   - **Repository name** — np. `filmbaza-4b` (nazwa projektu + oznaczenie klasy).
   - **Description** (opcjonalnie) — krótki opis projektu.
   - **Public** lub **Private** — oba działają, Private jest bardziej prywatne, ale wymaga dodania współpracowników ręcznie (co i tak robimy w kroku 2).
   - Zaznacz **"Add a README file"**.
   - **Add .gitignore** — wybierz szablon **Node**.
4. Kliknij **"Create repository"**.

### Krok 2: Team leader dodaje kontrybutorów

1. W repozytorium wejdź w zakładkę **"Settings"** (górne menu repo).
2. W menu po lewej stronie wybierz **"Collaborators"** (w sekcji "Access").
3. Kliknij **"Add people"**.
4. Wpisz nazwę użytkownika GitHub, login lub e-mail każdej osoby z zespołu i zatwierdź zaproszenie dla każdej z nich.
5. Każda zaproszona osoba dostanie e-mail/powiadomienie na GitHubie — musi kliknąć **"Accept invitation"**, zanim będzie mogła pushować zmiany.

> **Uwaga:** zbierzcie nazwy użytkowników GitHub wszystkich członków zespołu *przed* tym krokiem, żeby nie szukać tego w trakcie.

### Krok 3: Każdy członek zespołu klonuje repozytorium lokalnie

Każda osoba (łącznie z team leaderem) wykonuje to u siebie:

```bash
git clone https://github.com/NAZWA-ORGANIZACJI-LUB-USERA/filmbaza-4b.git
cd filmbaza-4b
npm install
```

(Link do sklonowania znajdziecie pod zielonym przyciskiem **"Code"** na stronie głównej repozytorium.)

### Krok 4: Ustalcie sposób pracy — branch czy main

Wybierzcie jedną z dwóch opcji jako zespół:

**Opcja prostsza (polecana na start): praca bezpośrednio na `main`**
```bash
git pull          # zawsze przed rozpoczęciem pracy, żeby mieć najnowszą wersję
# ...wprowadźcie zmiany w swoich plikach...
git add .
git commit -m "Krótki opis zmiany"
git push
```
Zasada: pracujcie **tylko** we własnych plikach/folderach (zgodnie z przypisaną rolą z SDS) i commitujcie/pushujcie często, małymi krokami — to minimalizuje konflikty.

**Opcja zaawansowana: osobny branch dla każdej osoby**
```bash
git checkout -b imie-rola      # np. "anna-formularz"
# ...wprowadźcie zmiany...
git add .
git commit -m "Krótki opis zmiany"
git push -u origin imie-rola
```
Następnie na GitHub.com otwórzcie **Pull Request** (przycisk "Compare & pull request" pojawi się po pushu), a ktoś z zespołu go zaakceptuje i scali (**"Merge pull request"**) do `main`.

### Krok 5: Rozwiązywanie konfliktów (jeśli się pojawią)

Jeśli przy `git pull` pojawi się konflikt (dwie osoby edytowały ten sam plik w tym samym miejscu):
1. Git oznaczy konfliktowe miejsca w pliku znacznikami `<<<<<<<`, `=======`, `>>>>>>>`.
2. Otwórzcie plik, ręcznie zdecydujcie, która wersja kodu zostaje (albo połączcie obie), usuńcie znaczniki.
3. `git add .` → `git commit` → `git push`.

Jeśli trzymacie się zasady "każdy pracuje w swoich plikach", konflikty powinny się zdarzać rzadko.

## Czas realizacji

Każdy projekt jest zaprojektowany tak, by dało się go ukończyć w ramach kilku godzin pracy zespołowej (np. 2-3 spotkania/bloki lekcyjne), zakładając, że każda osoba skupia się na swojej roli równolegle z resztą zespołu.

## Szacowany nakład pracy (poziom junior)

Poniższe szacunki zakładają ucznia na poziomie **junior** — czyli kogoś, kto dopiero co przerobił daną instrukcję (04-12) i stosuje ją po raz pierwszy samodzielnie w nowym kontekście (nie kopiuje gotowca 1:1, tylko dostosowuje). Czas liczony w godzinach **efektywnej pracy przy komputerze** (bez przerw, dyskusji zespołu itp.).

### Nakład pracy w rozbiciu na role (dotyczy wszystkich 6 projektów — struktura ta sama)

| Rola | Zakres | Szacowany czas (junior) |
|---|---|---|
| **A** — UI list/stylowanie | Strona listy + szkielet szczegółów, Tailwind, dane statyczne | **1,5–2,5 h** |
| **B** — API + loading/error/not-found | Route handler, 3 pliki specjalne Next.js, podłączenie fetch | **2–3 h** |
| **C** — formularz + Server Action | Formularz kontrolowany/niekontrolowany, `actions.js`, walidacja podstawowa | **2–3 h** |
| **D** — baza danych (Prisma) | Konfiguracja, schema, migracje, zapytania CRUD, podłączenie do B i C | **3–4,5 h** |
| **E** — logowanie/autoryzacja (zespół 5-os.) | Formularz logowania, sesja/cookie, przypisanie rekordów do użytkownika | **2–3 h** |
| **D (bez podziału na E)** — baza + logowanie razem | Suma D + E w jednej osobie | **5–7 h** |

**Obserwacje:**
- Przy zespole 4-osobowym (D robi bazę **i** logowanie) **łączny nakład D to 5-7h** — to realnie więcej niż jeden blok lekcyjny (zwykle 45-90 min), licząc się z tym, że junior utknie na konfiguracji środowiska (zmienne `.env`, połączenie z Neon/Supabase) i debugowaniu pierwszych zapytań Prisma.
- Rozbicie na D+E (zespół 5-osobowy) sprowadza każdą z tych ról do 2-4,5h — bardziej realistyczne do zrobienia w 1-2 blokach.
- Role A, B, C mieszczą się w 1,5-3h — powinny dać się zrobić w jednym dłuższym bloku lub dwóch krótszych.

### Nakład pracy w rozbiciu na projekty (suma wszystkich ról, zespół 4-osobowy)

| Projekt | Suma godzin zespołu (4 os. równolegle) | Czas "ściany" (najdłuższa rola, zwykle D) |
|---|---|---|
| **04-Biblioteczka** (najłatwiejszy) | ~8–11 h | ~4–6 h |
| **01-FilmBaza** | ~9–12,5 h | ~5–7 h |
| **03-MuzoBaza** | ~9–12,5 h | ~5–7 h |
| **06-GryBaza** | ~9,5–13 h | ~5,5–7,5 h (dodatkowa złożoność `@@unique`) |
| **02-WirtualnyTrener** (trudniejszy) | ~10–14 h | ~6–8 h (4 tabele w modelu) |
| **05-ZamówJedzenie** (trudniejszy) | ~10–14 h | ~6–8 h (Context koszyka + 4 tabele) |
| **07-PrzepisyBaza** (najłatwiejszy, obok Biblioteczki) | ~8–11 h | ~4–6 h |

> "Suma godzin zespołu" to łączny czas pracy wszystkich 4 osób razem (ale wykonywany równolegle, nie sekwencyjnie) — realny czas kalendarzowy do ukończenia projektu to **czas "ściany"**, czyli czas najwolniejszej roli (zwykle D), bo reszta zespołu i tak musi na nią poczekać przy integracji końcowej.

### Praktyczna rekomendacja na podstawie tych szacunków

1. **Zaplanujcie dla roli D (lub D+E) więcej czasu niż dla A/B/C** — np. niech D zacznie pracę nad bazą danych jako pierwszy, zanim B i C będą potrzebować gotowych zapytań do integracji.
2. **3 bloki lekcyjne (ok. 3×60-90 min) to realny, bezpieczny czas** na ukończenie dowolnego z 6 projektów przy zespole 4-osobowym, zakładając poziom junior i korzystanie z gotowych SDS (bez projektowania architektury od zera).
3. Jeśli macie tylko 1-2 bloki lekcyjne, polecane są: **Biblioteczka**, **PrzepisyBaza**, **FilmBaza** lub **MuzoBaza** (niższy "czas ściany"), a zespołom 5-osobowym (z podziałem D/E) — dowolny projekt, bo rozbicie bazy i logowania znacząco skraca czas oczekiwania na integrację.
