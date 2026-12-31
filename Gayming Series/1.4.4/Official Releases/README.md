# Opiera Gayming Siries.

> **Wersja:** 1.4.4 (Official Release — 26.09.2026)

## Co nowego w wersji 1.4.4?

Duża aktualizacja interfejsu użytkownika (UI), obsługi kart, plików oraz panelu bocznego.

### Dodane.
* **Szybki start:** Krótszy ekran powitalny (splash) oraz optymalizacja flag Chromium (akceleracja GPU, równoległe pobieranie).
* **Odświeżony interfejs:** Dodano cyjanowy kontur UI (`#00d4ff`) oraz większe ikony na pasku (~24×24 zamiast ~14×14, zestaw 24 ikon PNG 256×256).
* **Zarządzanie kartami:** Zamykanie pojedynczej karty przyciskiem X nie zamyka już całego programu ani pozostałych kart (zamknięcie ostatniej otwiera nową kartę startową).
* **Tryb pełnoekranowy z potwierdzeniem:** Po wybraniu potwierdzenia aktywowany jest pełny ekran z paskiem tytułu oraz przyciskiem zamknięcia.
* **Narzędzia i okna dialogowe w kartach:** Kalkulator, Pinboard, Rozszerzenia, Słownik oraz inne narzędzia otwierają się teraz jako karty wewnątrz przeglądarki.
* **Obsługa plików i aplikacji w karcie:** Możliwość uruchamiania plików `.exe` bezpośrednio w wewnętrznej karcie (z osobną opcją uruchomienia w systemie), wbudowany sandbox Scratch (`.sb3`, `.sb2`, `.sb` przez TurboWarp) oraz rozszerzone wsparcie dla obrazów, dokumentów, PDF, mediów i kodu.
* **Edytor graficzny PNG/WebP:** Obsługa zapisu z przezroczystością oraz specjalnych trybów kolorów (`#INV`, `#CLR`).
* **YouTube i Picture-in-Picture:** Dedykowana obsługa serwisu YouTube (niezależnie od YouTube Music) wraz z trybem PiP / mini podglądem.
* **Komunikatory w panelu bocznym:** Szybki dostęp do Discorda, Twitcha, WhatsAppa, Telegrama, Instagrama, X oraz TikToka.
* **Nowe wbudowane narzędzia:** Wyszukiwarka otwartych kart (Tab Search), wymuszanie ciemnego motywu na stronach (Force Dark), szybkie czyszczenie pamięci podręcznej (Cleaner), Pinboard, tryb czytania (Reader) oraz katalog rozszerzeń / Chrome Web Store.
* **Wielojęzyczność i słownik programistyczny:** Dodano pełne tłumaczenie interfejsu (PL / EN / RU) oraz słownik programistyczny (pojedyncze kliknięcie wyświetla opis, podwójne otwiera okno z kodem).

### Zmienione.
* **Czas uruchamiania:** Skrócono ekran startowy z ~1,5–2,5 s do ~0,45 s.
* **Zachowanie przy zamykaniu kart:** Zawsze pozostaje co najmniej jedna aktywna karta, co eliminuje przypadkowe zamknięcie programu.
* **Uruchamianie plików `.exe`:** Domyślne otwieranie w karcie wewnętrznej zamiast wymuszania osobnego procesu systemowego (opcja systemowa pozostała dostępna osobno).
* **Układ okien:** Większość okien dialogowych została przeniesiona do wygodnego widoku kart.

### Usunięte.
* **Weryfikacja wieku przez zdjęcie dokumentu:** Usunito wymóg przesyłania zdjęcia dowodu tożsamości 18+ na rzecz lokalnego oświadczenia lub pustej strony.

---

## Instalacja (PL).

Ze względu na limit rozmiaru plików na platformie GitHub (25 MB), instalator został podzielony na 7 części jako archiwum samorozpakowujące. **Nie potrzebujesz żadnych dodatkowych programów (takich jak 7-Zip czy WinRAR), aby go wypakować.**

1. **Pobierz wszystkie 7 plików instalatora** z tego folderu do jednego, wspólnego katalogu na swoim komputerze:
   * `OpieraGaymingSiries-SetupSFX.exe`
   * `OpieraGaymingSiries-SetupSFX.7z.001`
   * `OpieraGaymingSiries-SetupSFX.7z.002`
   * `OpieraGaymingSiries-SetupSFX.7z.003`
   * `OpieraGaymingSiries-SetupSFX.7z.004`
   * `OpieraGaymingSiries-SetupSFX.7z.005`
   * `OpieraGaymingSiries-SetupSFX.7z.006`
2. Upewnij się, że wszystkie pliki znajdują się obok siebie w tym samym folderze i żaden z nich nie zmienił nazwy podczas pobierania.
3. Uruchom dwuklikiem plik **`OpieraGaymingSiries-SetupSFX.exe`**.
4. W oknie, które się pojawi, kliknij przycisk **Extract** (Wypakuj).
5. Po zakończeniu rozpakowywania w tym samym folderze pojawi się właściwy instalator: **`OpieraGaymingSiries-Setup.exe`**. Uruchom go, aby zainstalować program.

> **Uwaga (Windows SmartScreen):** Ponieważ instalator pochodzi z serwisu GitHub i nie posiada płatnego podpisu cyfrowego, system Windows może wyświetlić komunikat *„System Windows ochronił ten komputer”*. Aby kontynuować, kliknij **Więcej informacji**, a następnie **Uruchom mimo to**.

---

## What's new in v1.4.4? (EN).

> **Version:** 1.4.4 (Official Release — 26.09.2026)

Major update featuring UI improvements, enhanced tab management, expanded file handling, and new sidebar integrations.

### Added.
* **Fast Startup:** Shorter splash screen and Chromium flag optimizations (GPU acceleration, parallel downloads).
* **Refreshed UI:** Added a cyan UI outline (`#00d4ff`) and larger toolbar icons (~24×24 instead of ~14×14, 24× PNG 256×256 icon set).
* **Single Tab Closing:** Clicking X on a tab closes only that tab instead of the entire application (closing the last tab opens a fresh home tab).
* **Fullscreen Confirmation:** Activating fullscreen now prompts for confirmation and includes a title bar with a close button.
* **Dialogs as Tabs:** Calculator, Pinboard, Extensions, Dictionary, and other utilities now open directly as internal browser tabs.
* **In-Tab File & App Execution:** Run `.exe` files inside an internal tab (with a separate system launch option), built-in Scratch sandbox (`.sb3`, `.sb2`, `.sb` via TurboWarp), and expanded support for images, documents, PDFs, media, and code files.
* **PNG/WebP Image Editor:** Added transparency export support and custom color modes (`#INV`, `#CLR`).
* **YouTube & Picture-in-Picture:** Dedicated YouTube integration (separate from YouTube Music) with PiP / mini-preview support.
* **Sidebar Messengers:** Quick access to Discord, Twitch, WhatsApp, Telegram, Instagram, X, and TikTok.
* **New Built-in Tools:** Tab Search, Force Dark CSS mode, Cache Cleaner, Pinboard, Reader mode, and an Extensions / Chrome Web Store directory.
* **Multi-language UI & Developer Dictionary:** Added full UI localization (PL / EN / RU) and a built-in programming dictionary (single click for description, double click for code window).

### Changed.
* **Startup Speed:** Reduced splash screen duration from ~1.5–2.5 s to ~0.45 s.
* **Last Tab Behavior:** At least one tab always remains open, preventing accidental application exits.
* **Executable Handling:** `.exe` files now open in an internal tab by default rather than spawning a separate OS process (system option remains available separately).
* **Dialog Layout:** Most standalone dialog windows have been converted into integrated tabs.

### Removed.
* **18+ ID Photo Requirement:** Removed the ID photo upload check in favor of a local age declaration or blank page.

---

## Installation (EN).

Due to GitHub's 25 MB file size limit, the installer has been split into 7 parts as a self-extracting archive. **You do not need any third-party software (like 7-Zip or WinRAR) to extract it.**

1. **Download all 7 installer files** from this folder into the same directory on your computer:
   * `OpieraGaymingSiries-SetupSFX.exe`
   * `OpieraGaymingSiries-SetupSFX.7z.001`
   * `OpieraGaymingSiries-SetupSFX.7z.002`
   * `OpieraGaymingSiries-SetupSFX.7z.003`
   * `OpieraGaymingSiries-SetupSFX.7z.004`
   * `OpieraGaymingSiries-SetupSFX.7z.005`
   * `OpieraGaymingSiries-SetupSFX.7z.006`
2. Make sure all files are located in the exact same folder and none of them were renamed during download.
3. Double-click **`OpieraGaymingSiries-SetupSFX.exe`**.
4. In the pop-up window, click **Extract**.
5. Once extraction is complete, the main installer **`OpieraGaymingSiries-Setup.exe`** will appear in the folder. Run it to install the application.

> **Note (Windows SmartScreen):** Because this installer is downloaded from GitHub and does not have a paid digital signature, Windows may display a *"Windows protected your PC"* popup. To proceed, click **More info**, and then **Run anyway**.
