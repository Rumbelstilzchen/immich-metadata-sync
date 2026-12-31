# Docker Compose deployment

The source of truth is the repository-root [`docker-compose.yml`](docker-compose.yml).
It builds the web image from `web/Dockerfile` and the `faces_are_missing`
repository branch; there is no second Compose file under `web/`.

The current stack:

- Runs `immich-metadata-sync-web` with Gunicorn on container port `8097`.
- Publishes the UI at `127.0.0.1:8098`, since the UI has no authentication.
- Mounts `./sync_config` at `/app/config` for `immich-sync.yaml` and persistent
  sync state, `./logs` at `/app/logs`, and the external
  `smb-docker-volume-fotos-test` at `/mnt/Bilder_fotos_test`.
- Requires `FLASK_SECRET_KEY` in the Compose environment.
- Healthchecks the web `/health` endpoint.

The external media volume must already exist and be writable. The configuration
directory must also be writable because it stores cache and last-run state.
Bind-mount paths are relative to the location of this Compose file.

Start or update the service with:

```bash
docker compose up -d --build
```

Keep the UI on localhost or put it behind an authenticated reverse proxy before
allowing access from other hosts. The media library is modified in place; keep
a backup and preview a sync before enabling writes.
