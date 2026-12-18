# Changelog — Artefakt Wiedzy

Istotne zmiany platformy (host) i aktualizacje dołączonych modułów. Szczegóły zmian gier są w changelogach ich repo
(`modules/quiz_rpg/CHANGELOG.md`, `modules/BitBomber/CHANGELOG.md`). Zasady numerów i etapów:
[`docs/wersjonowanie.md`](docs/wersjonowanie.md).

## [Unreleased]

### Zmieniono
- Klik przycisków z motywu (dźwięki w `Theme`, Godot 4.8) na szynie efektów interfejsu (SFX_UI) zamiast podpinania kliku do każdego przycisku w kodzie; ręczne kliki w obsłudze prawdziwie wciśniętego przycisku nie grają drugi raz.
- Silnik: Godot 4.7.2 → 4.8. Wbudowany skrót Alt+Enter (pełny ekran) wyłączony — trybem okna steruje gra (Opcje).
- BitBomber: 1.0.0 → 1.0.2, commit `3afd001` — wybór kilku zestawów pytań naraz, pytania z power-upów w kolejce (zamiast przepadać), zmiana klawiszy i Opcje w stylu menu w grze samodzielnej, wszystkie zestawy pytań także samodzielnie, czytelniejszy quiz rywalizacji.
- Domyślne zestawy „w grze” można ustawić w projekcie (`application/quiz/default_active_sets`, bez tego jak dotąd tylko „Informatyka – szkoła podstawowa”) — BitBomber samodzielny włącza oba zestawy informatyki.

### Naprawiono
- Edytor pytań: liczba pytań odmieniana („2 pytania” zamiast „2 pytań”), błąd JSON przy imporcie podaje linię od 1 (było „linia 0”).
- Pytania: poprawna odpowiedź po błędzie miała podwójny przedrostek („Poprawna odpowiedź: Poprawne: …”).
- BitBomber: odpowiedzi gracza 2 na klawiaturze numerycznej były przesunięte (`project.godot`: Num+ / Num 0 / Num 1 / Num 2 zamiast Num 1–4), bomba gracza 2 pod Ctrl zamiast Num 0.

## [0.9.15-beta] — 2026-11-24

### Dodano
- Edytor pytań także w Opcjach → Pytania („Edytor pytań…”) — dostępny z gier (menu główne i pauza modułu), również w wersji samodzielnej Cienia Mgły.
- BitBomber: edytor pytań przyciskiem „✎ Edytuj” przy wyborze pytań w menu — także w BitBomberze bez Artefaktu Wiedzy (własne zestawy i wybór „w grze”).
- Wyjaśnienia pytań: opcjonalne pole `explanation` w zestawach (format, walidacja, pole „Wyjaśnienie” w edytorze pytań, zostaje przy zmianie typu). Wspólny panel pytań pokazuje je po odpowiedzi i umie czekać na Enter / klik.
- Cień Mgły: wyjaśnienia w walce i zagadkach + opcje „Wyjaśnienia pytań” i „Czekanie po odpowiedzi (Enter / klik)”. BitBomber: wyjaśnienia w quizie ostatniej szansy.

### Naprawiono
- Cień Mgły: walka nie przechodzi już nagle na całą szerokość ekranu po wejściu w listę umiejętności / przedmiotów (gra sama wyłączała opcję „UI walki na szerokość treści”).
- Cień Mgły: przez szafy w ściekach nie da się już przejść.
- Cień Mgły: w mieście nie da się już przejść „przez” krzak przy drzwiach domu obok wejścia do jaskini.
- Cień Mgły: przedmiot użyty w walce (np. mikstura) działa na początku rundy — przed ruchami wrogów, a nie w kolejce wg zręczności.

### Zmieniono
- Edytor pytań w nowym, prostszym układzie: najpierw lista zestawów (przełącznik „w grze”, „Importuj…”, „+ Nowy zestaw”), po kliknięciu zestawu — jego pytania (szukaj, filtr typu, przełącznik „w grze”, typ i trudność ●○ przy pytaniu). Rzadsze akcje w menu „⋯” (zestaw: zmiana nazwy, eksport, włącz / wyłącz wszystkie, usuń; pytanie: edytuj, duplikuj, usuń), dwuklik otwiera edycję, Esc wraca. Wyraźne przyciski i większe okno pytania.
- Cień Mgły: boss z celu głównego jest od razu widoczny na minimapie (duży czerwony znacznik), a cel mówi, gdzie go szukać — „(znacznik na mapie)” albo nazwa mapy, gdy boss został na innej.
- BitBomber: w wyborze zestawu pytań widać nazwę zestawu zamiast nazwy pliku.
- BitBomber: 0.9.1-beta → 1.0.0, commit `3da8652` — boty łatwe i średnie słabsze (da się je pokonać: wolniej reagują i chodzą, rzadziej atakują, przez chwilę nie widzą świeżej bomby), zasięg bomby maks. 5 pól, odpowiedzi po śmierci tylko klawiszami odpowiedzi.
- Cień Mgły: skrzynię strzeżoną przez strażnika w ukrytej komnacie jaskini otwiera tylko klucz (zostawia go strażnik) — wytrych nie działa.
- Cień Mgły: dalej przejdziesz dopiero po pokonaniu strażnika mapy — drzwi z kłódką na polanie, zasypane wyjście z jaskiń (Stary Grzyb), krata do ścieków otwiera się po pokonaniu Matki Nietoperzy.
- Cień Mgły: cel główny podaje poziom bossa, którego trzeba pokonać, i ma osobny krok dla strażnika wyjścia z jaskiń.
- Cień Mgły: poziomy wrogów — na polanie szlamy Lv 1, zielony szlam Lv 3 i boss Lv 5; w jaskiniach najsłabsi wrogowie mają Lv 3–4 (zamiast Lv 1).
- Pytania „Połącz w pary” i z lukami: wybierasz kartę z jednej strony (albo lukę / słowo), a potem tylko z przeciwnej — klawiaturą kursor sam tam przechodzi; wyraźna żółta ramka kursora; Backspace / Delete anuluje wybór albo rozłącza parę / opróżnia lukę; po wstawieniu słowa kursor nie skacze na „Zatwierdź”, póki są puste luki.

## [0.9.14-beta] — 2026-11-05

### Dodano
- Cień Mgły: cel główny widoczny stale na mapie (lewy górny róg), z komunikatem „Nowy cel!” po jego zmianie.
- Cień Mgły: skrzynie i przedmioty (poza niszami) widoczne na minimapie od razu, także w nieodkrytych miejscach.
- Cień Mgły: komunikat serii poprawnych odpowiedzi w walce (3, 5, 10, potem co 5) z aktualną szansą krytyka.
- Cień Mgły: premia złota i XP za pierwsze przejście mapy.
- Cień Mgły: ekran ustawień przy nowej grze (poziom trudności, losowe spotkania, tempo walki, tryb bez quizów) i nowa opcja „Poziom trudności”.
- Cień Mgły: wskazówki samouczka (start, jaskinia, miasto, walka, skrzynia, awans) — można pominąć pojedynczą albo wyłączyć wszystkie (też w Opcjach).

### Zmieniono
- Pytania z wyborem mają losową kolejność odpowiedzi przy każdym zadaniu (nie da się zapamiętać pozycji).
- Cień Mgły: poziom wroga wyświetlany pod stopami.
- BitBomber: 0.9.0-beta → 0.9.1-beta, commit `18f42db` — część power-upów (znaczek ❓) wymaga odpowiedzi na pytanie, nazwa power-upu nad graczem, luźniejszy ruch (mniej przyciągania do kratek), naprawione ładowanie motywu UI.

## [0.9.13.2-beta] — 2026-11-03

### Zmieniono
- Cień Mgły: postacie z cieniowaniem i detalami — bryła, kolorowy kontur, kosmyki włosów, fałdy szat, gwiazdki na kapeluszu maga.

## [0.9.13.1-beta] — 2026-11-03

### Dodano
- Pasek postępu i komunikat przy pobieraniu nowej wersji gry.

### Naprawiono
- Cień Mgły: styl pasków „Gradientowe skośne” wyświetlał się jako jednolity kolor.

## [0.9.13-beta] — 2026-11-02

### Dodano
- Automatyczna aktualizacja całej gry: nowa wersja exe pobiera się w tle i uruchamia przy następnym starcie — bez ręcznego pobierania.

### Zmieniono
- Link „pobierz” prowadzi do pliku gry na GitHubie (bez Mega).

## [0.9.12-beta] — 2026-11-02

### Zmieniono
- Cień Mgły: trafienia jak w RPG Makerze (FNaFB) — atak prawie zawsze trafia, a zła odpowiedź osłabia cios o połowę; seria dobrych odpowiedzi zwiększa szansę na krytyk.
- Cień Mgły: uniki zależą od zwinności (AGI) — dotyczy wrogów i drużyny; umiejętności magiczne nie dają się uniknąć.

### Dodano
- Pad: prawa gałka przewija długie listy i teksty; lista podąża za zaznaczeniem.
- Pad: po zmianie zakładki opcji (LB / RB) zaznaczenie na pierwszym elemencie.

## [0.9.11-beta] — 2026-11-02

### Dodano
- Obsługa pada w menu: gałka i krzyżak przesuwają zaznaczenie o jedno pole, A zatwierdza, B wraca, LB / RB zmieniają zakładki opcji.
- Przytrzymanie kierunku (gałka, krzyżak, strzałki, WASD) przez 1 s przewija listę.
- Cień Mgły: klawiatura ekranowa przy wpisywaniu imienia (przycisk „Klawiatura” albo Y na padzie).
- Cień Mgły: ruch gałką w dowolnym kierunku.
- Cień Mgły: poziom nad przeciwnikami — pomarańczowy, gdy wróg jest silniejszy, czerwony, gdy dużo silniejszy; bossowie z dopiskiem.
- Cień Mgły: opcje trudności — wersje statystyk zwykłych wrogów i bossów do wyboru albo własne wartości (Opcje → Motyw).
- Cień Mgły: barierki na tle walki w ściekach zasłaniają przeciwników.
- Aktualizacje na Androidzie.

### Zmieniono
- Cień Mgły: sprzęt w skrzyniach ścieków, częściej w skrzyniach jaskiń i miasta; beczki dają mniej przedmiotów.
- Kliknięcia słychać we wszystkich podmenu.
- Wersja Cienia Mgły w menu zgodna z wersją gry.
- Aktualizator trzyma tylko najnowszą paczkę.
- Opcje: ustawienia Cienia Mgły w osobnej zakładce modułu; zakładka Motyw tylko z ustawieniami wyglądu i ukryta, gdy ich brak.
- Okno „Co nowego” szersze, z odstępami między punktami.
- Cień Mgły: przedmioty i skrzynie głębiej w niszach.

### Naprawiono
- Muzyka lokacji wraca po walce.
- Cień Mgły: postać przy kanale w ściekach nie chowa się za barierką.
- Cień Mgły: efekt podwyższenia pokoju nie znika przy ścianach.
- Cień Mgły: ciemność za krawędzią mapy sięga dalej — nie widać końca świata przy brzegu.
- Przycisk aktualizacji w menu da się wybrać padem.

## [0.9.9.3-beta] — 2026-10-30

### Dodano
- Cień Mgły: cel główny fabuły w dzienniku (Pauza → Zadania).
- Cień Mgły: „schodki” poziomów — na początku zakresu poziomów mapy awans tani, pod koniec coraz droższy; na kolejnej mapie znów szybko. XP za wrogów bez zmian.

### Naprawiono
- Cień Mgły: Esc / wstecz zamyka pełną minimapę zamiast otwierać pauzę.
- Tłumaczenia: licznik czasu w quizie, ekran końca gry, napisy walki, okno skrzyni, ekran ładowania (EN).

## [0.9.9.2-beta] — 2026-10-30

### Zmieniono
- Okno „Co nowego”: nieprzezroczyste tło

## [0.9.9.1-beta] — 2026-10-30

### Dodano
- Okno „Co nowego” po aktualizacji — lista zmian nowej wersji.

### Zmieniono
- Komunikat o pobranej aktualizacji widoczny i klikalny (uruchamia grę ponownie).

## [0.9.9-beta] — 2026-10-30

### Dodano
- Automatyczne aktualizacje: gra sama pobiera poprawki, a o nowej wersji informuje w menu głównym.
- Okno „Co nowego” po aktualizacji.
- Obsługa pada (Xbox): ruch, interakcja, bieg, menu, zakładki, minimapa.
- Menu główne: tło z paralaksą i muzyka; edytor pytań: przycisk „Szablon JSON”.
- Cień Mgły: opcja „Tempo walki”, przyspieszanie walki biegiem (Shift / X), skrzynie z łupem w mieście.

### Zmieniono
- Cień Mgły: szybszy początek (mniej XP na niskich poziomach, więcej za wrogów), mniej dukatów.
- Cień Mgły: sklep z wyborem ilości; ekwipunek tylko dla pasujących klas, opis „Dla: …” i porównanie statystyk.
- Cień Mgły: towarzysze dołączają na własnym poziomie; słabsze umiejętności bossów.
- Beczki nie dają dwa razy tego samego przedmiotu.

### Naprawiono
- Cień Mgły: SP drużyny nie spadało (zawsze 100); odtrutka nie działała w wyeksportowanej grze.
- Cień Mgły: znikający pas drużyny w walce; winieta zatrucia w walce.
- Po wyjściu z modułu menu główne zostawało z czcionką modułu.

## [0.9.7-beta] — 2026-10-29

Cień Mgły 0.9.7-beta (zapis pozycji, trwała śmierć wrogów, bez pauzy w walce, klawisze, balans), BitBomber bez zmian.

### Zmieniono
- Wszystkie klawisze gry zmienialne w Opcje → Sterowanie: nowe akcje zatwierdź / wróć (Z / X), odpowiedzi 1–4,
  zakładki (Q / E), mapa i zoom (M, = / -); panel quizu korzysta z akcji (Enter, spacja, Esc i strzałki działają zawsze).
- Nazwy klawiszy numerycznych w Sterowaniu („Num 1” zamiast „End” przy wyłączonym NumLocku), „=” / „-”.

### Naprawiono
- Skala UI wracała po restarcie mimo „Zastosuj” i „Zatwierdź” (zapis szedł przed ustawieniem skali); skala działa
  i zapisuje się od razu po wyborze.

## [0.9.6-beta] — 2026-10-29

Cień Mgły 0.9.6-beta (poprawki z testów: ekran śmierci, pauza, balans, ekwipunek, losowe spotkania), BitBomber bez zmian.

### Dodano
- Skala UI 1,25 („Średnie”); zapisany wybór „Duże” / „4K” przenosi się bez zmian.

### Zmieniono
- Opcje: zakładki przewijane, okno ma stałą wysokość przy każdej skali (wcześniej zakładki zmieniały jego rozmiar).
- Quiz: pytania z lukami z klawiatury; najechanie myszą po odpowiedzi nie kasuje podświetlenia wyniku.

### Naprawiono
- Opcje → Dźwięk: font grup efektów (interfejs, walka, otoczenie) nie skalował się ze skalą UI.

## [0.9.5-beta] — 2026-10-29

Cień Mgły 0.9.5-beta (słabszy boss samouczka, wrogowie nad UI walki), BitBomber bez zmian.

## [0.9.4-beta] — 2026-10-29

Cień Mgły 0.9.4-beta, BitBomber bez zmian.

### Zmieniono
- Ikona aplikacji w eksporcie Windows; utwory w `music_tracks.json` (bez `world_map`, inne przypisania `cave` / `castle`).
- Usunięte szczegółowe scenariusz i formularz ewaluacji etapu 2.

## [0.9.3-beta] — 2026-10-29

Cień Mgły 0.9.3-beta, BitBomber bez zmian.

### Dodano
- Ekran „Autorzy” w menu głównym: credits hosta i modułów (pole `credits` w manifeście).

## [0.9.0-beta] — 2026-10-29

Cień Mgły 0.9.0-beta (CienMgly 2caf7a2e, tag v0.9.0-beta), BitBomber 0.9.0-beta. Eksport na Androida (preset, podpis wydania lokalnie).

### Dodano
- Opcje → Dźwięk: osobne suwaki grup efektów pod „Efekty dźwiękowe” — interfejs, walka, otoczenie. Szyny `SFX_UI`,
  `SFX_Combat`, `SFX_Env` wysyłają do `SFX` (główny suwak skaluje wszystkie); `AudioService.play_sfx_by_name` wybiera
  grupę wg nazwy dźwięku albo parametru `bus`, `play_sfx` przyjmuje szynę (domyślnie `SFX`, np. BitBomber).
- Menu deweloperskie → Drużyna: usuwanie towarzyszy (pojedynczo albo wszystkich).
- Menu deweloperskie → „🥚 Easter eggi imion”: przełącznik odsłaniający ukryte opcje ekranu imienia w Cieniu Mgły
  (`CheatService.name_eggs_revealed`).
- Preset eksportu „Windows Desktop” (`export_presets.cfg`, w repo): jeden plik `build/windows/ArtefaktWiedzy.exe`
  (~340 MB, paczka wbudowana) bez folderów roboczych, testów i narzędzi; wersja pliku Windows `0.8.0.0`.

### Naprawiono
- Quiz: pytania z kafelkami pokazywały zdanie z lukami dwa razy (nad paskiem czasu i w wierszu luk) — wczytywanie
  wpisuje zdanie do treści pytania, więc wcześniejsza poprawka nie działała; teraz nad lukami polecenie „Uzupełnij luki
  kafelkami”. Pary bez treści: „Połącz w pary” w bieżącym języku zamiast stałego „Dopasuj elementy.”.
- Brakujące polskie znaki w menu głównym, oknie opcji i podpowiedziach quizu („Wybierz moduł”, „Wyjście”,
  „Rozdzielczość”, „Głośność ogólna” itd.).

### Moduły
- Cień Mgły: commit `267d98fa` — wyjście ze ścieków zamknięte do pokonania bossa, drabiny przejść zawsze przy ścianie,
  koniec gry po wyjściu ze ścieków na cmentarzysko (nie po bossie), poprawka łupu wrogów bez tabeli, wrogowie
  dochodzą do celu poza siatką nawigacji, imię bohatera przy nowej grze (z easter eggami).

## [0.8.0-alpha] — 2026-10-24

Pierwsza wersjonowana Alpha — punkt odniesienia (wcześniej zastępcze „v0.1-dev”). Opisuje stan platformy, nie zmiany
względem poprzedniego wydania.

### Platforma
- Wykrywanie modułów z `module_manifest.json`, uruchamianie embedded z ekranem przejścia i powrotem do menu.
- Wspólne serwisy: quizy (namespace per moduł), ustawienia globalne i per moduł, audio, skala UI, okno, tłumaczenia PL / EN.
- Okno opcji: obraz, dźwięk, język, sterowanie (zmiana klawiszy, opcje modułów z manifestu), pytania.
- Edytor pytań w menu głównym: zestawy, 5 typów pytań, import / eksport JSON, nadpisywanie wbudowanych zestawów,
  wybór aktywnych pytań.
- Sesja modułu w obie strony: konfiguracja do modułu (`session_config`), wynik z modułu (`finish_session`),
  historia `SessionResults` („Ostatnio: …” przy module w menu).
- Wersje w menu: platforma (prawy dolny róg) i każdy moduł (przycisk modułu) — z `project.godot` i manifestów.

### Moduły w tym wydaniu
- Cień Mgły `0.8.0-alpha`, commit `7e55c84e` (Alpha — miasto w budowie).
- BitBomber `0.9.0-beta`, commit `37b52ab` (Beta — zakres gry meczowej kompletny).

### Znane ograniczenia
- Paczka jest w Alphie, bo zawiera Cień Mgły w Alphie; platforma sama jest gotowa do testów (etap 1 ewaluacji:
  platforma + edytor pytań + BitBomber; scenariusze w notatkach prywatnych).
- Assety są w prywatnym submodule — publicznie dostępny jest tylko zbudowany plik wykonywalny.
