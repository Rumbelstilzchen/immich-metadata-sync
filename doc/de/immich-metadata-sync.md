# Immich Metadata Sync – technische Dokumentation

Diese Dokumentation beschreibt den aktuellen Branch `faces_are_missing`.
`script/immich_ultra_sync.py` liest Immich-Metadaten und schreibt unterstützte
Änderungen mit ExifTool in die gemounteten Mediendateien.

## Architektur

```text
script/
├── immich_ultra_sync.py  # CLI und Ablaufsteuerung
├── api.py                # Immich-API, Asset-Details und Albumdaten
├── exif.py               # EXIF/XMP-Lesen, Vergleichen und Schreiben
├── utils.py              # Konfiguration, Pfade, Logs und persistenter Zustand
└── debug_single_asset.py # Manueller Einzelasset-Test

web/
├── web_interface.py      # Optionale Flask-Oberfläche
├── Dockerfile            # Web-Image mit Gunicorn
└── templates/            # UI

docker-compose.yml        # Einziger Compose-Stack im Repository-Root
```

## Konfiguration und Verarbeitung

- `IMMICH_INSTANCE_URL` und `IMMICH_API_KEY` werden aus der Umgebung oder der
  Konfigurationsdatei `config/immich-sync.yaml` gelesen. Unterstützt werden
  YAML, INI, `.env` und JSON.
- `IMMICH_PHOTO_DIR` bestimmt den Mountpunkt der Bibliothek (Standard
  `/library`). `IMMICH_PATH_SEGMENTS` legt fest, wie viele abschließende
  Komponenten aus Immichs `originalPath` unter diesem Mount gesucht werden.
- Vor einem Schreibzugriff wird der Pfad validiert. ExifTool vergleicht aktuelle
  Dateimetadaten mit den gewünschten Werten; übereinstimmende Werte werden
  nicht erneut geschrieben. Das geschieht unabhängig von `--only_new`, das nur
  aus Kompatibilitätsgründen weiter akzeptiert wird.
- Album-Cache und letzter Laufzeitpunkt liegen im Repository-Verzeichnis
  `config/` (im Webcontainer `/app/config`). Der Mount muss dauerhaft und
  schreibbar sein.

### Aktive Metadatenmodi

| Modus | Aktuelle Ausgabe |
|---|---|
| `people` | Personennamen als `Keywords`, `XMP-dc:Subject`, `XMP-digiKam:TagsList` und `XMP:HierarchicalSubject` mit `Personen/`-Hierarchie |
| `tags` | Immich-Tags in `Keywords`, `XMP-dc:Subject`, `XMP-digiKam:TagsList` und `XMP:HierarchicalSubject` |
| `gps` | `GPSLatitude`, `GPSLongitude` und – sofern vorhanden – `GPSAltitude` |
| `caption` | `XMP-dc:Description`, `EXIF:ImageDescription` und `IPTC:Caption-Abstract`; leere Immich-Beschreibungen werden gelöscht |
| `rating` | `Rating`, `RatingPercent` und Favoritenstatus über `XMP:Label` |
| `albums` | Albumdaten aus der API in Event-, Album-, Kommentar- und hierarchischen Keyword-Feldern |
| `face_coordinates` | Gesichtsregionen als MWG-RS `RegionInfo` und `RegionInfoMP`; leere Regionsdaten löschen vorhandene Regions-Tags |

`--all` schaltet `people`, `gps`, `caption`, `time`, `rating` und `tags` ein.
Alben und Gesichtskoordinaten müssen zusätzlich mit `--albums` bzw.
`--face_coordinates` aktiviert werden. **Zeitsynchronisierung ist derzeit
deaktiviert:** `--time` wird akzeptiert, schreibt aber keine Datumsfelder.

## Docker-Betrieb

Die aktuelle Bereitstellung verwendet die Root-Datei
[`docker-compose.yml`](../../docker-compose.yml) und
[`web/Dockerfile`](../../web/Dockerfile). Das frühere Root-Dockerfile,
`portainer-stack.yml` und `web/docker-compose.yml` sind entfernt. Details,
Voraussetzungen und Sicherheitsgrenzen stehen im
[`Runbook`](../../runbook.md).

Der Compose-Stack startet eine manuell bediente Weboberfläche mit Gunicorn.
`sync_config/immich-sync.yaml` enthält Immich-URL und API-Schlüssel. Der
Medien-Mount ist schreibbar; vor dem ersten echten Lauf ist ein Trockenlauf
und ein Backup erforderlich. Die Weboberfläche hat keine Authentifizierung
und wird im Beispiel nur auf localhost veröffentlicht.

Der Webcontainer ist kein Backupcontainer: PostgreSQL-Client, `rsync` und
Backup-Ziel-Mounts fehlen. Die separaten Skripte unter `script/backup/`
benötigen eine eigene Containerkonfiguration.

## CLI-Beispiele

```bash
# Vorschau der aktiven Standardmodi
python3 script/immich_ultra_sync.py --all --dry_run

# Tags gezielt prüfen
python3 script/immich_ultra_sync.py --tags --dry_run

# Alben und Gesichtsregionen zusätzlich einbeziehen
python3 script/immich_ultra_sync.py --all --albums --face_coordinates --dry_run
```

`--dry_run` schreibt keine Mediendateien. Die Erkennung bereits passender
Metadaten erfolgt auch ohne `--only_new`.

## Fehlerdiagnose und Sicherheit

- Bei fehlenden Dateien Mountpunkt und `IMMICH_PATH_SEGMENTS` mit Immichs
  `originalPath` vergleichen.
- Bei API-Fehlern URL, API-Schlüssel und Docker-Netzwerk prüfen.
- Das Medien-Volume benötigt Schreibrechte für echte Synchronisierungen.
- API-Schlüssel nicht in Skripte oder Images einbetten.
- Änderungen an Originaldateien können Immichs Dateihash verändern; bei Bedarf
  anschließend einen Offline Assets Scan ausführen.
