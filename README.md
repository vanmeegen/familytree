# Stammbaum als Graph

Zeigt einen Stammbaum aus einer GEDCOM-Datei (`.ged`) als zoombaren Graph und auf einer Landkarte. Läuft komplett im Browser.

**Anwendung:** https://vanmeegen.github.io/familytree/

## Benutzen

Oben auf „GED-Datei öffnen“ tippen oder die Datei auf die Seite ziehen. Die Datei bleibt auf dem Gerät und wird nicht hochgeladen.

Dieses Repository enthält keine Stammbaumdaten. `.gitignore` schließt GEDCOM-Dateien aus, damit keine versehentlich veröffentlicht wird.

## Filtern

Eine Person antippen und „Nur diesen Zweig zeigen“ wählen: Übrig bleiben die Person, ihre Vorfahren und ihre Nachfahren, neu angeordnet.

- **Ergänzen:** weitere Personen über „+ Filter“ in der Suche, „Zum Filter hinzufügen“ in den Details oder Umschalt-/Strg-Klick im Baum
- **Richtung:** je Person Vorfahren und Nachfahren einzeln an- und abschalten
- **Zusätzlich:** Partner und Geschwister einblenden
- **Im ganzen Baum:** alles zeigen, Personen außerhalb des Filters blass
- **Zurück:** „Rückgängig“ für den letzten Schritt, „Filter zurücksetzen“ für die Vollansicht

Der Filter gilt auch für die Karte und steht in der Adresse (nur Nummern aus der Datei, keine Namen), lässt sich also als Lesezeichen speichern.

## Lokal starten

```sh
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen. Liegt eine `stammbaum.ged` neben der `index.html`, wird sie automatisch geladen, eine andere über `?db=name.ged`.

## Fremde Bestandteile

- [elkjs](https://github.com/kieler/elkjs) 0.12.2 (EPL-2.0), Anordnung des Graphen
- Alegreya und Alegreya Sans (SIL Open Font License)
- Kartendaten: Natural Earth (gemeinfrei)
