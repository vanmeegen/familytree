# Stammbaum als Graph

Zeigt einen Stammbaum aus einer GEDCOM-Datei (`.ged`) als zoombaren Graph und auf einer Landkarte. Läuft komplett im Browser.

**Anwendung:** https://vanmeegen.github.io/familytree/

## Benutzen

Oben auf „GED-Datei öffnen“ tippen oder die Datei auf die Seite ziehen. Die Datei bleibt auf dem Gerät und wird nicht hochgeladen.

Dieses Repository enthält keine Stammbaumdaten. `.gitignore` schließt GEDCOM-Dateien aus, damit keine versehentlich veröffentlicht wird.

## Lokal starten

```sh
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen. Liegt eine `stammbaum.ged` neben der `index.html`, wird sie automatisch geladen, eine andere über `?db=name.ged`.

## Fremde Bestandteile

- [elkjs](https://github.com/kieler/elkjs) 0.12.2 (EPL-2.0), Anordnung des Graphen
- Alegreya und Alegreya Sans (SIL Open Font License)
- Kartendaten: Natural Earth (gemeinfrei)
