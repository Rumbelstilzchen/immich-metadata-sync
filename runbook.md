# Docker runbook

This branch deploys the web interface from the repository-root
[`docker-compose.yml`](docker-compose.yml). It builds [`web/Dockerfile`](web/Dockerfile)
from the `faces_are_missing` branch and serves the UI with Gunicorn. The old
root Dockerfile and `web/docker-compose.yml` have been removed.

## Prepare configuration

1. Make sure the external Docker volume `smb-docker-volume-fotos-test` exists
   and can be written by the container. It must expose the same photo library
   that Immich uses.
2. Create `sync_config/immich-sync.yaml` next to `docker-compose.yml`:

   ```yaml
   IMMICH_INSTANCE_URL: "http://immich_server:2283"
   IMMICH_API_KEY: "replace-with-a-new-Immich-API-key"
   ```

   The config mount at `/app/config` also stores album cache and last-run state,
   so keep it writable and persistent. `IMMICH_PHOTO_DIR` is set by Compose to
   `/mnt/Bilder_fotos_test`; if you change the mount, change that value too.
3. Set `FLASK_SECRET_KEY` in the Compose environment or in a `.env` file next
   to `docker-compose.yml`. Generate a unique value, for example:

   ```bash
   python3 -c 'import secrets; print(secrets.token_hex(32))'
   ```

   Do not commit the API key or the secret key.

## Start and verify

From the repository root:

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f immich-metadata-sync-web
```

The UI is at `http://localhost:8098`. Its host port is bound to localhost
because the interface has no authentication. To allow remote access, place it
behind an authenticated reverse proxy and configure the port/network
accordingly. `FLASK_SECRET_KEY` is not web authentication.

Use the UI to run a dry run first, then inspect the planned changes and logs
before enabling writes. The mounted media volume is read-write, so the sync
modifies original files. Keep a restorable backup and trigger an Immich Offline
Assets Scan after a successful write run if Immich needs to re-index the files.

The web service is a manually triggered UI. The `unless-stopped` restart policy
keeps the web server available but does not schedule recurring syncs. The
healthcheck tests the `/health` endpoint, not sync completion. The current web
image does not include the PostgreSQL client or `rsync`, and the Compose file
has no backup destination mounts; the separate scripts in `script/backup/`
need their own backup container configuration.

## Docker-Netzwerk

The container must be able to reach Immich at `IMMICH_INSTANCE_URL`. Use the
Immich service/container name and port that resolve on the Docker network (for
example, `http://immich_server:2283`), not `localhost` unless Immich runs in
the same container.

---

<details>
<summary><h2>Deutsche Version</h2></summary>

Dieser Branch wird über die Compose-Datei im Repository-Root
[`docker-compose.yml`](docker-compose.yml) bereitgestellt. Sie baut
[`web/Dockerfile`](web/Dockerfile) aus dem Branch `faces_are_missing` und startet
die Weboberfläche mit Gunicorn. Das alte Root-Dockerfile und
`web/docker-compose.yml` wurden entfernt.

### Konfiguration vorbereiten

1. Das externe Docker-Volume `smb-docker-volume-fotos-test` muss vorhanden und
   für den Container schreibbar sein. Es muss dieselbe Fotobibliothek
   bereitstellen, die Immich verwendet.
2. Neben `docker-compose.yml` die Datei `sync_config/immich-sync.yaml` anlegen:

   ```yaml
   IMMICH_INSTANCE_URL: "http://immich_server:2283"
   IMMICH_API_KEY: "durch einen neuen Immich-API-Schlüssel ersetzen"
   ```

   Der Mount `/app/config` speichert zusätzlich Album-Cache und letzten
   Laufzeitpunkt und muss deshalb dauerhaft und schreibbar sein.
   `IMMICH_PHOTO_DIR` ist in Compose auf `/mnt/Bilder_fotos_test` gesetzt.
   Bei einem anderen Mount müssen beide Werte angepasst werden.
3. `FLASK_SECRET_KEY` in der Compose-Umgebung oder in einer `.env`-Datei neben
   `docker-compose.yml` setzen und einen eigenen zufälligen Wert verwenden.
   API-Schlüssel und Secret nicht ins Repository einchecken.

### Start und Prüfung

Im Repository-Root:

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f immich-metadata-sync-web
```

Die Oberfläche ist unter `http://localhost:8098` erreichbar. Der Host-Port ist
auf localhost beschränkt, da die Weboberfläche keine Authentifizierung hat.
Für Fernzugriff einen authentifizierten Reverse-Proxy verwenden und Port bzw.
Netzwerk entsprechend konfigurieren. `FLASK_SECRET_KEY` ist keine Anmeldung.

Zuerst einen Trockenlauf in der Oberfläche ausführen und Änderungen sowie Logs
prüfen, bevor Schreibzugriffe aktiviert werden. Das Medien-Volume ist
schreibbar; die Originaldateien werden geändert. Ein wiederherstellbares Backup
ist erforderlich. Bei Bedarf nach einem Schreiblauf einen Offline Assets Scan
in Immich starten.

Der Webdienst ist eine manuell bediente Oberfläche. Die Restart-Policy
`unless-stopped` hält den Webserver verfügbar, plant aber keine regelmäßigen
Synchronisierungen. Der Healthcheck prüft nur `/health`, nicht den Abschluss
eines Sync-Laufs. Das Web-Image enthält weder PostgreSQL-Client noch `rsync`;
auch Backup-Ziel-Mounts fehlen. Die Skripte in `script/backup/` benötigen eine
separate Backup-Container-Konfiguration.

### Docker-Netzwerk

Der Container muss Immich über `IMMICH_INSTANCE_URL` erreichen können. Den im
Docker-Netzwerk gültigen Servicenamen und Port verwenden, zum Beispiel
`http://immich_server:2283`; `localhost` funktioniert nur, wenn Immich im
selben Container läuft.

</details>
