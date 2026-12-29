# Git Klient

## Polski

Git Klient to dostępna z klawiatury aplikacja dla Windows, która pobiera pliki
z najnowszego publicznego wydania projektu na GitHubie. Wklej link do
repozytorium, pobierz sugerowany plik albo wybierz dowolny plik z listy,
również APK. Program współpracuje z czytnikiem ekranu NVDA.

Instalator znajdziesz w sekcji **Releases**. Obsługuje Windows 10 lub nowszy
na komputerach zgodnych z x64. Pozwala wybrać folder, utworzyć skrót na
pulpicie i uruchomić program po instalacji. Tworzy także skrót w menu Start.

Interfejs programu jest po polsku. Pobrane pliki nie są uruchamiane
automatycznie. Pobieraj programy tylko z zaufanych repozytoriów.

## English

Git Klient is a keyboard and screen reader friendly Windows app for
downloading files from the latest public GitHub release. Paste a repository
link, download the suggested file, or choose any release asset, including
APKs. It is designed to work with NVDA.

Find the installer under **Releases**. It supports Windows 10 or later on
x64-compatible PCs. Setup lets you choose the installation folder, create an
optional desktop shortcut, and launch the app when installation finishes.
It also creates a Start menu shortcut.

The app interface is currently in Polish. Downloaded files are not run
automatically. Only download software from repositories you trust.

## Wydania / Releases

Najnowsze wydanie / Latest release: **v0.2.2**.

Pliki wydania / Release assets:

- `GitKlient-0.2.2-Setup.exe` — instalator / installer;
- `GitKlient-0.2.2-Setup.sha256.txt` — suma kontrolna / checksum.

SHA-256 instalatora / Installer SHA-256:

`24F7C10329848654B823D89C5E20C858C2C076158D8E4A55C046DDBD1275B641`

Instalator nie jest podpisany cyfrowo, więc Windows SmartScreen może pokazać
ostrzeżenie. The installer is not digitally signed, so Windows SmartScreen
may display a warning.

Kod źródłowy nie jest częścią tego repozytorium. Kod w instalatorze jest
obfuskowany, co utrudnia dekompilację, ale jej nie uniemożliwia.
The source code is not included in this repository. The app code in the
installer is obfuscated, which makes decompilation harder but cannot prevent it.

Plik `latest.json` opisuje pakiet wydania i jego sumę SHA-256. Program nie
sprawdza obecnie aktualizacji automatycznie.
The `latest.json` file describes the release package and its SHA-256 checksum.
The app does not currently check for updates automatically.
