# Immich-zu-EXIF/XMP-Feldzuordnung

Die Tabelle beschreibt die aktuell im Branch `faces_are_missing` implementierten
Zuordnungen. ExifTool liest die aktuellen Werte; geschrieben wird nur bei
Abweichungen. Dieser Vergleich ist immer aktiv und nicht an `--only_new`
gebunden.

| Immich-Daten | EXIF/XMP-Ziele | Verhalten |
|---|---|---|
| Personen aus Asset-Details | `Keywords`, `XMP-dc:Subject`, `XMP-digiKam:TagsList`, `XMP:HierarchicalSubject` | Namen alphabetisch sortiert; Werte erhalten die Hierarchie `Personen/` bzw. `Personen|`. |
| Immich-Tags (`tags[].value`) | `Keywords`, `XMP-dc:Subject`, `XMP-digiKam:TagsList`, `XMP:HierarchicalSubject` | Alphabetisch sortiert; Personen- und Albumhierarchien werden nicht als normale Tags übernommen. |
| `exifInfo.latitude`, `exifInfo.longitude` | `GPSLatitude`, `GPSLongitude`; optional `GPSAltitude` | Höhe wird nur geschrieben, wenn Immich einen Höhenwert liefert. |
| `exifInfo.description` | `XMP-dc:Description`, `EXIF:ImageDescription`, `IPTC:Caption-Abstract` | Zeilenumbrüche werden bereinigt, auf `CAPTION_MAX_LEN` gekürzt; leere Beschreibung löscht diese Caption-Felder. |
| Rating und `isFavorite` | `Rating`, `RatingPercent`, `XMP:Label` | Prozentwert = Rating × 20; Favoriten setzen `XMP:Label=Favorite`, Nicht-Favoriten löschen das Label. |
| Albumzuordnungen | `XMP-iptcExt:Event`, `XMP:Album`, `EXIF:UserComment`, `Keywords`, `XMP-dc:Subject`, `XMP-digiKam:TagsList`, `XMP:HierarchicalSubject` | Albumwerte werden alphabetisch sortiert und mit `Albums/` bzw. `Albums|` hierarchisch markiert. Erfordert `--albums`. |
| `people[].faces[].boundingBox*` und Bildmaße | MWG-RS `XMP-mwg-rs:RegionInfo` sowie MPRI `XMP-mwg-rs:RegionInfoMP` | Pixelkoordinaten werden in normalisierte Regionskoordinaten umgewandelt; unbenannte Personen werden ausgelassen. Erfordert `--face_coordinates`. Leere Regionsdaten löschen vorhandene Regions-Tags. |

## Nicht aktive Zuordnung

Die Datumsermittlung und das Schreiben von EXIF/XMP-Zeitfeldern sind in diesem
Branch deaktiviert. `--time` wird zwar als CLI-Modus akzeptiert, erzeugt aber
keine Datumsänderungen. Die Dokumentation zu Zeitfeldern darf daher nicht als
Beschreibung des aktuellen Laufzeitverhaltens verstanden werden.

## Hinweise

- `--all` enthält Personen, GPS, Captions, Zeitmodus, Rating und Tags. Alben
  sowie Gesichtskoordinaten bleiben opt-in.
- Metadaten werden in Originaldateien geschrieben; vorher ein Backup erstellen
  und Änderungen mit `--dry_run` prüfen.
- Immich kann nach Dateiänderungen einen Offline Assets Scan benötigen.
