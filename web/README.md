# 🌐 IMMICH ULTRA-SYNC – Web Interface

> Part of [IMMICH ULTRA-SYNC](../README.md) · Release 2.0

The `/web` directory provides an **optional browser-based interface** for managing
sync operations without using the command line.  
The CLI (`../script/immich_ultra_sync.py`) remains fully independent and is the
recommended approach for automated / server use.

---

## Table of Contents

- [Overview](#overview)
- [Directory structure](#directory-structure)
- [Quick start (local)](#quick-start-local)
- [Docker deployment](#docker-deployment)
  - [Build & run with Docker](#build--run-with-docker)
  - [Run with Docker Compose](#run-with-docker-compose)
- [Configuration](#configuration)
- [Security notes](#security-notes)
- [CLI vs Web – comparison](#cli-vs-web--comparison)
- [German documentation](#german-documentation)

---

## Overview

The web interface wraps the CLI script in a lightweight [Flask](https://flask.palletsprojects.com/)
application that provides:

- ✅ Visual status monitoring
- ✅ One-click sync with configurable options (dry_run, tags, albums, face_coordinates)
- ✅ Change detection before writing; `only_new` is retained in the UI for compatibility but is redundant
- ✅ Real-time log viewing
- ✅ REST API (`/api/status`, `/api/sync`, `/api/logs`, `/health`)

---

## Directory structure

```
web/
├── web_interface.py     # Flask application
├── templates/
│   └── index.html       # Single-page UI
├── requirements.txt     # Python dependencies, including Gunicorn
├── Dockerfile           # Web image (build context is the repository root)
├── README.md            # This file (English)
└── doc/de/README.md     # German documentation

docker-compose.yml       # Single Compose deployment at the repository root
```

---

## Quick start (local)

### Prerequisites

- Python 3.9+
- ExifTool installed and in `$PATH`
- Immich instance accessible via API

### Steps

```bash
# 1. Install dependencies
pip install -r web/requirements.txt

# 2. Set required environment variables
export IMMICH_INSTANCE_URL=http://your-immich-instance:2283
export IMMICH_API_KEY=your-api-key-here
export IMMICH_PHOTO_DIR=/path/to/your/library

# 3. Start the web server (from the repo root)
python3 web/web_interface.py
```

Open **http://localhost:5000** in your browser.

---

## Docker deployment

```bash
# Set FLASK_SECRET_KEY in the Compose environment, then run at the repository root:
docker compose config
docker compose up -d --build
```

The root `docker-compose.yml` is the only Compose deployment file. It builds
`web/Dockerfile` from the `faces_are_missing` branch, runs Gunicorn on container
port `8097`, and publishes `http://localhost:8098`. Its bind-mount paths are
relative to the root Compose file.

The Compose stack expects:

- `sync_config/immich-sync.yaml` with `IMMICH_INSTANCE_URL` and `IMMICH_API_KEY`.
- A writable, persistent `sync_config/` mount; the application stores its
  album cache and last-run state there.
- The external media volume named `smb-docker-volume-fotos-test`, mounted at
  `/mnt/Bilder_fotos_test`; update the volume and `IMMICH_PHOTO_DIR` together
  for another library.
- A persistent `./logs` directory and a `FLASK_SECRET_KEY` supplied outside
  version control.

The media mount is read-write. Back up the library and run a dry run before
writing metadata. The web service is manually triggered; Compose does not
schedule recurring syncs.

---

## Configuration

All configuration is passed via environment variables:

| Variable | Description | Default |
|---|---|---|
| `IMMICH_INSTANCE_URL` | **Required**. URL to your Immich instance; read from `sync_config/immich-sync.yaml` in Compose | – |
| `IMMICH_API_KEY` | **Required**. API key from Immich user settings; read from config in Compose | – |
| `IMMICH_PHOTO_DIR` | Path where the photo library is mounted | `/mnt/Bilder_fotos_test` in Compose |
| `TZ` | Timezone for correct date handling | `Europe/Berlin` |
| `IMMICH_LOG_FILE` | Path to the sync log file | `/app/logs/immich_ultra_sync.txt` in Compose |
| `FLASK_HOST` | Host for the local Flask development server | `127.0.0.1` |
| `FLASK_PORT` | Web server port | `5000` locally; `8097` in Compose |
| `FLASK_SECRET_KEY` | Required by Compose; set a unique secret outside version control | Not set |
| `FLASK_DEBUG` | Enable Flask debug mode | `false` |

---

## Security notes

> ⚠️ The web interface has **no built-in authentication**.

- **Local use:** `python3 web/web_interface.py` uses Flask's development server and defaults to `127.0.0.1`.
- **Docker use:** The container runs Gunicorn and binds internally; the Compose stack publishes the host port on `127.0.0.1` only.
- Do not publish the unauthenticated UI to other hosts. Use an authenticated reverse proxy before remote access.
- **Always set `FLASK_SECRET_KEY`** to a strong, random value in any non-local
  deployment.
- Sync operations run **synchronously** inside the request – best suited for
  smaller libraries or ad-hoc usage. For large libraries, use the CLI directly.

---

## CLI vs Web – comparison

| Feature | CLI | Web Interface |
|---|---|---|
| Deployment complexity | Low | Medium |
| Automation / cron | ✅ | ❌ |
| Visual status | ❌ | ✅ |
| Authentication | N/A | ❌ (use reverse proxy) |
| Large libraries | ✅ | ⚠️ (synchronous) |
| Docker support | ✅ | ✅ |
| All sync options | ✅ | ✅ (via UI checkboxes) |

**Recommendation:** Use the CLI for automated recurring syncs and the web
interface for manual, on-demand syncs or when you prefer a GUI.

---

## German documentation

Siehe [`doc/de/README.md`](doc/de/README.md) für die deutsche Dokumentation.
