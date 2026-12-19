# Interaktive Stadtkarte von Warendorf

Die Karte zeigt den Warendorfer Stadtkern aus Südosten. Ein Klick auf eine nummerierte Markierung oder einen Eintrag in der Ortsliste hebt den Ort auf der Karte hervor und öffnet ein Popup mit weiteren Informationen. Die Karte lässt sich mit der Maus oder per Touch zoomen und verschieben.

## Karte öffnen

Öffne [Warendorf-Beispiel.html](Warendorf-Beispiel.html) direkt in einem modernen Browser. Die Karte funktioniert offline. Nur für den Aufruf externer Links ist eine Internetverbindung nötig.

## Technischer Aufbau

Die HTML-Datei enthält die SVG-Grafik, das CSS und das JavaScript. Für die Veröffentlichung genügt diese eine Datei. Ein Build-Schritt oder externe Bibliotheken sind nicht erforderlich.

[Warendorf-Stadtkern.svg](Warendorf-Stadtkern.svg) enthält die Originalgrafik. Änderungen daran musst du auch in die eingebettete Kopie in der HTML-Datei übernehmen.

### Orte bearbeiten

Am Anfang der HTML-Datei stehen sechs Beispielorte im Array `ORTE`. Ihre Reihenfolge bestimmt die Nummerierung in Karte und Liste. Jeder Eintrag benötigt `name`, `x` und `y`. Die Felder `beschreibung` und `link` sind optional.

1. Setze `ENTWICKLERMODUS` auf `true`, speichere die Datei und lade die Seite neu.
2. Klicke auf das gewünschte Gebäude und kopiere die angezeigten SVG-Koordinaten.
3. Ergänze in `ORTE` einen Eintrag wie `{ name: "Mein Gebäude", x: 10000, y: 6800 }` mit den kopierten Werten.
4. Setze `ENTWICKLERMODUS` wieder auf `false`, speichere die Datei und lade die Seite neu.

## Datenquellen

Kartendaten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright) (ODbL) · Gebäudemodelle von Geobasis NRW, Land NRW
