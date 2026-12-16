# Watchlist

Eigene Watchlist mit Live-Kursen und TradingView-Chart. Es ist eine einzige Datei (`index.html`) und läuft auf GitHub Pages.

- **Symbol hinzufügen:** oben eintippen im Format `BÖRSE:KÜRZEL`, z. B. `NASDAQ:AAPL`, `XETR:SAP`, `EURONEXT:ASML`, `LSE:GAW`
- **Chart öffnen:** auf eine Zeile in der Liste klicken
- **Sortieren / löschen:** Maus über die Zeile, dann ▲ ▼ ✕
- **Viele auf einmal:** „Liste bearbeiten“ (ein Symbol pro Zeile)
- **Auf anderem Gerät:** „Link kopieren“ und als Lesezeichen speichern, die Liste steckt im Link

Daten: TradingView-Widgets. Je nach Börse sind sie Echtzeit oder etwa 15 Minuten verzögert.

## Value-Seite (`/value/`)

Zeigt für jede Aktie, **welches Wachstum der aktuelle Kurs unterstellt** – und vergleicht das mit dem Wachstum, das die Firma tatsächlich geliefert hat. Inklusive Datenprüfungen (passt die Methode, sind die Zahlen vollständig, stimmen sie mit den offiziellen SEC-Zahlen überein).

- **Aktie hinzufügen / entfernen:** Auf der Seite „+ ADD“ bzw. „×“ klicken → GitHub öffnet ein ausgefülltes Formular → grünen „Create“-Knopf drücken. Nach ca. 3 Minuten ist die Seite aktualisiert. Nur Formulare vom Repo-Besitzer werden ausgeführt.
- **Liste direkt bearbeiten:** alternativ `value/tickers.txt` (ein Yahoo-Symbol pro Zeile).
- **Aktualisierung:** Kurse alle 30 Minuten werktags (ca. 07:00–22:30), Firmenzahlen jede Nacht. Manuell: Reiter „Actions“ → „Value page data“ → „Run workflow“.
- **Daten:** Yahoo Finance (inoffiziell, kostenlos), SEC EDGAR als Gegenprüfung für US-Firmen. Keine API-Schlüssel nötig.
