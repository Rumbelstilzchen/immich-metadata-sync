# Immich Metadata Exif-Sync Tool

Das Tool liest Metadaten aus der Immich-API und schreibt ausgewählte Änderungen
mit ExifTool zurück in die gemounteten Originaldateien. Vor dem ersten
Schreiblauf ist ein wiederherstellbares Backup der Fotobibliothek erforderlich.

## Docker-Bereitstellung

Die aktuelle Bereitstellung verwendet ausschließlich die Compose-Datei im
Repository-Root [`docker-compose.yml`](../../docker-compose.yml) und
[`web/Dockerfile`](../../web/Dockerfile). Das frühere Root-Dockerfile,
`portainer-stack.yml` und `web/docker-compose.yml` gibt es nicht mehr.

1. `sync_config/immich-sync.yaml` neben der Compose-Datei erstellen:

   ```yaml
   IMMICH_INSTANCE_URL: "http://immich_server:2283"
   IMMICH_API_KEY: "einen neuen API-Schlüssel einsetzen"
   ```

2. Sicherstellen, dass das externe Docker-Volume
   `smb-docker-volume-fotos-test` vorhanden ist und die Fotobibliothek
   schreibbar bereitstellt. Der aktuelle Mount ist
   `/mnt/Bilder_fotos_test`; bei Änderungen müssen Volume und
   `IMMICH_PHOTO_DIR` in der Compose-Datei zusammen angepasst werden.
3. `FLASK_SECRET_KEY` über die Compose-Umgebung oder eine lokale `.env`-Datei
   setzen. API- und Secret-Schlüssel niemals einchecken.
4. Im Repository-Root starten:

   ```bash
   docker compose config
   docker compose up -d --build
   docker compose logs -f immich-metadata-sync-web
   ```

Die Oberfläche ist unter `http://localhost:8098` erreichbar. Der Host-Port ist
auf localhost beschränkt, da die Weboberfläche keine Authentifizierung hat.
Für Fernzugriff einen authentifizierten Reverse-Proxy verwenden. Der Sync wird
manuell über die Oberfläche gestartet; Compose richtet keinen Zeitplan ein.

Vor dem ersten Schreiblauf einen Trockenlauf durchführen. Das Medien-Volume ist
schreibbar und Metadaten werden direkt in Dateien geändert. Nach einem
erfolgreichen Schreiblauf kann ein Offline Assets Scan in Immich erforderlich
sein.

## Lokale CLI-Nutzung

ExifTool installieren, Python-Abhängigkeiten aus `requirements.txt` einrichten
und `IMMICH_INSTANCE_URL` sowie `IMMICH_API_KEY` konfigurieren. Anschließend
zunächst einen Trockenlauf starten:

```bash
python3 script/immich_ultra_sync.py --all --dry_run
```

`--all` enthält Personen, GPS, Beschreibungen, Rating und Tags. Das Zeit-Modul
ist derzeit deaktiviert; `--time` schreibt keine Datumsfelder. Dateivergleich
und Überspringen bereits passender Werte erfolgen immer; `--only_new` ist
lediglich aus Kompatibilitätsgründen vorhanden.

## Hinweise

- `IMMICH_INSTANCE_URL` muss aus dem Container erreichbar sein (z. B.
  `http://immich_server:2283` im gemeinsamen Docker-Netz).
- `IMMICH_PHOTO_DIR` muss zum Container-Mount der Bibliothek passen.
  `IMMICH_PATH_SEGMENTS` muss die Pfadtiefe nach diesem Mount korrekt
  abbilden.
- Die aktuelle Web-Compose-Datei ist kein Backup-Container: PostgreSQL-Client,
  `rsync` und Backup-Ziel-Mounts fehlen. Für die separaten Skripte unter
  `script/backup/` ist eine eigene Backup-Konfiguration erforderlich.
