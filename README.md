# KnowledgeTree

Ein Notizprogramm im Stil von OneNote – Notizbücher, Abschnitte und Seiten mit frei platzierbaren Textfeldern, Bildern
und Zeichnungen – ergänzt um Seitenlinks, Tags und ein Wissensnetz. Dazu Office-Seiten, die Word-, Excel- und
PowerPoint-Dateien ohne Microsoft Office öffnen und bearbeiten. Erweiterbar über Addons.

By TheDragonas · läuft als Windows-Programm oder als einzelne Webseite im Browser · Oberfläche Deutsch oder Englisch.

## Funktionen

- **Notizbuch wie OneNote:** Notizbücher → Abschnittsgruppen → Abschnitte → Seiten und Unterseiten; Klick auf freie
  Fläche legt ein Textfeld an; Menüband mit Datei, Start, Einfügen, Zeichnen, Anordnen, Verbindungen, Überprüfen,
  Ansicht, Addons.
- **Freiform-Seiten:** Textfelder, Bilder, Pakete, Tabellen mit Formeln, Diagramme, Formeln (LaTeX-ähnlich),
  Freihand-Zeichnen mit Formerkennung, Objekte drehen und sperren („Locked“).
- **Wissensnetz:** Felder mit Verbindungen verknüpfen (Knowledge Tree), Seitenlinks `[[…]]`, `#Tags`.
- **Office-Seiten** – Document (Word), Sheets (Excel), Slides (PowerPoint):
  - `.docx/.xlsx/.pptx` (auch Makro- und Vorlagenvarianten) werden direkt geöffnet; `.doc`, `.xls`, `.ppt`, OpenDocument,
    RTF, CSV, TXT, Markdown werden ins aktuelle Format umgewandelt, das Original bleibt im Notizbuch.
  - Unverändert gespeichert = byte-gleiche Datei. Beim Speichern werden nur die geänderten XML-Teile neu geschrieben.
  - Jede geänderte Datei wird vor dem Ausliefern neu eingelesen und geprüft.
  - VBA bleibt in der Datei, wird aber nie ausgeführt; eigene Makros in JavaScript.
  - Details: [docs/OFFICE_KOMPATIBILITAET.md](docs/OFFICE_KOMPATIBILITAET.md)
- **Import/Export:** OneNote-Dateien lesen (`.one`, `.onepkg`, auch aus ZIP/RAR) und schreiben (Beta); PDF anhängen;
  Export als PDF, Webseite (HTML), KnowledgeTree-Datei (ZIP, interaktive `.html`, `.json`) und OneNote.
- **Sicherung:** automatisches Speichern, Rückgängig/Wiederholen (100 Schritte), Backups wie bei OneNote
  (Ordner je Notizbuch, Datei je Abschnitt), auf Wunsch beim Schliessen im Hintergrund.
- **Rechtschreibung:** Hunspell-Wörterbücher (`.aff`/`.dic`, LibreOffice-`.oxt`), eigenes Wörterbuch, Grammatik-Hinweise.
- **Update:** das Programm findet neue Versionen auf der GitHub-Seite selbst und bietet sie an.

## Starten

### Windows-Programm

1. `KnowledgeTree.exe` herunterladen – eine einzige Datei, keine Installation.
2. Doppelklicken. Beim ersten Mal schlägt sie den Programmordner `C:\Programme\KnowledgeTree` vor (Windows fragt nach der
   Administrator-Erlaubnis); mit „Nein“ wählst du einen anderen. Danach öffnet jede `KnowledgeTree.exe` auf diesem PC
   die Notizen in diesem Ordner. Später ändern: Datei → Optionen → Speicher → „Ordner verschieben“.

| Im Programmordner | Inhalt |
|---|---|
| `Saves\` | **deine Daten**: Gruppen = Ordner, Seiten = `.seite.json`, Bilder in `_Bilder` des Abschnitts |
| `Cache\` | Verlauf, Einstellungen, Fensterzustand, Papierkorb, Backups, Log |
| `Addons\` | Erweiterungen (`*.js`) |
| `LIESMICH.txt` | Kurzanleitung |

**Update:** KnowledgeTree schaut beim Start auf der GitHub-Seite nach einer neueren Version (abschaltbar unter
Datei → Optionen → Allgemein) und bietet sie an, auch unter Datei → Update. Eine von Hand heruntergeladene neuere
`KnowledgeTree.exe` ersetzt die alte beim Doppelklick selbst. Notizen, Einstellungen und Ort bleiben.

Öffnet sich kein Fenster: Datei → „Im Browser öffnen“, oder immer im Browser unter Datei → Optionen → Startup.

Schalter: `--browser` (Standardbrowser statt Fenster), `--edge` (Edge/Chrome-Fenster statt WebView2);
nur für Tests: `--nowindow`, `--port`, `--dir`, `--token`.

### Im Browser

Öffnen – oder `dist/index.html` selbst irgendwo ablegen. Alles steckt in
dieser einen Datei; gespeichert wird im Browser (IndexedDB). Neue Seite dort mit **Alt+N** (Strg+N gehört dem Browser).

### Veröffentlichen

`index.html` (= `dist/index.html`) und `KnowledgeTree.exe` nebeneinander auf die GitHub-Seite hochladen. Laufende
Programme bieten die neue EXE dann als Update an.

## Bauen

Voraussetzungen: Python 3, Go 1.24 oder neuer (siehe `go.mod`). Kein npm, kein Framework.

```bash
# 1. Webseite → dist/index.html (zuerst, die EXE bettet sie ein)
python3 build_web.py            # verkleinert
python3 build_web.py --lesbar   # mit Kommentaren und Einrückung

# 2. Windows-EXE (auch von Linux/macOS aus)
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags "-H windowsgui" -o KnowledgeTree.exe .

# Icon, Manifest und Versionsangaben neu einbetten (Version in build/winres.json mitändern)
go install github.com/tc-hib/go-winres@latest
go-winres make --in build/winres.json --arch amd64 --out rsrc
```

Entwickeln ohne neu zu bauen: `KT_WEB_DIR=<Pfad>/web` setzen und `KnowledgeTree.exe --browser` starten – die Oberfläche
kommt dann von der Platte.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `main.go`, `store.go`, `addins.go`, … | Programmstart, interner Webserver, Speichern im Ordner `Saves`, Backups, Addons-Ordner |
| `einrichten*.go`, `update.go` | Programmordner wählen und verschieben, Update von der GitHub-Seite |
| `window_windows.go`, `fenster_windows.go` | Programmfenster (Microsoft WebView2), schwebende Fenster „Bild im Bild“ |
| `web/` | Oberfläche (HTML/CSS/JavaScript), in die EXE eingebettet |
| `web/js/` | Module als globale Objekte, z. B. `store.js`, `canvas.js`, `ribbon.js`, `office-*.js`, `onenote*.js` |
| `web/lib/` | fremde Bibliotheken für PDF und RAR (siehe [Lizenz](#lizenz)) |
| `lang/en.txt` | englische Oberfläche |
| `build_web.py` | baut `dist/index.html` |
| `build/` | Icon, Manifest, `winres.json` |
| `tests/` | Prüfungen je Bereich |
| `docs/` | Office-Kompatibilität, Testmatrix, Konzepte |

Ausführlicher: `BAUEN.txt` und `KnowledgeTree-Projektkontext.md`.

## Tests

```bash
go test ./...                          # Go-Teil (mit KT_SAVES=<Saves-Ordner> zusätzlich gegen echte Daten)
node tests/sheet/xl-test.js            # Knoten-Tests: node tests/<bereich>/<name>-test.js
node tests/build/kompakt-test.js       # Verkleinern ändert nichts (braucht das npm-Paket acorn, sonst übersprungen)
node tests/sprache/luecken.js          # fehlende englische Texte

# Browser-Tests (Playwright/Chromium) gegen die Webseite …
cd dist && python3 -m http.server 8800 --bind 127.0.0.1
node tests/browser/office-202.js http://127.0.0.1:8800/index.html

# … oder gegen den Programm-Server (je Test ein frischer --dir)
go build -o /tmp/kt-linux . && /tmp/kt-linux --nowindow --port 8765 --dir /tmp/kttest --token test
# Oberfläche: http://127.0.0.1:8765/?t=test
```

Die Office-Tests brauchen zusätzlich `python-docx`, `openpyxl`, `python-pptx` und `Pillow`.
Was zuletzt mit welchem Ergebnis lief: [docs/TESTMATRIX.md](docs/TESTMATRIX.md).

**Nicht getestet:** Microsoft Word/Excel/PowerPoint selbst, echtes Windows und WebView2 (nur unter Wine geprüft), Firefox, Safari. Office-Dateien
sind mit python-docx/-pptx, openpyxl und LibreOffice geprüft.

## Addons

Ein Addon ist eine einzelne `.js`-Datei mit `KnowledgeTree.register({ … })`.

- **Programm:** Datei in den Ordner `Addons\` legen. **Browser:** Register Addons → Addon hinzufügen.
- Ein- und ausschalten mit dem Häkchen im Register **Addons**; deinstallieren unter Addons → Verwalten. Neue Dateien
  müssen einmal zugelassen werden.
- Addon-Fenster schweben, liegen als Tab in der Addon-Leiste rechts oder lassen sich abkoppeln.
- Dateien, deren Name mit `_` beginnt, werden nicht geladen.
- Mitgeliefert und beim ersten Start einmalig in den Ordner gelegt (danach frei änderbar, nie überschrieben):
  `ChemTree.js`, `Seitenlinks-Verweise.js`, `Rechner-Fotomath.js`.
- **Eigenes Addon mit KI:** [`web/addins/_Addon-Vorlage_KI.js`](web/addins/_Addon-Vorlage_KI.js) ist Anleitung und Gerüst
  in einer Datei. Einer KI geben, beschreiben, was das Addon können soll, und die fertige Datei in `Addons\` ablegen.

## Lizenz

© 2026 TheDragonas – alle Rechte vorbehalten.

### Rechte und Haftung

Gilt für alles an KnowledgeTree ausser den fremden Teilen. Die vollständigen und massgebenden Bedingungen stehen in [LICENSE-KnowledgeTree.txt](LICENSE-KnowledgeTree.txt). Wer KnowledgeTree herunterlädt oder benutzt, stimmt ihnen zu.

1. **Urheberrecht:** KnowledgeTree – Quellcode, Programm (KnowledgeTree.exe), Webseite (index.html), die von TheDragonas veröffentlichten Addons, Texte, Symbole und Gestaltung – ist nach dem schweizerischen Urheberrechtsgesetz (URG, SR 231.1) geschützt. Alle Rechte liegen bei TheDragonas und sind vorbehalten. KnowledgeTree ist keine Open-Source-Software. Ausgenommen sind nur fremde Teile; für sie gelten allein ihre eigenen Lizenzen.
2. **Erlaubt:** das Programm und die Webseite in der veröffentlichten, unveränderten Form für eigene, private Zwecke zu benutzen und auf die offizielle Seite zu verlinken. Soweit Teile in einem öffentlichen GitHub-Repository liegen, ausserdem das, was die GitHub-Nutzungsbedingungen dort jedem erlauben (ansehen und auf GitHub forken). Zwingende gesetzliche Rechte bleiben vorbehalten. Darüber hinaus wird keine Lizenz erteilt.
3. **Verboten ohne vorherige schriftliche Erlaubnis von TheDragonas:** KnowledgeTree, den Code oder Teile davon zu kopieren, weiterzugeben, zu veröffentlichen, zu verkaufen, zu verändern, zurückzuentwickeln, in andere Werke zu übernehmen, auf andere Weise weiterzuverwenden, geschäftlich zu nutzen oder unter eigenem oder anderem Namen zu verbreiten.
4. **Verstösse:** Das Nutzungsrecht erlischt sofort. TheDragonas behält sich vor, zivil- und strafrechtlich vorzugehen (Art. 62, 63 und 67 URG), insbesondere auf Unterlassung und Schadenersatz.
5. **Keine Gewähr:** KnowledgeTree wird kostenlos und so bereitgestellt, wie es ist – ohne jede Gewähr für Fehlerfreiheit, Verfügbarkeit, Datensicherheit oder Eignung für einen bestimmten Zweck. Die Nutzung erfolgt auf eigene Gefahr. Regelmässige Backups der eigenen Daten liegen in der Verantwortung der Nutzer.
6. **Haftungsausschluss:** Soweit gesetzlich zulässig, haftet TheDragonas nicht für Schäden jeder Art, die aus der Nutzung oder der Unmöglichkeit der Nutzung von KnowledgeTree oder von Addons entstehen, insbesondere nicht für Datenverlust, Schäden an Geräten, entgangenen Gewinn, Betriebsunterbrüche oder Folgeschäden. Unberührt bleibt nur die Haftung, die sich gesetzlich nicht ausschliessen lässt (etwa für Absicht und grobe Fahrlässigkeit).
7. **Recht und Anfragen:** Es gilt schweizerisches Recht. Anfragen für eine Erlaubnis an TheDragonas über [GitHub](https://github.com/TheDragonas).

### Fremde Teile

KnowledgeTree enthält Teile von anderen. Sie stecken in `KnowledgeTree.exe` und gehören ihren Urhebern; ihre Lizenzen
stehen vollständig in [Lizenzen.txt](Lizenzen.txt) und müssen unverändert dabeibleiben:

| Teil | Wofür | Lizenz |
|---|---|---|
| [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 | PDF-Dateien anzeigen | Apache License 2.0 |
| [node-unrar-js](https://github.com/YuJianrong/node-unrar.js) 2.0.2 mit UnRAR 6.1.7 | RAR-Archive entpacken | MIT License, UnRAR-Lizenz |
| [go-webview2](https://github.com/jchv/go-webview2) | Programmfenster | MIT License |
| [go-winloader](https://github.com/jchv/go-winloader) | lädt den WebView2Loader | ISC License |
| WebView2Loader (Microsoft WebView2 SDK) | Verbindung zu WebView2 | BSD 3-Clause License |
| [Go](https://go.dev) und [golang.org/x/sys](https://pkg.go.dev/golang.org/x/sys) | Laufzeit, Windows-Anbindung | BSD 3-Clause License |

Die Webseite (`index.html`) enthält keinen dieser Teile; sie lädt PDF.js und node-unrar-js beim ersten Gebrauch von
jsDelivr. Erst bei Bedarf aus dem Internet geladen und nicht mitgeliefert: Tesseract.js (Freihand → Text, Apache
License 2.0) und die Wörterbücher der Rechtschreibprüfung (Lizenz je Sprache).
