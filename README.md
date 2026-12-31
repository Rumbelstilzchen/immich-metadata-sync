# 📸 IMMICH ULTRA-SYNC 
*v1.5*  
**!** This tool requires the image editing program Immich.
> Versioning note: see CHANGELOG.

![Python Tests](https://github.com/Rumbelstilzchen/immich-metadata-sync/actions/workflows/pytest.yml/badge.svg)

---


## Project Overview: immich-metadata-sync

The [immich-metadata-sync](https://github.com) utility is a specialized Python script designed to act as a bridge, writing **changes made within Immich** (such as person tags, time corrections, or GPS data) back into the **physical image files**.

### Core Functionality
It extracts metadata from the [Immich API](https://api.docs.immich.app) and uses [ExifTool](https://exiftool.org) to write it directly into the original files or sidecars. This makes information that is normally "trapped" inside the Immich database visible to external programs like **Windows Explorer**, **IrfanView**, or **XnView**.


### 👍 Pros
*   **Data Sovereignty:** Your manual efforts (e.g., naming faces or fixing timestamps) are saved into the file itself, remaining independent of the Immich database.
*   **Interoperability:** Enables a seamless workflow between the Immich web interface and professional desktop photo management software.
*   **No Vendor Lock-in:** You can migrate to other services at any time without losing the metadata organized within Immich.
*   **Automation:** Can be easily integrated as a [Docker container](https://www.docker.com) or via cron jobs to keep your library permanently in sync.

### ⚠️ Important Considerations
*   **Backup Required:** Since the tool writes directly to your originals, a current backup of your library is mandatory before use.
*   **Hash Changes:** Embedding metadata alters the file's binary hash. This may cause Immich to flag files as "modified" during re-scans.
*   **Performance:** Rewriting thousands of files via API and ExifTool is resource-intensive and puts significant load on your CPU and disk I/O.
*   **Beta Status:** Because [Immich](https://github.com) is in rapid development, the tool may require frequent updates to stay compatible with new API versions.


**Recommendation:** Ideal for "Standard Upload" users who want their local files to remain perfectly tagged for offline use.

---

 
## Table of Contents
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
  - [Web Interface](#-web-interface-v20)
  - [Command Line](#command-line-options)
    - [People](#people)
    - [Tags](#tags)
    - [GPS](#gps)
    - [Captions](#captions)
    - [Time](#time)
    - [Rating & Favorites](#rating--favorites)
    - [Album Synchronization](#album-synchronization)
    - [Face Coordinates (MWG-RS)](#face_coordinates-mwg-rs)
- [Backup](#backup)
- [Documentation](#documentation)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Contributing](#contributing)

## Features

`immich_ultra_sync.py` connects to your Immich instance with an API key, fetches asset metadata, maps Immich paths to the mounted library, and writes values into EXIF/XMP:

- **People** → `XMP-dc:Subject`, `IPTC:Keywords`, `XMP-digiKam:TagsList`, `XMP:HierarchicalSubject`
- **Tags** → keywords and hierarchical XMP subjects
- **GPS** → `GPSLatitude`, `GPSLongitude`, `GPSAltitude`
- **Captions** → `XMP-dc:Description`, `EXIF:ImageDescription`, `IPTC:Caption-Abstract`
- **Time** → currently disabled; the CLI accepts `--time` but no date fields are written
- **Rating** → `Rating`, `RatingPercent` (star rating 0–5)
- **Favorite** → `XMP:Label` (`Favorite`) — tracked independently from star rating
- **Albums** → `XMP-iptcExt:Event`, `XMP:HierarchicalSubject` and `EXIF:UserComment` → Windows "Kommentare" (when `--albums` flag is used)
- **Face Coordinates** → MWG-RS `RegionInfo` and MPRI `RegionInfoMP` regions (opt-in with `--face_coordinates`)

The sync compares desired values with the current file metadata before writing. This change detection is always performed; `--only_new` is retained for compatibility but does not enable a separate mode. Time synchronization is currently disabled in the implementation.

## Requirements

- Python 3.9 or higher
- ExifTool
- Required Python packages:
  - `requests`
  - `tqdm` (optional, for progress bars)
  - `flask` (optional, for web interface)
  - `gunicorn` (web container server)
- Docker (optional, for containerized deployment)

## Installation

### 🐳 Using Docker

This branch uses the root [`docker-compose.yml`](docker-compose.yml) to run the web interface. The only Dockerfile is [`web/Dockerfile`](web/Dockerfile); there is no separate root CLI Docker image definition. See the [runbook](runbook.md) for deployment steps. Previously published Docker Hub images may not contain the current branch.

### Local Installation

1. Clone the repository:
```bash
git clone https://github.com/Rumbelstilzchen/immich-metadata-sync.git
cd immich-metadata-sync
```

2. Install ExifTool:
```bash
# On Ubuntu/Debian
sudo apt-get install libimage-exiftool-perl

# On macOS
brew install exiftool

# On Windows
# Download from https://exiftool.org/
```

3. Install Python dependencies:
```bash
pip install -r requirements.txt
pip install -r web/requirements.txt  # Optional web interface
```
## Configuration

Set these environment variables or provide a config file with `--config`.
Supported config formats are YAML, INI, `.env`, and JSON. The default file is
`config/immich-sync.yaml`.

| Variable | Description | Default |
| --- | --- | --- |
| `IMMICH_INSTANCE_URL` | **Required**. URL to your Immich instance (e.g., `http://immich:2283`) | - |
| `IMMICH_API_KEY` | **Required**. API key from Immich user settings | - |
| `IMMICH_PHOTO_DIR` | Path where the photo library is mounted inside the container | `/library` |
| `TZ` | Timezone for correct date handling | `Europe/Berlin` |
| `IMMICH_LOG_FILE` | Path to the log file | `immich_ultra_sync.txt` |
| `CAPTION_MAX_LEN` | Max length for captions before truncation | `2000` |
| `IMMICH_ALBUM_CACHE_TTL` | Album cache lifetime in seconds | `86400` (24 hours) |
| `IMMICH_ALBUM_CACHE_MAX_STALE` | Maximum age for stale cache fallback in seconds | `604800` (7 days) |
| `IMMICH_LOG_FORMAT` / `IMMICH_STRUCTURED_LOGS` | Set to `json` or `true` to emit structured JSON log lines (key/value) | text |



## Usage

### 🌐 Web Interface (v2.0)

The optional web interface lives in [`/web`](web/). Its Dockerfile is in that directory; deployment is defined once in the repository-root [`docker-compose.yml`](docker-compose.yml).

```bash
# Install web dependencies
pip install -r web/requirements.txt

# Start the web server (from the repo root)
python3 web/web_interface.py
```

Then open http://localhost:5000 in your browser. The web interface provides:
- Visual status monitoring
- One-click sync with configurable options
- Real-time log viewing
- Sync history tracking

Configure the web server with environment variables:
- `FLASK_PORT` - Port to run on (default: 5000)
- `FLASK_HOST` - Host to bind to (default: 127.0.0.1 for localhost only)
- `FLASK_DEBUG` - Enable debug mode (default: false)
- `FLASK_SECRET_KEY` - Required by the Compose stack; secret value, not web authentication

**Security Notes:**
- The web interface has no authentication. The Compose stack binds its host port to localhost; use an authenticated reverse proxy before making it remotely reachable.
- The Compose deployment uses Gunicorn. Local `python3 web/web_interface.py` is for development.
- Sync requests run synchronously and are intended for manual, smaller-library runs.

See **[web/README.md](web/README.md)** for the full web interface documentation,
including Docker deployment and a CLI vs. Web comparison.  
German documentation: [web/doc/de/README.md](web/doc/de/README.md)

### Quick Start

1. Configure `sync_config/immich-sync.yaml` with the Immich URL and API key.
2. Set `FLASK_SECRET_KEY` in the Compose environment and ensure the external media volume in `docker-compose.yml` exists and is writable.
3. Start the stack with `docker compose up -d --build` and open `http://localhost:8098`.
4. Preview changes with a dry run before writing. After syncing, trigger an "Offline Assets Scan" in Immich to re-index updated files.

## Command Line Options

```bash
# Sync all metadata including albums
python3 script/immich_ultra_sync.py --all --albums

# Sync only people and albums
python3 script/immich_ultra_sync.py --people --albums

# Preview what would be synced (dry_run)
python3 script/immich_ultra_sync.py --all --albums --dry_run

# Sync people names and face coordinates
python3 script/immich_ultra_sync.py --people --face_coordinates

# Resume from previous run
python3 script/immich_ultra_sync.py --all --resume

# Export statistics
python3 script/immich_ultra_sync.py --all --export-stats json
```

Common flags:
- `--all` - Enable the main modes (`people`, `gps`, `caption`, `time`, `rating`, `tags`); time is currently a no-op
- `--tags` - Sync Immich tags to keywords and hierarchical XMP fields
- `--albums` - Sync album information to XMP metadata (opt-in, not included in `--all`)
- `--face_coordinates` - Sync face bounding boxes as MWG-RS regions to XMP (opt-in, not included in `--all`)
- `--dry_run` - Preview without writing
- `--only_new` - Compatibility flag; change detection is always performed
- `--resume` / `--clear-checkpoint` - Continue or reset progress
- `--clear-album-cache` - Clear the album cache before running (forces fresh fetch from API)
- `--export-stats json|csv` - Capture run statistics
- `--log-level {DEBUG,INFO,WARNING,ERROR}` - Set logging verbosity


### Change detection

Change detection runs for every sync, regardless of `--only_new`:
1. Reads current EXIF/XMP values from the file
2. Compares them with the desired values from Immich
3. Only writes if differences are detected (e.g., Rating 0 → 4)

**Example:**
```bash
# Writes only fields whose values differ
python3 script/immich_ultra_sync.py --all

# --only_new is accepted but does not change this behavior
python3 script/immich_ultra_sync.py --all --only_new
```

---

## People

Syncing detected people writes person names (when available) into several metadata locations so other tools can pick them up.

**XMP/IPTC/EXIF fields used:**
- `XMP-dc:Subject` (values use the `Personen/` hierarchy)
- `IPTC:Keywords`
- `XMP-digiKam:TagsList`
- `XMP:HierarchicalSubject`

**Command-line flags (relevant):**
- `--people`  
  Enable syncing of person names and canonical person metadata (included in `--all`).
- `--dry_run`
  Preview changes without writing. `--only_new` is accepted but is redundant.
- `--resume` / `--clear-checkpoint`  
  (General flags) Continue or reset progress between runs.

**Notes:**
- Person names are taken from Immich's person database. Unnamed detections are skipped when writing names.
- Combining `--people` with `--face_coordinates` will write both names and region boxes (region names come from `--people`).

**Examples:**
```bash
# Sync only people names
python3 script/immich_ultra_sync.py --people

# Preview what would change (no writes)
python3 script/immich_ultra_sync.py --people --dry_run
```

## Tags

The `--tags` mode syncs Immich tags to `Keywords`, `XMP-dc:Subject`,
`XMP-digiKam:TagsList`, and `XMP:HierarchicalSubject`. Values are sorted for
stable comparisons. Person and album hierarchy values are handled by their
own modes. Tags are included in `--all`.

## GPS

GPS coordinates from Immich are written back into standard EXIF GPS tags so maps and other geo-aware tools can read them.

**EXIF fields used:**
- `GPSLatitude`
- `GPSLongitude`
- `GPSAltitude`
- `GPSLatitudeRef`, `GPSLongitudeRef`, `GPSAltitudeRef` (as applicable)

**Command-line flags (relevant):**
- `--gps`  
  Enable syncing of GPS coordinates (included in `--all`).
- `--dry_run`
  Preview changes without writing. `--only_new` is accepted but redundant.

**Notes:**
- Coordinates are written in EXIF format appropriate for the file type.
- If no GPS data is present in Immich for an asset, no GPS tags will be written or existing GPS tags will be left unchanged unless the tool explicitly clears them (not the default).

**Examples:**
```bash
# Sync GPS coordinates
python3 script/immich_ultra_sync.py --gps

# Sync GPS coordinates but do not write files (dry run)
python3 script/immich_ultra_sync.py --gps --dry_run
```


## Captions

Captions and descriptions from Immich are synced into IPTC/XMP caption fields.

**XMP/IPTC fields used:**
- `XMP:Description`
- `IPTC:Caption-Abstract`

**Command-line flags (relevant):**
- `--caption`  
  Enable syncing of captions/descriptions (included in `--all`).
- `--dry_run`
  Preview changes without writing. `--only_new` is accepted but redundant.

**Environment variables:**
- `CAPTION_MAX_LEN` — Maximum caption length before truncation (default: `2000`).

**Notes:**
- Captions longer than `CAPTION_MAX_LEN` will be truncated to avoid excessively large metadata blocks.
- Character encoding follows ExifTool defaults; if you need a particular charset, ensure your environment and ExifTool configuration support it.

**Examples:**
```bash
# Sync captions from Immich
python3 script/immich_ultra_sync.py --caption

# Preview caption changes only
python3 script/immich_ultra_sync.py --caption --dry_run
```


## Time

Time synchronization is currently disabled in `build_exif_args()`. The CLI
still accepts `--time`, and `--all` includes that mode, but neither currently
writes date metadata. Do not rely on this branch to apply Immich date changes.


## Rating & Favorites

Star ratings and favorites are now tracked **independently** in the file metadata, for full compatibility with third-party image management tools (Windows Explorer, Lightroom, digiKam, Darktable, XnView, etc.).

**Star Rating (0–5) fields currently written:**

| Target Tag | Description |
|---|---|
| `Rating` | Generic EXIF rating (for broad compatibility) |
| `RatingPercent` | Percentage (rating × 20, e.g. 3 stars = 60%) |

**Rating logic:**
- If `exifInfo.rating` is present → use it directly
- Else if `asset.rating` is present → use it
- Else if asset is a favorite → fallback to 5 stars
- Otherwise → 0 stars

**Favorite logic:**
- If `isFavorite=true` → set `XMP:Label=Favorite`
- If `isFavorite=false` → clear `XMP:Label`

**Favorite/Heart fields (independent of star rating):**

| Target Tag | Value |
|---|---|
| `XMP:Label` | `Favorite` (if favorited), empty (if not) |
**Note:** A non-favorite clears `XMP:Label`; use a separate metadata field for custom color labels.

**Command-line flags (relevant):**
- `--rating`  
  Enable syncing of favorites/ratings (included in `--all`).
- `--dry_run`
  Preview changes without writing. `--only_new` is accepted but redundant.

**Notes:**
- Star rating and favorite status are written independently. A photo can be a favorite without a 5-star rating, or have a star rating without being a favorite.
- The fallback "favorite → 5 stars" only applies when no explicit star rating is set.
- `RatingPercent` is computed as `rating * 20` for tools that use percentage-based ratings.

**Examples:**
```bash
# Sync favorites and ratings
python3 script/immich_ultra_sync.py --rating

# Preview rating updates only
python3 script/immich_ultra_sync.py --rating --dry_run
```

General reminder: `--all` enables `people`, `gps`, `caption`, `time`, `rating`, and `tags`. Time is currently inactive; `--albums` and `--face_coordinates` remain opt-in.


## Album Synchronization

The `--albums` flag enables syncing of Immich album assignments into XMP metadata fields. This allows you to preserve your album organization when exporting photos or using other tools that support XMP metadata.

**XMP Fields Used:**
- `XMP-iptcExt:Event` - Primary album name (IPTC Extension standard)
- `XMP:HierarchicalSubject` - All albums as hierarchical keywords (e.g., `Albums|Summer 2024`)
- `EXIF:UserComment` → Windows "Kommentare"

**Performance:** Album information is fetched once at startup via a single API call (`GET /albums`), ensuring minimal performance impact even for large libraries. The album data is cached on disk with a configurable TTL (Time To Live) to avoid repeated API calls on subsequent runs.

### Album Cache Behavior

When `--albums` is enabled, the script maintains a persistent cache of album assignments:
- **Cache TTL**: By default, the cache is valid for 24 hours (`IMMICH_ALBUM_CACHE_TTL`). Within this period, the script uses the cached data instead of fetching from the API.
- **Stale Fallback**: If the API fetch fails, the script attempts to use stale cache data up to 7 days old (`IMMICH_ALBUM_CACHE_MAX_STALE`) as a fallback.
- **Cache Location**: The cache and last-run state are stored in the repository's `config/` directory (at `/app/config` in the container).
- **Clearing Cache**: Use `--clear-album-cache` to force a fresh fetch from the API, ignoring any existing cache.

**Example:**
```bash
# First run fetches from API and caches the result
python3 script/immich_ultra_sync.py --all --albums

# Subsequent runs within 24 hours use the cache (much faster)
python3 script/immich_ultra_sync.py --all --albums

# Force fresh fetch by clearing the cache
python3 script/immich_ultra_sync.py --all --albums --clear-album-cache
```

## Face Coordinates (MWG-RS)

The `--face_coordinates` flag enables syncing of Immich face detection bounding boxes into XMP metadata as MWG-RS (Metadata Working Group Region Structure) regions. This allows tools like Lightroom, digiKam, and other MWG-RS-aware applications to display face regions.

**How it works:**
- Immich provides pixel bounding boxes (X1/Y1/X2/Y2) and image dimensions for each detected face
- The script converts these to normalized MWG-RS coordinates (center X/Y, width, height in 0–1 range)
- Regions are written as MWG-RS `RegionInfo` and MPRI `RegionInfoMP`, with `Type=Face` and `Name=<person name>`

**Notes:**
- `--face_coordinates` is opt-in and not included in `--all`
- Requires Immich API to return face bounding box data in the asset details (available in recent Immich versions)
- Unnamed persons are skipped
- Stale face regions are cleared when the API returns no named face regions

## Backup

Separate backup scripts are present under `script/backup/`, but the current web
Compose service is not a backup container: it does not install the PostgreSQL
client or `rsync`, and it does not mount backup destinations.

### Separate backup-script capabilities

- Automated database backups using existing Immich backups or direct PostgreSQL dumps
- Full library backup with rsync
- USB drive automount and backup
- Cron job automation
- Backup verification and manifest

These scripts are not provided by the current web Compose service. It does not
include the PostgreSQL client or `rsync`, nor does it mount database or backup
destinations. Do not execute them in the web container; build and configure a
separate backup image first. See `script/backup/BACKUP_SETUP.md` for the legacy
setup requirements.

---

## Documentation

- **Docker environment setup:** [runbook.md](runbook.md)  
- **Technische Dokumentation:** [doc/de/immich-metadata-sync.md](doc/de/immich-metadata-sync.md) (German)
- **Web Interface documentation:** [web/README.md](web/README.md)  
  - German: [web/doc/de/README.md](web/doc/de/README.md)
- **German documentation:** see [doc/de](doc/de/)
  - [Technical Documentation](doc/de/immich-metadata-sync.md) (German)
  - [Setup Guide](doc/de/Einrichtung.md) (German)
  - [Internal Details](doc/de/immich-interna.md) (German)
  - [EXIF Mapping Table](doc/de/immich_exif_mapping.md) (German)

## Troubleshooting

### Common Issues

**ExifTool not found:**
- Make sure ExifTool is installed and in your PATH
- Run `exiftool -ver` to verify

**API connection errors:**
- Verify `IMMICH_INSTANCE_URL` and `IMMICH_API_KEY` are correct
- Check network connectivity between the script and Immich instance

**Files not found:**
- The script now performs automatic validation of `IMMICH_PHOTO_DIR` at startup
- If the directory doesn't exist or is empty, the script will exit with helpful error messages
- During processing, if >90% of assets have "file not found" errors, the script will log warnings about potential mount/configuration issues
- Ensure `IMMICH_PHOTO_DIR` points to the correct library mount
- Check path segments configuration (`IMMICH_PATH_SEGMENTS`)
- Verify Docker volume mounts match your `IMMICH_PHOTO_DIR` configuration
- Example: If Immich stores files in `/mnt/media/library` on the host, use volume mount `/mnt/media/library:/library` and set `IMMICH_PHOTO_DIR=/library`

**Path segment mismatches:**
- If >50% of assets have path segment mismatches, the script will log detailed troubleshooting hints
- Check the structure of `originalPath` in Immich (visible in asset details)
- Set `IMMICH_PATH_SEGMENTS` to match the number of path components after your mount point
- Example: For path `library/user/2024/photo.jpg` with `IMMICH_PHOTO_DIR=/library`, set `IMMICH_PATH_SEGMENTS=3`

**Performance issues:**
- Change detection always skips fields already matching Immich; `--only_new` is redundant
- Enable album cache to reduce API calls
- Adjust batch size via `IMMICH_ASSET_BATCH_SIZE`

## Development

### Project Structure

The project has been refactored into modules for better maintainability:

```
script/
├── immich_ultra_sync.py  # Main orchestration script
├── utils.py              # Utility functions and constants
├── api.py                # API-related functions and RateLimiter
├── debug_single_asset.py # Single-asset debugging helper
└── exif.py               # EXIF/XMP metadata handling

web/                      # Optional web interface
├── web_interface.py      # Flask application
├── templates/
│   └── index.html        # Browser UI
├── requirements.txt      # Web-specific dependencies
├── Dockerfile            # Web image (Gunicorn)
├── README.md             # Web interface documentation (English)
└── doc/de/README.md      # Web interface documentation (German)

docker-compose.yml        # Single root deployment stack for the web service
```

### Running Tests

```bash
# Run with pytest
pytest tests/ -v

# Run with unittest
python -m unittest discover -s tests -p "test_*.py" -v
```

### Maintenance Notes

- ExifTool stay-open mode and rate limiting keep performance high while avoiding API overload
- Logs are written to the configured `IMMICH_LOG_FILE`
- Current metadata comparison skips writes when desired values are already present
- The codebase follows modular design for easier maintenance and testing

## Contributing

We welcome contributions from the community! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Code of conduct and contribution guidelines
- Development setup instructions
- Testing requirements
- Pull request process
- Coding standards

Whether it's bug reports, feature suggestions, or code contributions, your input helps make IMMICH ULTRA-SYNC better for everyone!
