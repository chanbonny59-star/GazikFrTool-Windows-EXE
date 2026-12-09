# GazikFrTool — Aplikacja na komputer (PC)

Ten pakiet zawiera kompletny projekt aplikacji desktopowej **GazikFrTool** (w oparciu o **Electron** i **Node.js**), dzięki czemu uruchamia się jako osobne okno programu na komputerze — podobnie do gier i aplikacji takich jak *Rocket League* (bez otwierania w zwykłej karcie przeglądarki).

## Jak uruchomić aplikację na komputerze?

1. Zainstaluj **Node.js** (wersja LTS) ze strony [nodejs.org](https://nodejs.org/).
2. Wypakuj to archiwum ZIP do folderu na komputerze.
3. Otwórz terminal / wiersz poleceń w tym folderze i wpisz:

```bash
npm install
npm start
```

## Jak zbudować plik instalacyjny / `.exe` (Windows)?

W tym samym folderze uruchom:

```bash
npm run build-win
```

Gotowy instalator oraz wersja przenośna pojawią się w folderze `dist/`.
