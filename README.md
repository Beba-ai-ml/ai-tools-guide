# Przewodnik po narzędziach AI

Szczegółowa instrukcja korzystania z popularnych narzędzi opartych na sztucznej inteligencji. Każde narzędzie opisane jest z perspektywy praktycznego użytkownika — co robi, jak zacząć, najważniejsze funkcje i wskazówki.

---

## Spis treści

1. [ChatGPT](#1-chatgpt)
2. [Claude](#2-claude)
3. [DeepSeek](#3-deepseek)
4. [Suno](#4-suno)
5. [Midjourney](#5-midjourney)
6. [Meshy AI](#6-meshy-ai)
7. [Gamma](#7-gamma)
8. [Notion AI](#8-notion-ai)
9. [Otter AI](#9-otter-ai)

---

## 1. ChatGPT

**Strona:** [chat.openai.com](https://chat.openai.com)
**Firma:** OpenAI
**Typ:** Asystent tekstowy (chatbot AI)

### Co to jest?

ChatGPT to konwersacyjna sztuczna inteligencja, z którą rozmawiasz jak z człowiekiem. Odpowiada na pytania, pisze teksty, tłumaczy, analizuje dokumenty, generuje kod i pomaga w nauce. Obecnie najczęściej używane narzędzie AI na świecie.

### Jak zacząć?

1. Wejdź na [chat.openai.com](https://chat.openai.com)
2. Załóż konto (e-mail lub konto Google/Microsoft/Apple)
3. Wpisz wiadomość w polu czatu i naciśnij Enter

### Modele

| Model | Dostępność | Opis |
|-------|------------|------|
| GPT-4o | Darmowy (z limitem) | Szybki, multimodalny — rozumie tekst, obraz i głos |
| GPT-4o mini | Darmowy | Lżejsza wersja, idealna do prostych zadań |
| o1 / o3 | Plus/Pro | Modele "myślące" — lepsze w matematyce, logice, kodowaniu |

### Kluczowe funkcje

- **Rozmowa tekstowa** — zadajesz pytania, AI odpowiada. Możesz prowadzić długie konwersacje z kontekstem.
- **Załączniki** — wrzuć PDF, zdjęcie, plik Excel — ChatGPT przeanalizuje zawartość.
- **Generowanie obrazów** — wpisz opis, a ChatGPT stworzy obraz (DALL-E wbudowany w czat).
- **Przeglądanie internetu** — ChatGPT może wyszukiwać aktualne informacje w sieci.
- **Analiza danych** — wrzuć plik CSV/Excel, a ChatGPT napisze kod Pythona, stworzy wykresy i wyciągnie wnioski.
- **GPTs (niestandardowe boty)** — gotowe boty specjalistyczne stworzone przez społeczność (np. do pisania CV, nauki języków, generowania logo).
- **Tryb głosowy** — rozmawiaj głosowo z AI jak przez telefon (aplikacja mobilna).
- **Canvas** — tryb edycji dokumentów i kodu obok czatu, z podświetlaniem zmian.
- **Pamięć** — ChatGPT zapamiętuje informacje o Tobie między rozmowami (można wyłączyć).

### Wskazówki

- **Podawaj kontekst** — zamiast "napisz e-mail", napisz "napisz formalny e-mail po polsku do klienta, który opóźnia płatność o 2 tygodnie".
- **Używaj ról** — "Jesteś doświadczonym prawnikiem. Przeanalizuj tę umowę..." daje lepsze wyniki niż ogólne pytanie.
- **Iteruj** — jeśli odpowiedź nie pasuje, powiedz co zmienić: "Skróć to o połowę", "Dodaj więcej przykładów", "Zmień ton na bardziej profesjonalny".
- **Wrzucaj pliki** — zamiast kopiować tekst, wrzuć cały dokument jako załącznik.

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | GPT-4o (z limitem), GPT-4o mini, DALL-E, podstawowe GPTs |
| Plus | ~20 USD/msc | Więcej wiadomości GPT-4o, dostęp do o1, zaawansowane narzędzia |
| Pro | ~200 USD/msc | Nielimitowany dostęp do wszystkich modeli, tryb o1 pro |

---

## 2. Claude

**Strona:** [claude.ai](https://claude.ai)
**Firma:** Anthropic
**Typ:** Asystent tekstowy (chatbot AI)

### Co to jest?

Claude to alternatywa dla ChatGPT stworzona przez Anthropic. Wyróżnia się bardzo długim kontekstem (do miliona tokenów — można wrzucić całą książkę), precyzyjnym rozumowaniem i bezpieczeństwem. Świetny do analizy dokumentów, pisania kodu i złożonych zadań.

### Jak zacząć?

1. Wejdź na [claude.ai](https://claude.ai)
2. Załóż konto (e-mail lub Google)
3. Zacznij pisać w polu czatu

### Modele

| Model | Opis |
|-------|------|
| Claude Sonnet | Szybki, dobry do codziennych zadań |
| Claude Opus | Najpotężniejszy — najlepszy w złożonym rozumowaniu i kodowaniu |
| Claude Haiku | Najszybszy i najtańszy — do prostych zadań |

### Kluczowe funkcje

- **Ogromny kontekst** — możesz wrzucić dokumenty o łącznej objętości ~500 stron i rozmawiać o ich treści.
- **Załączniki** — PDF, zdjęcia, pliki tekstowe. Claude przeczyta i przeanalizuje.
- **Projects (Projekty)** — stwórz projekt, wrzuć pliki jako bazę wiedzy, i prowadź wiele rozmów w kontekście tych samych dokumentów.
- **Artifacts** — Claude tworzy interaktywne elementy (strony HTML, wykresy, aplikacje) bezpośrednio w czacie, które możesz podejrzeć i edytować.
- **Analiza obrazów** — wrzuć zrzut ekranu, zdjęcie tablicy, wykres — Claude opisze co widzi.
- **Claude Code** — narzędzie terminalowe (CLI) do programowania z AI bezpośrednio w kodzie projektu.

### Wskazówki

- **Wykorzystuj Projects** — jeśli wielokrotnie rozmawiasz o tym samym temacie (np. projekt, dokumentacja), stwórz Project i wrzuć pliki raz.
- **Wrzucaj całe dokumenty** — Claude ma ogromny kontekst, nie musisz streszczać — wrzuć cały tekst.
- **Proś o krok po kroku** — "Przemyśl to krok po kroku" poprawia jakość odpowiedzi w złożonych zadaniach.
- **Artifacts** — poproś o "stwórz to jako artifact", żeby dostać interaktywny podgląd (np. stronę HTML, tabelę, wizualizację).

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | Claude Sonnet z dziennym limitem |
| Pro | ~20 USD/msc | Więcej wiadomości, Claude Opus, Projects, priorytetowy dostęp |
| Team | ~25 USD/os/msc | Wszystko z Pro + współdzielone Projects w zespole |

---

## 3. DeepSeek

**Strona:** [chat.deepseek.com](https://chat.deepseek.com)
**Firma:** DeepSeek (chińska firma AI)
**Typ:** Asystent tekstowy (chatbot AI)

### Co to jest?

DeepSeek to chiński model AI, który zdobył popularność dzięki świetnym wynikom w kodowaniu i matematyce przy stosunkowo niskim koszcie. Model DeepSeek-R1 rywalizuje z najlepszymi modelami OpenAI i Anthropic, szczególnie w zadaniach wymagających rozumowania.

### Jak zacząć?

1. Wejdź na [chat.deepseek.com](https://chat.deepseek.com)
2. Załóż konto
3. Zacznij rozmowę

### Modele

| Model | Opis |
|-------|------|
| DeepSeek-V3 | Szybki model do ogólnych zadań |
| DeepSeek-R1 | Model "myślący" — widać jego tok rozumowania, świetny w logice i kodzie |

### Kluczowe funkcje

- **Deep Think (R1)** — przełącznik "Deep Think" aktywuje tryb rozumowania, w którym model pokazuje swój proces myślowy krok po kroku.
- **Wyszukiwanie w sieci** — DeepSeek może przeszukiwać internet.
- **Darmowy dostęp** — podstawowe korzystanie jest bezpłatne.
- **Open source** — modele DeepSeek są open source, każdy może je pobrać i uruchomić lokalnie.

### Wskazówki

- **Włączaj Deep Think** do zadań matematycznych, programistycznych i logicznych — drastycznie poprawia jakość.
- **Do prostych pytań** zostaw zwykły tryb (szybszy).
- **Język** — DeepSeek dobrze radzi sobie z polskim, ale najlepiej działa po angielsku.
- **Prywatność** — pamiętaj, że to chińska firma — dane przechowywane są na serwerach w Chinach. Do wrażliwych danych rozważ alternatywy.

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | Dostęp do DeepSeek-V3 i R1 |
| API | Od ~0.14 USD/mln tokenów | Jedno z najtańszych API na rynku |

---

## 4. Suno

**Strona:** [suno.com](https://suno.com)
**Firma:** Suno Inc.
**Typ:** Generator muzyki AI

### Co to jest?

Suno tworzy pełne utwory muzyczne z tekstu. Wpisujesz opis piosenki (lub tekst + styl), a AI generuje gotowy utwór z wokalem, instrumentami i produkcją. Nie musisz umieć grać ani śpiewać.

### Jak zacząć?

1. Wejdź na [suno.com](https://suno.com)
2. Załóż konto (Google lub inny login)
3. Kliknij **Create** i opisz, jaką piosenkę chcesz

### Tryby tworzenia

**Prosty tryb:**
- Wpisz opis w stylu: "wesoła piosenka pop po polsku o wakacjach nad morzem"
- Suno sam napisze tekst i stworzy muzykę

**Tryb niestandardowy (Custom):**
- **Lyrics** — wklej własny tekst piosenki
- **Style of Music** — opisz gatunek (np. "energetic pop rock, female vocals, Polish")
- **Title** — tytuł utworu
- Kliknij Create

### Kluczowe funkcje

- **Generowanie z opisu** — opisz nastrój, gatunek, temat — Suno zrobi resztę.
- **Własny tekst** — wklej swoje słowa i wybierz styl muzyczny.
- **Wiele gatunków** — pop, rock, rap, jazz, elektronika, folk, klasyka, lo-fi i więcej.
- **Wokal w wielu językach** — Suno śpiewa po polsku, angielsku i wielu innych językach.
- **Wariacje** — z jednego promptu generuje 2 wersje, możesz wybrać lepszą.
- **Extend** — przedłuż wygenerowany utwór o kolejne sekcje.
- **Remaster** — popraw jakość dźwięku istniejącego utworu.

### Wskazówki

- **Bądź konkretny ze stylem** — "acoustic guitar ballad, male voice, slow tempo, emotional" da lepszy wynik niż "smutna piosenka".
- **Oznaczaj strukturę tekstu** — używaj tagów jak `[Verse]`, `[Chorus]`, `[Bridge]`, `[Outro]`, żeby Suno wiedział, co jest zwrotką, a co refrenem.
- **Generuj kilka razy** — wyniki są losowe, czasem trzeba wygenerować 3–5 razy, żeby trafić na dobry.
- **Tekst po polsku działa** — Suno dobrze radzi sobie z polskim wokalem.

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | 50 kredytów/dzień (~10 utworów) — do użytku niekomercyjnego |
| Pro | ~10 USD/msc | 2500 kredytów/msc, komercyjne prawa, priorytet |
| Premier | ~30 USD/msc | 10 000 kredytów/msc, wszystko z Pro |

---

## 5. Midjourney

**Strona:** [midjourney.com](https://www.midjourney.com)
**Firma:** Midjourney Inc.
**Typ:** Generator obrazów AI

### Co to jest?

Midjourney generuje obrazy z opisów tekstowych (promptów). Jest uważany za jedno z najlepszych narzędzi do tworzenia fotorealistycznych i artystycznych grafik. Popularny wśród designerów, artystów i marketerów.

### Jak zacząć?

1. Wejdź na [midjourney.com](https://www.midjourney.com)
2. Załóż konto (potrzebujesz Discord lub konto Google)
3. Użyj **strony internetowej** (midjourney.com) — jest najwygodniejsza
4. Wpisz opis obrazu i kliknij Enter

### Jak pisać prompty?

Podstawowa struktura:
```
[co chcesz zobaczyć], [styl], [szczegóły techniczne]
```

Przykłady:
- `a cozy coffee shop interior, warm lighting, watercolor style`
- `Polish mountain landscape at sunset, Tatry, photorealistic, dramatic sky`
- `minimalist logo for a tech startup, flat design, purple and white`

### Kluczowe funkcje

- **Generowanie z tekstu** — opisz obraz, AI go stworzy.
- **Wariacje (V)** — z wygenerowanego obrazu tworzysz warianty, zachowując ogólny styl.
- **Upscale (U)** — powiększ wybrany obraz do wyższej rozdzielczości.
- **Image-to-image** — wrzuć zdjęcie referencyjne + opis, a Midjourney użyje go jako inspiracji.
- **Blend** — połącz 2–5 obrazów w jeden.
- **Vary Region** — zaznacz fragment obrazu i wygeneruj go na nowo (inpainting).
- **Style Reference** — wrzuć obraz jako referencję stylu (`--sref [URL]`), a Midjourney zastosuje ten styl.
- **Pan / Zoom Out** — rozszerz obraz poza oryginalne kadrowanie.

### Parametry

| Parametr | Co robi | Przykład |
|----------|---------|---------|
| `--ar` | Proporcje obrazu | `--ar 16:9`, `--ar 1:1`, `--ar 9:16` |
| `--v` | Wersja modelu | `--v 6.1` |
| `--style raw` | Mniej "upiększony" styl | naturalniejsze wyniki |
| `--no` | Wyklucz elementy | `--no text, watermark` |
| `--chaos` | Więcej losowości (0-100) | `--chaos 50` |
| `--stylize` | Siła stylu MJ (0-1000) | `--stylize 250` |

### Wskazówki

- **Pisz po angielsku** — prompty po angielsku dają lepsze wyniki.
- **Bądź opisowy** — "golden hour lighting, depth of field, 85mm lens" da lepszy efekt niż "ładne zdjęcie".
- **Używaj `--no`** — jeśli w obrazie pojawiają się niechciane elementy (np. tekst, logo), dodaj `--no text`.
- **Referencje stylu** — wrzuć obraz, którego styl Ci się podoba, jako `--sref`.
- **Proporcje** — zawsze ustawiaj `--ar` odpowiednie do zastosowania (Instagram stories: 9:16, baner: 16:9).

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Basic | ~10 USD/msc | ~200 obrazów/msc |
| Standard | ~30 USD/msc | 15h szybkiej generacji + nielimitowana wolna |
| Pro | ~60 USD/msc | 30h szybkiej generacji + stealth mode |

---

## 6. Meshy AI

**Strona:** [meshy.ai](https://www.meshy.ai)
**Firma:** Meshy
**Typ:** Generator modeli 3D AI

### Co to jest?

Meshy AI tworzy modele 3D z tekstu lub obrazów. Wpisujesz opis (np. "miecz fantasy z rubinami") lub wrzucasz zdjęcie, a AI generuje gotowy model 3D z teksturami. Idealne do gier, prototypów, druku 3D i wizualizacji.

### Jak zacząć?

1. Wejdź na [meshy.ai](https://www.meshy.ai)
2. Załóż konto
3. Wybierz **Text to 3D** lub **Image to 3D**
4. Opisz obiekt lub wrzuć zdjęcie
5. Kliknij Generate

### Tryby tworzenia

**Text to 3D:**
- Wpisz opis obiektu (po angielsku): "medieval wooden shield with iron edges"
- Wybierz styl: Realistic, Cartoon, Low-poly, Sculpture, PBR itp.
- Generowanie trwa 1–3 minuty

**Image to 3D:**
- Wrzuć zdjęcie lub render obiektu
- AI odtworzy go jako model 3D
- Najlepiej działa z pojedynczymi obiektami na czystym tle

### Kluczowe funkcje

- **Text to 3D** — opis → model 3D z teksturami.
- **Image to 3D** — zdjęcie → model 3D.
- **AI Texturing** — wrzuć istniejący model 3D (bez tekstur), a Meshy nałoży na niego tekstury.
- **Eksport** — pobierz model w formatach: FBX, OBJ, GLB, USDZ, STL, BLEND.
- **Podgląd 3D** — obracaj i oglądaj model w przeglądarce przed pobraniem.
- **PBR Textures** — generuje mapy: diffuse, normal, roughness, metallic.

### Wskazówki

- **Proste opisy** — "a red ceramic mug" działa lepiej niż długie opisy ze sceną.
- **Jeden obiekt** — AI najlepiej radzi sobie z pojedynczymi obiektami, nie scenami.
- **Image to 3D** — użyj zdjęcia z czystym tłem dla najlepszych wyników.
- **Styl Low-poly** — jeśli model ma być do gry mobilnej, wybierz styl Low-poly.
- **Iteruj** — generuj kilka razy, wyniki się różnią.

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | 5 kredytów/dzień (kilka modeli) |
| Pro | ~20 USD/msc | 200 kredytów/msc, wyższa jakość, szybsza generacja |
| Max | ~60 USD/msc | 500 kredytów/msc, priorytet |

---

## 7. Gamma

**Strona:** [gamma.app](https://gamma.app)
**Firma:** Gamma
**Typ:** Generator prezentacji i dokumentów AI

### Co to jest?

Gamma tworzy gotowe prezentacje, dokumenty i strony internetowe z tekstu. Wpisujesz temat lub wklejasz notatki, a AI generuje profesjonalnie wyglądającą prezentację z układem, grafikami i animacjami. Idealna alternatywa dla PowerPointa, gdy potrzebujesz szybkiego wyniku.

### Jak zacząć?

1. Wejdź na [gamma.app](https://gamma.app)
2. Załóż konto (Google lub e-mail)
3. Kliknij **Create new** → wybierz typ (Presentation, Document, Webpage)
4. Wpisz temat lub wklej notatki
5. Wybierz styl i kliknij Generate

### Tryby tworzenia

**Z tekstu (najczęściej używane):**
- Wpisz temat: "Prezentacja o energii odnawialnej w Polsce, 10 slajdów"
- Lub wklej swoje notatki / outline
- Gamma stworzy kompletną prezentację

**Z dokumentu:**
- Wrzuć PDF, Word lub notatki
- Gamma przekształci je w prezentację

**Paste to create:**
- Wklej dowolny tekst — Gamma automatycznie utworzy z niego dokument/prezentację.

### Kluczowe funkcje

- **Generowanie prezentacji** — temat → gotowa prezentacja z grafikami, ikonami i układem.
- **Generowanie dokumentów** — jak prezentacja, ale w formacie długiego dokumentu.
- **Generowanie stron** — tworzy mini-stronę internetową z Twojej treści.
- **Edycja AI** — zaznacz fragment slajdu i powiedz AI co zmienić ("skróć ten tekst", "dodaj ikonę").
- **Karty (Cards)** — każdy slajd to "karta", którą możesz łatwo przenosić, duplikować i edytować.
- **Motywy** — dziesiątki gotowych motywów graficznych do wyboru.
- **Osadzanie treści** — wstaw filmy YouTube, Figma, Airtable, wykresy itp.
- **Eksport** — PDF, PowerPoint (PPTX).
- **Współdzielenie** — wyślij link do prezentacji (jak Google Slides).
- **Analityka** — zobacz kto otworzył prezentację i ile czasu na niej spędził.

### Wskazówki

- **Daj outline** — zamiast jednego zdania, daj Gammie outline (lista punktów), a wynik będzie lepszy.
- **Edytuj po generacji** — Gamma daje świetny punkt startowy, ale warto dostosować treść i grafiki.
- **Używaj "AI edit"** — zaznacz tekst i powiedz AI co zmienić, zamiast edytować ręcznie.
- **Motywy** — zmień motyw po generacji, żeby dopasować do swojego brandingu.
- **Język polski** — Gamma generuje po polsku, jeśli prompt jest po polsku.

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | 400 kredytów AI (na start), badge "Made with Gamma" |
| Plus | ~10 USD/msc | Nielimitowane AI, brak badge, eksport PDF/PPTX |
| Pro | ~20 USD/msc | Wszystko z Plus + analityka, custom fonts, priorytet |

---

## 8. Notion AI

**Strona:** [notion.so](https://www.notion.so)
**Firma:** Notion Labs
**Typ:** Przestrzeń robocza z wbudowanym AI

### Co to jest?

Notion to wszechstronne narzędzie do notatek, zarządzania projektami, baz danych i dokumentacji. Notion AI to wbudowany asystent, który pomaga pisać, streszczać, tłumaczyć i analizować treści bezpośrednio w Twoich dokumentach.

### Jak zacząć?

1. Wejdź na [notion.so](https://www.notion.so)
2. Załóż konto (Google, Apple lub e-mail)
3. Stwórz nową stronę
4. Wpisz `/` żeby zobaczyć wszystkie bloki, lub `Space` na pustej linii żeby wywołać AI

### Podstawy Notion (bez AI)

**Bloki** — wszystko w Notion to blok: tekst, nagłówek, lista, obraz, tabela, baza danych.
**Strony** — dokumenty, które mogą zawierać pod-strony (jak foldery).
**Bazy danych** — tabele, tablice Kanban, kalendarze, galerie — z filtrami, sortowaniem, widokami.
**Szablony** — gotowe układy stron do różnych zastosowań (CRM, notatki ze spotkań, planowanie).

### Kluczowe funkcje AI

- **Pisanie** — "Napisz brief marketingowy na temat..." — AI pisze bezpośrednio w dokumencie.
- **Streszczanie** — zaznacz długi tekst → "Podsumuj" — AI skróci do kluczowych punktów.
- **Tłumaczenie** — zaznacz tekst → "Przetłumacz na angielski" — tłumaczenie w miejscu.
- **Poprawianie** — "Popraw gramatykę", "Zmień ton na formalny", "Uprość język".
- **Wyjaśnianie** — zaznacz skomplikowany fragment → "Wyjaśnij to prościej".
- **Generowanie tabel** — "Stwórz tabelę porównawczą iPhone 15 vs Samsung S24".
- **Ekstrakcja zadań** — z notatek ze spotkania AI wyciągnie listę action items.
- **Q&A** — zadaj pytanie o zawartość swojego workspace'a, a AI znajdzie odpowiedź w Twoich dokumentach.

### Wskazówki

- **Slash commands** — wpisz `/ai` w dowolnym miejscu, żeby wywołać AI.
- **Zaznacz + Ask AI** — zaznacz tekst i kliknij "Ask AI" w menu, żeby AI pracowało na wybranym fragmencie.
- **Połącz z bazami danych** — AI rozumie strukturę Twoich baz danych i może odpowiadać na pytania o dane.
- **Szablony** — użyj szablonów Notion jako punkt startowy, potem dostosuj z AI.
- **Notion Web Clipper** — zapisuj strony internetowe do Notion jednym kliknięciem (rozszerzenie do przeglądarki).

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | Notion bez limitu stron, AI z limitem zapytań |
| Plus | ~12 USD/msc | Wszystko Free + nieograniczone bloki, historia wersji |
| AI Add-on | ~10 USD/os/msc | Nielimitowane AI na każdym planie |

---

## 9. Otter AI

**Strona:** [otter.ai](https://otter.ai)
**Firma:** Otter.ai (AISense Inc.)
**Typ:** Transkrypcja i notatki ze spotkań

### Co to jest?

Otter AI automatycznie transkrybuje spotkania, wykłady i rozmowy w czasie rzeczywistym. Rozpoznaje mówców, generuje podsumowania i wyciąga kluczowe punkty. Idealny do spotkań na Zoom/Google Meet/Teams.

### Jak zacząć?

1. Wejdź na [otter.ai](https://otter.ai)
2. Załóż konto
3. **Na spotkaniu:** podłącz Ottera do Zoom/Meet/Teams (integracja) — automatycznie dołączy i zacznie transkrybować
4. **Nagranie audio:** wrzuć plik MP3/WAV/M4A — Otter go przetworzy
5. **Na żywo:** otwórz Ottera na telefonie podczas wykładu

### Kluczowe funkcje

- **Transkrypcja w czasie rzeczywistym** — tekst pojawia się na bieżąco podczas mówienia.
- **Rozpoznawanie mówców** — Otter identyfikuje kto mówi i oznacza to w transkrypcji.
- **AI Summary** — automatyczne podsumowanie spotkania z kluczowymi punktami i action items.
- **Integracja z Zoom/Meet/Teams** — OtterPilot dołącza do spotkania jako uczestnik i transkrybuje.
- **Wyszukiwanie** — przeszukuj wszystkie transkrypcje po słowach kluczowych.
- **Highlight i komentarze** — zaznaczaj ważne fragmenty, dodawaj komentarze.
- **Eksport** — TXT, PDF, SRT (napisy), DOCX.
- **Współdzielenie** — wyślij link do transkrypcji innym uczestnikom spotkania.
- **Otter Chat** — zadaj pytanie o treść spotkania, AI odpowie na podstawie transkrypcji.

### Wskazówki

- **Automatyczne dołączanie** — skonfiguruj Ottera, żeby automatycznie dołączał do wszystkich Twoich spotkań w kalendarzu.
- **Poprawiaj nazwy mówców** — po spotkaniu sprawdź, czy Otter poprawnie przypisał głosy do osób.
- **Używaj podsumowań** — zamiast czytać całą transkrypcję, zacznij od AI Summary.
- **Język** — Otter najlepiej działa po angielsku. Do polskiego rozważ alternatywy (np. nasz Dyktafon z Whisper na [stronabeby.pl/dyktafon](https://stronabeby.pl/dyktafon)).
- **Prywatność** — transkrypcje są przechowywane na serwerach Otter. Nie używaj do poufnych spotkań bez zgody uczestników.

### Plany cenowe

| Plan | Cena | Co daje |
|------|------|---------|
| Free | 0 zł | 300 min transkrypcji/msc, max 30 min na spotkanie |
| Pro | ~17 USD/msc | 1200 min/msc, max 90 min, OtterPilot |
| Business | ~25 USD/os/msc | 6000 min/msc, admin panel, integracje |

---

## Porównanie narzędzi

| Narzędzie | Kategoria | Darmowy plan | Najlepsze do |
|-----------|-----------|-------------|-------------|
| ChatGPT | Chatbot AI | Tak (z limitem) | Ogólne pytania, pisanie, kod, analiza |
| Claude | Chatbot AI | Tak (z limitem) | Długie dokumenty, rozumowanie, kod |
| DeepSeek | Chatbot AI | Tak | Matematyka, logika, kod (budżetowo) |
| Suno | Muzyka AI | Tak (50 kred./dzień) | Tworzenie piosenek z tekstu |
| Midjourney | Obrazy AI | Nie | Fotorealistyczne i artystyczne grafiki |
| Meshy AI | Modele 3D | Tak (5 kred./dzień) | Szybkie prototypy 3D, game assets |
| Gamma | Prezentacje AI | Tak (400 kred.) | Szybkie prezentacje i dokumenty |
| Notion AI | Notatki + AI | Tak (z limitem AI) | Organizacja wiedzy, dokumentacja, projekty |
| Otter AI | Transkrypcja | Tak (300 min/msc) | Notatki ze spotkań i wykładów |

---

## Licencja

Ten przewodnik jest udostępniony na licencji [MIT](LICENSE). Możesz go swobodnie kopiować, modyfikować i udostępniać.
