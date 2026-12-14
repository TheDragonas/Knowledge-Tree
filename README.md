# KnowledgeTree

Ein Notizprogramm im Stil von OneNote – Notizbücher, Abschnitte und Seiten mit frei platzierbaren Textfeldern, Bildern
und Zeichnungen – ergänzt um Seitenlinks, Tags und ein Wissensnetz. Dazu Office-Seiten, die Word-, Excel- und
PowerPoint-Dateien ohne Microsoft Office öffnen und bearbeiten. Erweiterbar über Addons.

Version **2.02** · by TheDragonas · läuft als Windows-Programm oder als einzelne Webseite im Browser.

## Funktionen

- **Notizbuch wie OneNote:** Notizbücher → Abschnittsgruppen → Abschnitte → Seiten und Unterseiten; Klick auf freie
  Fläche legt ein Textfeld an; Menüband mit Datei, Start, Einfügen, Zeichnen, Anordnen, Verbindungen, Überprüfen,
  Ansicht, Addons.
- **Freiform-Seiten:** Textfelder, Bilder, Pakete, Tabellen mit Formeln, Diagramme, Formeln (LaTeX-ähnlich),
  Freihand-Zeichnen mit Formerkennung, Objekte drehen und sperren („Locked“).
- **Wissensnetz:** Felder mit Verbindungen verknüpfen (Knowledge Tree), Seitenlinks `[[…]]`, `#Tags`.
- **Office-Seiten** – Document (Word), Sheets (Excel), Canvas (PowerPoint):
  - `.docx/.xlsx/.pptx` (auch Makro- und Vorlagenvarianten) werden direkt geöffnet; `.doc`, `.xls`, `.ppt`, OpenDocument,
    RTF, CSV, TXT, Markdown werden ins aktuelle Format umgewandelt, das Original bleibt im Notizbuch.
  - Unverändert gespeichert = byte-gleiche Datei. Beim Speichern werden nur die geänderten XML-Teile neu geschrieben.
  - Jede geänderte Datei wird vor dem Ausliefern neu eingelesen und geprüft.
  - VBA bleibt in der Datei, wird aber nie ausgeführt; eigene Makros in JavaScript.
  - Details: [docs/OFFICE_KOMPATIBILITAET.md](docs/OFFICE_KOMPATIBILITAET.md)
- **Import/Export:** OneNote-Dateien lesen (`.one`, `.onepkg`) und schreiben (Beta); Export als PDF, Webseite (HTML),
  KnowledgeTree-Datei (ZIP, interaktive `.html`, `.json`) und OneNote.
- **Sicherung:** automatisches Speichern, Rückgängig/Wiederholen (100 Schritte), Papierkorb, Backups wie bei OneNote
  (Ordner je Notizbuch, Datei je Abschnitt), auf Wunsch beim Schliessen im Hintergrund.
- **Rechtschreibung:** Hunspell-Wörterbücher (`.aff`/`.dic`, LibreOffice-`.oxt`), Grammatik-Hinweise, eigene Schriften.

## Starten

### Windows-Programm

1. `KnowledgeTree-<Version>-Windows.zip` entpacken.
2. `KnowledgeTree.exe` doppelklicken. Beim ersten Start entstehen daneben die Ordner `Saves\`, `Cache\` und `Addons\`
   sowie eine `LIESMICH.txt`.

Öffnet sich kein Fenster (WebView2 fehlt), `KnowledgeTree im Browser starten.bat` verwenden – das Programm läuft dann im
Standardbrowser.

| Ordner | Inhalt |
|---|---|
| `Saves\` | **deine Daten**: Gruppen = Ordner, Seiten = `.seite.json`, Bilder in `_Bilder` des Abschnitts |
| `Cache\` | Verlauf, Fensterzustand, Papierkorb, Backups, Log – darf gelöscht werden |
| `Addons\` | Erweiterungen (`*.js`) |

Update: nur `KnowledgeTree.exe` im bestehenden Ordner ersetzen – `Saves\` bleibt.

Schalter: `--browser` (Standardbrowser statt Fenster), `--edge` (Edge/Chrome-Fenster statt WebView2);
nur für Tests: `--nowindow`, `--port`, `--dir`, `--token`.

### Im Browser

`dist/index.html` öffnen oder auf GitHub Pages veröffentlichen. Alles steckt in dieser einen Datei; gespeichert wird im
Browser (IndexedDB). Neue Seite dort mit **Alt+N** (Strg+N gehört dem Browser).

## Bauen

Voraussetzungen: Python 3, Go 1.24 oder neuer (siehe `go.mod`). Kein npm, kein Framework.

```bash
# 1. Webseite → dist/index.html (zuerst, die EXE bettet sie ein)
python3 build_web.py            # verkleinert
python3 build_web.py --lesbar   # mit Kommentaren und Einrückung

# 2. Windows-EXE (auch von Linux/macOS aus)
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags "-H windowsgui" -o KnowledgeTree.exe .

# Icon, Manifest und Versionsangaben neu einbetten (optional; Version in build/winres.json mitändern)
go install github.com/tc-hib/go-winres@latest
go-winres make --in build/winres.json --arch amd64 --out rsrc
```

Entwickeln ohne neu zu bauen: `KT_WEB_DIR=<Pfad>/web` setzen und `KnowledgeTree.exe --browser` starten – die Oberfläche
kommt dann von der Platte.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `main.go`, `store.go`, `addins.go`, … | Programmstart, interner Webserver, Speichern im Ordner `Saves`, Backups, Addons-Ordner |
| `window_windows.go`, `fenster_windows.go` | Programmfenster (Microsoft WebView2), schwebende Fenster „Bild im Bild“ |
| `web/` | Oberfläche (HTML/CSS/JavaScript), in die EXE eingebettet |
| `web/js/` | Module als globale Objekte, z. B. `store.js`, `canvas.js`, `ribbon.js`, `office-*.js`, `onenote*.js` |
| `build_web.py` | baut `dist/index.html` |
| `build/` | Icon, Manifest, `winres.json`, Browser-Startdatei |
| `tests/` | Prüfungen je Bereich |
| `docs/` | Office-Kompatibilität, Testmatrix, Konzepte |

Ausführlicher: `BAUEN.txt` und `KnowledgeTree-Projektkontext.md`.

## Tests

```bash
go test ./...                          # Go-Teil (mit KT_SAVES=<Saves-Ordner> zusätzlich gegen echte Daten)
node tests/sheet/xl-test.js            # Knoten-Tests: node tests/<bereich>/<name>-test.js
node tests/build/kompakt-test.js       # Verkleinern ändert nichts (braucht das npm-Paket acorn, sonst übersprungen)

# Browser-Tests (Playwright/Chromium) gegen die Webseite …
cd dist && python3 -m http.server 8800 --bind 127.0.0.1
node tests/browser/office-202.js http://127.0.0.1:8800/index.html

# … oder gegen den Programm-Server (je Test ein frischer --dir)
go build -o /tmp/kt-linux . && /tmp/kt-linux --nowindow --port 8765 --dir /tmp/kttest --token test
# Oberfläche: http://127.0.0.1:8765/?t=test
```

Die Office-Tests brauchen zusätzlich `python-docx`, `openpyxl`, `python-pptx` und `Pillow`.
Was zuletzt mit welchem Ergebnis lief: [docs/TESTMATRIX.md](docs/TESTMATRIX.md).

**Nicht getestet:** Microsoft Word/Excel/PowerPoint selbst, Windows/WebView2, Firefox, Safari. Office-Dateien sind mit
python-docx/-pptx, openpyxl und LibreOffice geprüft.

## Addons

Ein Addon ist eine einzelne `.js`-Datei mit `KnowledgeTree.register({ … })`.

- **Programm:** Datei in den Ordner `Addons\` legen. **Browser:** Register Addons → Addon hinzufügen.
- Ein- und ausschalten mit dem Häkchen im Register **Addons**. Neue Dateien müssen einmal zugelassen werden.
- Dateien, deren Name mit `_` beginnt, werden nicht geladen.
- Mitgeliefert und beim ersten Start einmalig in den Ordner gelegt (danach frei änderbar, nie überschrieben):
  `ChemTree.js`, `Seitenlinks-Verweise.js`, `Rechner-Fotomath.js`.
- **Eigenes Addon mit KI:** [`web/addins/_Addon-Vorlage_KI.js`](web/addins/_Addon-Vorlage_KI.js) ist Anleitung und Gerüst
  in einer Datei. Einer KI geben, beschreiben, was das Addon können soll, und die fertige Datei in `Addons\` ablegen.

## Lizenz

Keine Lizenzdatei. © 2026 TheDragonas (laut Versionsangaben der EXE) – alle Rechte vorbehalten.
