
## Reihenfolge der Beachtung beim Datumsfeld

Immich verwendet eine klare Prioritätenliste, um das „Aufnahmedatum“ für die Timeline zu bestimmen. Dabei werden primär eingebettete EXIF-Metadaten ausgelesen, bevor auf Dateisystem-Attribute zurückgegriffen wird. 
Die Reihenfolge der Beachtung ist laut Immich-Dokumentation und Community-Beiträgen wie folgt:

### 1. EXIF-Metadaten (Höchste Priorität)
Immich sucht in den Bild- oder Videodateien nach diesen Feldern (in absteigender Priorität):
- **SubSecDateTimeOriginal / DateTimeOriginal:** Das präziseste Datum, wann der Auslöser gedrückt wurde.
- **SubSecCreateDate / CreateDate:** Oft von Kameras verwendet, um den Zeitpunkt der Dateierstellung auf dem Medium zu markieren.
- **CreationDate / DateTimeCreated:** Häufig bei mobil aufgenommenen Medien oder Scans zu finden.
- **MediaCreateDate:** Speziell bei Videodateien (MP4/MOV). 

### 2. Dateisystem-Attribute (Fallback)
Wenn keine EXIF-Daten vorhanden sind (z. B. bei exportierten WhatsApp-Bildern oder Screenshots), nutzt Immich: 
- **File Creation Date:** Das Datum, an dem die Datei auf dem aktuellen Betriebssystem erstellt wurde.
- **File Modification Date:** Das Datum der letzten Änderung der Datei. 

### 3. Upload-Zeitpunkt (Letzter Ausweg)
Sollten überhaupt keine Zeitstempel in der Datei oder dem Dateisystem auffindbar sein, wird das Bild oft dem Zeitpunkt des Uploads zugeordnet. 
Wichtige Besonderheiten:
- **Zeitzonen:** Immich beachtet vorhandene Offset-Informationen (z. B. OffsetTimeOriginal). Fehlen diese, wird oft die Serverzeit oder eine in der .env-Datei konfigurierte Zeitzone angenommen.
- **Sidecar-Dateien:** Falls du .xmp-Dateien (z. B. aus Lightroom oder DigiKam) mit hochlädst, werden diese ebenfalls zur Bestimmung des korrekten Datums herangezogen.
- **Manuelle Korrektur:** Du kannst das Datum jedes Assets direkt in der Immich Web-Oberfläche oder App über das „Info“-Symbol (i) und dann „Datum bearbeiten“ manuell anpassen.

Die obige Beschreibung betrifft Immichs eigene Zeitstempel-Ermittlung. Die
Zeitsynchronisierung dieses Projekts ist im aktuellen Branch deaktiviert;
`--time` schreibt derzeit keine Datumsfelder zurück.

Die aktuelle Docker-Bereitstellung ist die Compose-Datei im Repository-Root
([`docker-compose.yml`](../../docker-compose.yml)). Sie startet die Weboberfläche
und mountet die Bibliothek nach `/mnt/Bilder_fotos_test`; der konfigurierte
`IMMICH_PHOTO_DIR` muss dazu passen. Die frühere `portainer-stack.yml` wurde
entfernt.
```yaml
IMMICH_INSTANCE_URL: "http://immich_server:2283"
IMMICH_API_KEY: "<Immich-API-Schlüssel>"
```

`IMMICH_PHOTO_DIR` und `IMMICH_LOG_FILE` werden in Compose gesetzt. Die
Pfadtiefe `IMMICH_PATH_SEGMENTS` muss zur tatsächlichen Ordnerstruktur der
gemounteten Bibliothek passen. API-Schlüssel gehören nicht in Logs oder
Quellcode.

***
Die `--people`-Option in `immich_ultra_sync.py` synchronisiert erkannte Personennamen aus Immich in die EXIF/XMP-Metadaten der Mediendatei. Konkret:

- **Was geschrieben wird:** Die Namen der mit dem Asset in Immich verknüpften Personen werden gesammelt und als komma-getrennte Liste (z. B. "Alice,Bob") in folgende Metadatenfelder geschrieben:

- `XMP-dc:Subject` (hierarchisch unter `Personen/`)
- `IPTC:Keywords`
- `XMP-digiKam:TagsList`
- `XMP:HierarchicalSubject`
  
- **Wann geschrieben wird:** Im normalen Schreibmodus und wenn die aktuellen
  EXIF/XMP-Werte von den gewünschten Werten abweichen. Werte werden bei jedem
  Lauf verglichen; `--only_new` aktiviert kein zusätzliches Verhalten.
Das Skript vergleicht aktuelle vs. gewünschte Werte, indem es vorhandene Metadaten aus der Datei mit ExifTool's JSON-Ausgabe liest, beide Seiten normalisiert und auf Unterschiede prüft. Wenn sie übereinstimmen, erfolgt kein Schreibvorgang.


