# Studio Creative

Unabhängige deutschsprachige Startseite für die Webversionen von Storytold. Adobe-Namen dienen dem Vergleich. Ein Klick öffnet den gewählten Editor in einem eigenen Tab.

| Adobe-Pendant | Web-App | Ordner |
|---|---|---|
| Photoshop | [PhotoCraft](https://github.com/storytold/photocraft) | apps/photocraft |
| Illustrator | [VectorCraft](https://github.com/storytold/vectorcraft) | apps/vectorcraft |
| Premiere Pro | [FilmCraft](https://github.com/storytold/filmcraft) | apps/filmcraft |
| After Effects | [EffectCraft](https://github.com/storytold/effectcraft) | apps/effectcraft |
| InDesign | [DesignCraft](https://github.com/storytold/designcraft) | apps/designcraft |
| Acrobat Pro | [PdfCraft](https://github.com/storytold/pdfcraft) | apps/pdfcraft |

## Veröffentlichung

Im Repository unter Settings → Pages → Source die Option GitHub Actions wählen. Der Workflow läuft bei Änderungen auf main, montags und manuell über Actions → Studio Creative → Run workflow.

Jeder Ordner enthält die App-Daten und das Titelbild. Beim Build lädt tools/build.py die aktuellen stabilen Web-ZIPs der sechs verlinkten Projekte, prüft SHA-256 und übernimmt die Originaldateien inklusive enthaltener Lizenzhinweise nach dist/apps/. Die Versionsliste steht unter versions.json. Bei einem Fehler wird der neue Stand nicht veröffentlicht. Der letzte erfolgreiche Stand bleibt aktiv.

## Lokal testen

Python ab 3.11 und curl verwenden. Mit python3 tools/test_build.py läuft der Test mit Beispielarchiven. Für die echte Seite python3 tools/build.py und danach python3 -m http.server 8000 --directory dist ausführen. Im Browser http://localhost:8000 öffnen.
