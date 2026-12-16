# Półkownik – ustalenia dla Claude

Aplikacja „Półkownik” liczy położenie otworów pod podpórki półek w bokach szafek (Pracownia Stolarska Maciej Łagun).
Cała aplikacja to jeden plik: `app/src/main/assets/index.html`. Ten sam plik działa w przeglądarce
i w aplikacji na Androida (powłoka WebView w Javie). Zostajemy przy WebView, bez przepisywania na natywne.

## Sposób pracy

- Zmiany najpierw w wersji testowej (artefakt „Półkownik test” na claude.ai), nie w repozytorium.
- Dopiero na hasło użytkownika „wysyłaj”: zmiany do `index.html`, podbić **razem**
  `versionCode` i `versionName` w `app/build.gradle.kts` oraz numer w stopce (`<span id="ver">`),
  commit, push na `main`. GitHub Actions buduje APK i publikuje go w Releases → „najnowsza”.
- Ostatnio wydana wersja: 10.1 (versionCode 76). Następne wydanie: 10.2 (versionCode 77).
- Przed każdą większą zmianą krótko opisać plan i poczekać na zgodę.
- Język interfejsu i rozmowy: polski. Użytkownik buduje szafki zawsze z płyty 18 mm.

## Wygląd (od wersji 10.0)

- Kolory z ikony aplikacji: pomarańcz #E4572E / #C9471F na ciepłych szarościach. Pomarańczowe jest tylko to,
  co się ustawia albo wierci; zielone – „wszystko się zgadza”. Motyw jasny i ciemny, do tego styl techniczny.
- Na górze przełącznik Zwykłe / Stół RC (dotyczy całej aplikacji). Pod nim wysokość boku i liczba półek,
  reszta ustawień jako przyciski z wartością („Płyta 18”, „Bez cokołu”…), które rozwijają panel.
- Ciemna karta wyniku zaraz pod polami; lista półek od góry szafki (jak na rysunku); pasek wyniku na dole
  pojawia się, gdy karta wyniku zniknie z ekranu.
- Stół RC: tryb „Wierć krok po kroku” na pełnym ekranie, jeden ekran na półkę z trzema otworami do odhaczenia (ekran nie gaśnie, wibracja przy kroku,
  w APK przez `AndroidShare.keepScreenOn` / `AndroidShare.vibrate`). Systemowe „Wstecz” woła `window.polkBack()`.
- Makiety: artefakt „Półkownik – propozycja nowego wyglądu” (kanwa Design).

## Stół RC System (zakładka „Stół RC” w karcie „Wiercenie”)

Stół wiertarski rcsystem.pl/stol. Wiertło fi 5, pin fi 5.
**Pozycjoner** (tak go nazywamy, nie „element”) jeździ po skali i ma 3 otwory na pin co 32 mm.

- Skala: odczyt = odległość od krawędzi pinu w otworze 1 pozycjonera do osi wiertła.
  Zakres ustawienia 90–700 mm (opis na skali w cm, noniusz do 0,1 mm). Domyślna dokładność w programie: 0,5 mm.
- Pozycjoner ustawia się **raz** na całą formatkę.
- 3 otwory na półkę: półka 1 – krawędź boku kolejno o pin w otworze 1, 2, 3 pozycjonera.
  Każda następna półka – pin w środkowym otworze pozycjonera, wpinany kolejno w 1., 2., 3. otwór poprzedniej półki.
- Krok między półkami = odczyt + 32 + 2,5 = **odczyt + 34,5**.
- Półka stoi standardowo na środkowym otworze trójki. Przy dnie między bokami z płyty tej samej grubości
  co półki, bez cokołu, wszystkie prześwity wychodzą równe.
- Wzór (płyta 18 mm, wieńce między bokami): `Odczyt = (H_boku − 18) / (L_półek + 1) − 34,5`,
  otwory półki Nr: `Nr×Krok − 34,5`, `Nr×Krok − 2,5`, `Nr×Krok + 29,5`.
- Przy cokole / dnie nakładanym program porównuje wiercenie od dolnej i od górnej krawędzi i wybiera równiejsze.
- Użytkownik **odrzucił**: ręczny wybór krawędzi oraz automatyczny wybór otworu trójki, na którym stoi półka.
- Rysunek boku, dolny pasek i PDF pokazują wymiary zgodnie z aktywną zakładką (Zwykłe / Stół RC).
