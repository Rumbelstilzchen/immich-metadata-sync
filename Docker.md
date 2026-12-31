# Docker deployment

The current branch has one application image definition: [`web/Dockerfile`](web/Dockerfile).
The repository-root [`docker-compose.yml`](docker-compose.yml) builds that image
from the `faces_are_missing` branch and runs the web interface with Gunicorn.
There is no root Dockerfile or separate `web/docker-compose.yml`.

## Configuration and volumes

- `sync_config/immich-sync.yaml` supplies `IMMICH_INSTANCE_URL` and `IMMICH_API_KEY`.
  The mounted `/app/config` also stores the album cache and last-run state, so it
  must be writable and persistent.
- `IMMICH_PHOTO_DIR` is `/mnt/Bilder_fotos_test` in the current Compose example.
  The named volume `smb-docker-volume-fotos-test` must exist and be writable;
  adjust both the mount and `IMMICH_PHOTO_DIR` for another library.
- Logs persist under `./logs/immich_ultra_sync.txt`.
- `FLASK_SECRET_KEY` is required through the Compose environment.

Start the stack from the directory containing `docker-compose.yml`:

```bash
docker compose up -d --build
```

The UI is published at `http://localhost:8098`. Its host binding is restricted
to localhost because the web interface has no authentication. Use an
authenticated reverse proxy before making it available to other hosts. The
container healthcheck verifies the web `/health` endpoint; it does not prove a
sync has completed.

Metadata sync writes to the mounted originals. Back up the library and run a
dry run before enabling writes. The current web image/Compose stack does not
include the PostgreSQL client, `rsync`, or backup destination mounts required
by the separate scripts in `script/backup/`.
