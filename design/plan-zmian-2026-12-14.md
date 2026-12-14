# Plan zmian po feedbacku klienta (2026-12-14)

Plan dla modelu wdrażającego. Przed startem przeczytaj `CLAUDE.md` w katalogu głównym: opisuje, gdzie leżą dane, teksty i pliki generowane.

## Co zamówił klient

1. Nowa kolejność pierwszych sześciu projektów w siatce; reszta w dotychczasowej kolejności.
2. W projekcie „Dom parterowy z kamieniem i drewnem” trzecie zdjęcie galerii staje się pierwszym, a dotychczasowe pierwsze i drugie znikają.
3. Dwa projekty z Ukrainy tracą plakietkę z flagą.
4. Język ukraiński znika ze strony, w jego miejsce wchodzi niemiecki.
5. Nowy numer telefonu: **+48 791 227 432**.
6. „Reszta bez zmian”: nie poprawiaj przy okazji niczego, czego nie ma na tej liście.

Ustalone z Adamem (2026-12-14):

- Pozycje 2 i 3 na liście klienta miały ten sam tytuł. Na 3. miejscu ma być **„Dom parterowy otwarty na ogród”** (`dom-110-wroclaw`).
- WhatsApp przechodzi na nowy numer razem z telefonem.
- Podpis sekcji realizacji traci wzmiankę o Ukrainie: „Projektujemy w Polsce i Hiszpanii.”

## Zasady pracy

- Pracuj na nowej gałęzi z `main`, np. `feedback-2026-12` (`gallery-experiments` jest dziś identyczna z `main`, ale to gałąź do usunięcia).
- **Nie wypychaj do `main`**: każdy push tam wdraża produkcję. Wypchnij gałąź (Vercel zrobi podgląd) i oddaj Adamowi adres podglądu; scalenie należy do niego.
- Jeden commit na etap, w kolejności poniżej. Po każdym etapie `npm run lint` i `npm run build` muszą przejść.
- Etapy 1–3 są małe i niezależne od siebie. Etap 4 (niemiecki) jest największy i dotyka tych samych plików co etap 3, więc rób go po nim.

## Etap 1. Numer telefonu

| Plik | Zmiana |
| --- | --- |
| `src/content/site.ts` (`brand`) | `phone: '+48 791 227 432'`, `phoneHref: 'tel:+48791227432'`, `whatsapp: 'https://wa.me/48791227432'` |
| `index.html` (JSON-LD) | `"telephone": "+48 791 227 432"` |
| `public/llms.txt` | wiersz „Telefon” |
| `design/structure.md` | wiersze 11 i 95: dopisz nowy numer z datą zmiany (stary zostaje jako historia) |

Sprawdzenie: `grep -rn "797 699\|797699" src public index.html` nic nie zwraca. W przeglądarce link telefonu w sekcji Kontakt i w stopce oraz link WhatsApp mają nowy numer.

## Etap 2. Kolejność projektów i galeria domu z kamieniem i drewnem

### 2a. Kolejność w `projects` (`src/content/site.ts`)

Siatka rysuje projekty w kolejności tablicy, pierwsze sześć widać od razu (`PREVIEW_COUNT` w `Projects.tsx`). Przenieś całe obiekty, bez zmian w środku:

1. `dom-glucholazy` (Dom jednorodzinny z garażem dwustanowiskowym)
2. `dom-stalis-180` (Dom parterowy z kamieniem i drewnem)
3. `dom-110-wroclaw` (Dom parterowy otwarty na ogród)
4. `rezydencja-skrzypiec`
5. `kawalerka-35m-nysa`
6. `mieszkanie-2-pokoje-nysa`

Dalej dotychczasowa kolejność pozostałych: `kompleks-nad-woda`, `park-biala-cerkiew`, `dom-na-stoku-prudnik`, `apartament-altea`, `klubowy-dom-kosciuszki-25`, `apartament-witolda-wroclaw`, `loft-wroclaw`, `apartament-torrevieja`, `wnetrze-pod-skosami`, `ogrod-rezydencjonalny`, `ogrod-w-lubrzy`, `kameralne-osiedle-pietrowice`, `palac-kachanowka`.

Razem nadal 19 projektów. Kawalerka i mieszkanie nie mają wideo, więc ich karty są statyczne; to oczekiwane.

### 2b. Galeria `dom-stalis-180`

- Usuń z `images` wpisy `dom-stalis-180-07` i `dom-stalis-180-01`. Pierwszym zdjęciem zostaje `dom-stalis-180-02` („Dzienna wizualizacja domu z zadaszonym tarasem”); kolejność reszty bez zmian.
- Usuń pole `coverImage` (wskazywało `-07`). Okładką będzie wtedy `images[0]`, czyli `-02`. Sprawdzone: pierwsza klatka wideo okładki to ten sam kadr co `-02` w wersji wieczornej, więc przejście obraz → wideo będzie teraz spójne (z `-07` nie było, to inna bryła).
- Usuń pliki: `public/images/projects/dom-stalis-180-07.webp`, `dom-stalis-180-01.webp` oraz ich warianty `public/images/sizes/projects/dom-stalis-180-07-*.webp` i `dom-stalis-180-01-*.webp`.
- Uruchom `node scripts/responsive.mjs`, żeby `src/content/image-widths.json` straciło te dwa wpisy (skrypt nie kasuje starych wariantów, stąd ręczne usunięcie wyżej). `git diff --stat` po uruchomieniu powinien pokazać zmianę tylko w manifeście; jeśli skrypt przepisał inne pliki WebP bajt w bajt inaczej, cofnij je (`git checkout -- public/images/sizes`) i usuń dwa wpisy z JSON-a ręcznie.
- W `src/lib/image-alts.ts` usuń (z `en`, a w etapie 4 nie dodawaj do `de`) klucze dwóch usuniętych altów:
  - „Dzienna wizualizacja domu z białą elewacją, kamieniem i drewnem”
  - „Dom parterowy z kamiennym akcentem w świetle wieczornym”

Sprawdzenie w przeglądarce (playwright-cli, 1440 px i 390 × 844): sześć pierwszych kart w zamówionej kolejności; karta domu z kamieniem pokazuje `-02`, po najechaniu wideo wchodzi bez przeskoku kadru; galeria ma 13 zdjęć, zaczyna się od `-02`; brak 404 w sieci i ostrzeżeń `i18n:` w konsoli.

## Etap 3. Flaga Ukrainy znika z projektów

Projekty: `park-biala-cerkiew` i `palac-kachanowka`. Tytuły, miejscowości (`place`) i opisy zostają.

- `src/content/site.ts`: `country` w `Project` staje się opcjonalne (`country?: Country`); usuń to pole z obu projektów. `Country` zawęź do `'pl' | 'es'`.
- `src/components/Projects.tsx`, trzy miejsca czytają `p.country`:
  - plakietka w rogu karty: renderuj tylko gdy `p.country` jest ustawione (bez pustej pigułki);
  - `aria-label` karty: bez kraju, gdy go nie ma (nie może powstać „, ,” ani `country.undefined`);
  - wiersz pod tytułem w oknie galerii: to samo.
- `src/components/Flag.tsx`: gałąź `ua` usuń dopiero w etapie 4 (do tego czasu używa jej przełącznik języka).
- `src/lib/i18n.tsx`:
  - `projects.where`: PL „Projektujemy w Polsce i Hiszpanii.”, EN „We design in Poland and Spain.” (wersja ukraińska zniknie w etapie 4);
  - klucze `country.ua` usuń we wszystkich językach.
- `public/llms.txt`: wiersz 3 („projektujemy także w Hiszpanii”) i wiersz 16 („w Polsce i Hiszpanii”).

Sprawdzenie: po „Pokaż wszystkie projekty” karty parku i pałacu nie mają plakietki, pozostałe 17 ma; czytnik ekranu (snapshot playwright-cli) podaje dla nich „tytuł, miejscowość, otwórz galerię” bez dziury po kraju.

## Etap 4. Niemiecki zamiast ukraińskiego

Kod języka: `de`. Kolejność w przełączniku: Polski, English, Deutsch.

### 4a. Mechanika (`src/lib/i18n.tsx` i okolice)

- `Language = 'pl' | 'en' | 'de'`; `languageOptions`: `['de', 'Deutsch']`; `languageFlag`: `de: 'de'`.
- `readStoredLanguage`: akceptuj `'en'` i `'de'`. Zapisane dawniej `'uk'` ma po prostu dać polski (tak zadziała samo z siebie; nie dopisuj migracji).
- `SINGLE_LETTER_WORD`: usuń regułę `uk`. Niemiecki nie dostaje własnej.
- `projectCopy` i `imageAlts`: typ `Record<'en' | 'de', …>`.
- `src/components/Flag.tsx`: `FlagCode = Country | 'gb' | 'de'`; usuń gałąź `ua`, dodaj flagę Niemiec w tym samym stylu co polska (trzy poziome pasy, `viewBox="0 0 3 3"`: `#000`, `#dd0000`, `#ffce00`).
- Przeszukaj resztę: `grep -rn "'uk'\|\buk\b\|Ukrain\|ukrai" src scripts public index.html` ma na końcu nie zwracać nic poza treścią projektów (Biała Cerkiew, Kachanówka w tytułach i opisach zostają).

### 4b. Tłumaczenie

Źródłem jest zawsze **polski** tekst; angielski służy tylko do porównania znaczenia. Zakres:

- `messages.de`: komplet kluczy, identyczny zestaw jak `pl` i `en` (około 130; po etapie 3 już bez `country.ua`).
- `projectCopy.de`: 19 projektów (`title`, `kind`, `status`, `description`, do tego `place` i `area` tam, gdzie różnią się od polskich).
- `imageAlts.de`: wszystkie polskie alty z `site.ts` po etapie 2 (te same klucze co w `en`).

Wytyczne językowe:

- Forma grzecznościowa **Sie** (polskie „Wy/napiszcie” → „Schreiben Sie uns”). Ton rzeczowy, spokojny, bez reklamowych superlatyw; tak jak polski oryginał.
- Terminologia branżowa: Einfamilienhaus, Bungalow (dom parterowy), Doppelgarage, Innenarchitektur / Innenraumgestaltung, Garten- und Landschaftsgestaltung, Entwurf, Genehmigungsplanung / Ausführungsplanung, Bauleitung / künstlerische Oberleitung (nadzór autorski), schlüsselfertig, Grundriss, Ansicht (elewacja), Visualisierung, Einzimmerwohnung / Apartment (kawalerka).
- Nazwy miejscowości po polsku, tak jak w wersji angielskiej (Nysa, Wrocław, Głuchołazy); region: „Woiwodschaft Opole”. Bez egzonimów (Breslau, Neisse).
- Liczby: przecinek dziesiętny i kropka tysięcy („41,3 m²”, „3.500 m²”). Powierzchnie w arach przelicz na m², jak w `en` („6 arów” → „600 m² Grundstück”, „35 arów” → „3.500 m²”, „ok. 9,7 ara” → „ca. 970 m²”).
- Cudzysłowy „…“, półpauza ze spacjami w roli myślnika, „·” jako separator zostaje.
- Etykiety krótkie tak jak w oryginale: przyciski, filtry i nawigacja nie mogą się wydłużyć ponad polskie o więcej niż kilka znaków. Orientacyjnie: `nav.bookShort` „Kostenlose Beratung”, `hero.primary` „Kostenlose Beratung vereinbaren”, `projects.all` „Alle”.
- Nagłówek hero to trzy wiersze (`hero.head1–3`), każdy animowany osobno: zachowaj podział na trzy krótkie wiersze, np. „Haus, Interieur und Garten.” / „Entworfen” / „als Ganzes.”
- `meta.title` do ok. 60 znaków, `meta.description` do ok. 155.
- Komunikaty formularza (`contact.*`) tłumacz w całości; nazwy pól w mailu do pracowni zostają polskie (to osobny mechanizm, nie ruszaj).
- Pisz zwykłe spacje; twardych spacji nie wstawiaj ręcznie.

### 4c. Fonty i typografia

Niemieckie znaki (ä ö ü ß Ä Ö Ü, „ “ – ·) mieszczą się w obecnym zakresie `latin`, więc **nie generuj fontów od nowa**. Cyrylica przestaje być potrzebna:

- `src/fonts.css`: usuń trzy bloki `@font-face` z plikami `*-cyrillic.woff2` (Manrope, zastępczy „Newsreader”, Source Serif 4) i popraw komentarze.
- Usuń `public/fonts/manrope-cyrillic.woff2` i `public/fonts/source-serif-4-cyrillic.woff2`.
- `scripts/fonts.py`: usuń `CYRILLIC`, wywołanie `build(..., 'cyrillic', …)` i warunek o braku cyrylicy; popraw docstring. Skryptu nie uruchamiaj (pliki `latin` się nie zmieniają).
- `src/index.css`: komentarz przy resecie `ss01`/`cv11` dla szeryfów mówi o ukraińskich nagłówkach. Reset zostaje (to nadal alternaty tylko Manrope), komentarz skróć do tego powodu.
- Kontrola znaków: przejdź skryptem po wszystkich tekstach `de` i `en` i wypisz znaki spoza `unicode-range` z `fonts.css`. Wynik ma być pusty; jeśli nie, zamień znak w tekście zamiast poszerzać font.
- Długie niemieckie złożenia: obejrzyj wszystkie nagłówki i etykiety przy 320, 390 i 768 px. Jeśli jakieś słowo wystaje poza kontener, najpierw skróć tłumaczenie; dopiero gdy się nie da, dodaj miękki łącznik (`­`) w tym jednym słowie. Nie włączaj globalnego `hyphens: auto`.

### 4d. Dokumenty

- `public/llms.txt`, wiersz 3: „strona jest po polsku, angielsku i niemiecku”.
- `CLAUDE.md`: akapit „Project” (języki), opis fontów (bez podziału na `cyrillic`, bez wzmianki o Source Serif jako zastępstwie cyrylicy i o bułgarskich formach), „Copy lives in…” (`messages.pl/en/de`, `projectCopy` EN/DE, usuń uwagę o `м²` i regułę `typeset` dla UK), „Data lives in…” (`country` opcjonalne, `pl`/`es`).
- `design/structure.md`: dopisz krótką sekcję „Decyzje klienta 2026-12-14” z sześcioma punktami z początku tego planu.

## Etap 5. Kontrola końcowa

Uruchom produkcyjną wersję (`npm run build && npm run preview`), nie tylko dev: prerender musi zgadzać się z pierwszym renderem klienta.

1. `npm run lint` i `npm run build` bez błędów i ostrzeżeń.
2. Zgodność kluczy: skrypt jednorazowy (w katalogu tymczasowym, nie w repo) porównuje zestawy kluczy `messages.pl/en/de`, identyfikatory w `projectCopy.en/de` z `projects[].id` oraz klucze `imageAlts.en/de` z altami w `site.ts`. Zero różnic w obie strony (brakujące i osierocone).
3. Konsola przeglądarki czysta w każdym języku: żadnych `i18n:` ani błędów hydratacji.
4. Dla PL, EN i DE, przy 1440 px i 390 × 844: zrzuty hero, siatki projektów (zwinięta i rozwinięta), jednej galerii, sekcji usług, procesu, pracowni, kontaktu i stopki. Szukaj: tekstu wychodzącego poza przycisk lub kafel, zawiniętych etykiet nawigacji, nagłówka hero łamanego na więcej niż trzy wiersze na desktopie, przewijania w poziomie.
5. Przełącznik języka (desktop i menu mobilne): trzy pozycje, flaga Niemiec, strzałki i Escape działają, `<html lang>` zmienia się na `de`, wybór przetrwa odświeżenie. Z ręcznie wpisanym `localStorage['mdh-language'] = 'uk'` strona wstaje po polsku bez błędu.
6. Sieć: żadnego żądania `*-cyrillic.woff2`, żadnych 404.
7. Formularz kontaktowy w DE: błędy walidacji po niemiecku. Nie wysyłaj prawdziwego zgłoszenia (trafia do skrzynki pracowni).
8. `dist/index.html`: polski tytuł i opis, nowy numer w JSON-LD, sześć pierwszych projektów w nowej kolejności.
9. Przeczytaj cały niemiecki tekst jeszcze raz jako całość, w przeglądarce, sekcja po sekcji: spójność formy Sie, te same terminy w nawigacji, nagłówkach i przyciskach, brak kalk z polskiego.

## Co oddać Adamowi

- Adres podglądu Vercel dla gałęzi i lista commitów.
- Informacja, że niemiecki jest tłumaczeniem maszynowym i wymaga korekty osoby niemieckojęzycznej (tak samo jak angielski).
- Wszystko, co przy kontroli wyszło poza zakres tego planu, jako lista do decyzji, bez wprowadzania zmian.

## Poza zakresem

Dane firmy w stopce, korekta angielskiego, zmiany wyglądu, usuwanie starych gałęzi i projektu `mk-design-poprzednia` na Vercel.
