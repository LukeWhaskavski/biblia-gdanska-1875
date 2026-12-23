## Instrukcja instalacji

### MyBible (Android / iOS)

#### Metoda zalecana — przez dodatkowy rejestr modułów (Android 5.5.0+)
Pozwala na instalację bezpośrednio z poziomu aplikacji oraz automatyczne pobieranie przyszłych aktualizacji:
1. Skopiuj link do rejestru modułów:
   ```text
   https://raw.githubusercontent.com/LukeWhaskavski/biblia-gdanska-1875/main/mybible/BG1875.registry.json
   ```
2. W aplikacji **MyBible** otwórz okno **Moduły**, przejdź do sekcji dodatkowych rejestrów modułów *(menu → Dodatkowe rejestry modułów)*, kliknij znak plusa i dodaj skopiowany adres URL.
3. Wróć do listy modułów i pobierz przekład **BG1875** tak jak każdy inny moduł w MyBible.
4. *(Opcjonalnie)* Włącz automatyczne aktualizowanie modułów w ustawieniach MyBible, aby kolejne poprawki pobierały się same.

#### Instalacja ręczna (iOS oraz starsze wersje Androida)
1. [Pobierz](https://github.com/LukeWhaskavski/biblia-gdanska-1875/releases) oba pliki: `BG1875.SQLite3` oraz `BG1875.commentaries.SQLite3`.
2. **Android:**
   * Kliknij pobrane pliki w menedżerze plików telefonu i wybierz otwarcie za pomocą aplikacji **MyBible** *(lub użyj opcji importu modułu z poziomu menu **Moduły** w samej aplikacji)*.
   * Alternatywnie skopiuj oba pliki bezpośrednio do folderu aplikacji `MyBible` w pamięci urządzenia (w starszych wersjach Androida katalog `MyBible/`, w nowszych `Android/data/ua.mybible/files/MyBible/`).
3. **iOS (iPhone / iPad):**
   * W systemowej aplikacji **Pliki** przenieś oba pobrane pliki do folderu **Na moim iPhonie → MyBible** (lub użyj opcji **Udostępnij → MyBible**).
4. Jeśli moduł nie pojawi się od razu, uruchom ponownie aplikację MyBible i wybierz przekład **BG1875**.

### mySword (Android)
1. [Pobierz](https://github.com/LukeWhaskavski/biblia-gdanska-1875/releases) plik `BG1875.bbl.mybible`.
2. Skopiuj go do folderu z przekładami Biblii w pamięci telefonu: `mysword/bibles/` *(w nowszych wersjach Androida folder może znajdować się w `Android/data/com.riversoft.android.mysword/files/bibles/` lub można go zaimportować bezpośrednio z poziomu aplikacji)*.
3. Uruchom ponownie aplikację mySword i wybierz **BG1875** z listy dostępnych przekładów.

### SWORD (AndBible, Xiphos, BibleTime, PocketSword i inne)
1. [Pobierz](https://github.com/LukeWhaskavski/biblia-gdanska-1875/releases) plik `BG1875.zip`.
2. **Instalacja bezpośrednia:** część aplikacji (np. BibleTime, Xiphos, AndBible) pozwala w menedżerze modułów wskazać bezpośrednio pobrany plik `.zip` lub rozpakowany folder lokalny jako źródło instalacji.
3. **Instalacja ręczna:** rozpakuj zawartość archiwum `.zip` (foldery `mods.d` i `modules`) bezpośrednio do katalogu SWORD na swoim urządzeniu:
   * **Windows:** `%APPDATA%\Sword\`
   * **Linux / macOS:** `~/.sword/` *(lub `~/Library/Application Support/Sword/` na macOS w zależności od aplikacji)*
   * **Android (np. AndBible):** katalog danych aplikacji (zazwyczaj `Android/data/net.bible.android.activity/files/`)
4. Uruchom ponownie aplikację i wybierz przekład **BG1875**.