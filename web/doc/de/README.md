# 🌐 IMMICH ULTRA-SYNC – Weboberfläche

> Teil von [IMMICH ULTRA-SYNC](../../README.md) · Release 2.0

Das Verzeichnis `/web` stellt eine **optionale browserbasierte Oberfläche** bereit,
mit der Sync-Vorgänge ohne Kommandozeile gesteuert werden können.  
Das CLI (`../../../script/immich_ultra_sync.py`) bleibt vollständig unabhängig und ist
die empfohlene Variante für automatisierte / serverseitige Nutzung.

---

## Inhaltsverzeichnis

- [Übersicht](#übersicht)
- [Verzeichnisstruktur](#verzeichnisstruktur)
- [Schnellstart (lokal)](#schnellstart-lokal)
- [Docker-Deployment](#docker-deployment)
  - [Build & Run mit Docker](#build--run-mit-docker)
  - [Betrieb mit Docker Compose](#betrieb-mit-docker-compose)
- [Konfiguration](#konfiguration)
- [Sicherheitshinweise](#sicherheitshinweise)
- [CLI vs. Weboberfläche – Vergleich](#cli-vs-weboberfläche--vergleich)

---

## Übersicht

Die Weboberfläche kapselt das CLI-Skript in einer leichtgewichtigen
[Flask](https://flask.palletsprojects.com/)-Anwendung und bietet:

- ✅ Visuelles Status-Monitoring
- ✅ Sync per Klick mit konfigurierbaren Optionen (dry_run, Tags, Alben, Gesichtskoordinaten)
- ✅ Metadatenvergleich vor dem Schreiben; `only_new` bleibt aus Kompatibilitätsgründen sichtbar, ist aber redundant
- ✅ Echtzeit-Log-Anzeige
- ✅ REST-API (`/api/status`, `/api/sync`, `/api/logs`, `/health`)

---

## Verzeichnisstruktur

```
web/
├── web_interface.py     # Flask-Anwendung
├── templates/
│   └── index.html       # Single-Page-UI
├── requirements.txt     # Python-Abhängigkeiten einschließlich Gunicorn
├── Dockerfile           # Web-Image (Build-Kontext ist das Repository-Root)
├── README.md            # Englische Dokumentation
└── doc/de/README.md     # Diese Datei

docker-compose.yml       # Einziger Compose-Stack im Repository-Root
```

---

## Schnellstart (lokal)

### Voraussetzungen

- Python 3.9+
- ExifTool installiert und im `$PATH`
- Erreichbare Immich-Instanz per API

### Schritte

```bash
# 1. Abhängigkeiten installieren
pip install -r web/requirements.txt

# 2. Umgebungsvariablen setzen
export IMMICH_INSTANCE_URL=http://deine-immich-instanz:2283
export IMMICH_API_KEY=dein-api-schluessel
export IMMICH_PHOTO_DIR=/pfad/zur/bibliothek

# 3. Webserver starten (vom Repo-Root aus)
python3 web/web_interface.py
```

Browser öffnen: **http://localhost:5000**

---

## Docker-Deployment

```bash
# FLASK_SECRET_KEY in der Compose-Umgebung setzen, dann im Repository-Root:
docker compose config
docker compose up -d --build
```

Die einzige Compose-Datei ist `docker-compose.yml` im Repository-Root. Sie
baut `web/Dockerfile` aus dem Branch `faces_are_missing`, startet Gunicorn auf
Container-Port `8097` und stellt die Oberfläche unter `http://localhost:8098`
bereit. Bind-Mount-Pfade beziehen sich auf das Verzeichnis der Compose-Datei.

Voraussetzungen des Compose-Stacks:

- `sync_config/immich-sync.yaml` mit `IMMICH_INSTANCE_URL` und `IMMICH_API_KEY`.
- Das Verzeichnis `sync_config/` muss dauerhaft und schreibbar sein; dort
  liegen auch Album-Cache und letzter Laufzeitpunkt.
- Das externe Volume `smb-docker-volume-fotos-test` muss vorhanden und
  schreibbar sein. Es wird nach `/mnt/Bilder_fotos_test` gemountet. Bei einer
  anderen Bibliothek müssen Volume und `IMMICH_PHOTO_DIR` zusammen angepasst
  werden.
- `./logs` speichert Logs dauerhaft. `FLASK_SECRET_KEY` außerhalb des
  Repositories setzen.

Das Medien-Volume ist schreibbar. Vor Schreibläufen ein Backup erstellen und
zuerst einen Trockenlauf durchführen. Compose plant keine wiederkehrenden
Synchronisierungen; der Sync wird manuell über die Oberfläche gestartet.

---

## Konfiguration

Alle Einstellungen werden über Umgebungsvariablen übergeben:

| Variable | Beschreibung | Standard |
|---|---|---|
| `IMMICH_INSTANCE_URL` | **Pflicht.** URL zur Immich-Instanz; in Compose aus `sync_config/immich-sync.yaml` | – |
| `IMMICH_API_KEY` | **Pflicht.** API-Schlüssel; in Compose aus der Konfigurationsdatei | – |
| `IMMICH_PHOTO_DIR` | Pfad der gemounteten Fotobibliothek | In Compose `/mnt/Bilder_fotos_test` |
| `TZ` | Zeitzone für korrekte Datumsbehandlung | `Europe/Berlin` |
| `IMMICH_LOG_FILE` | Pfad zur Sync-Logdatei | In Compose `/app/logs/immich_ultra_sync.txt` |
| `FLASK_HOST` | Host des lokalen Flask-Entwicklungsservers | `127.0.0.1` |
| `FLASK_PORT` | Webserver-Port | Lokal `5000`, in Compose `8097` |
| `FLASK_SECRET_KEY` | In Compose erforderlich; geheim halten und nicht einchecken | Nicht gesetzt |
| `FLASK_DEBUG` | Flask-Debug-Modus aktivieren | `false` |

---

## Sicherheitshinweise

> ⚠️ Die Weboberfläche verfügt über **keine eingebaute Authentifizierung**.

- **Lokale Nutzung:** `python3 web/web_interface.py` verwendet den Flask-Entwicklungsserver und bindet standardmäßig an `127.0.0.1`.
- **Docker:** Der Container verwendet Gunicorn; Compose veröffentlicht den Host-Port ausschließlich auf `127.0.0.1`.
- Die Oberfläche nicht ungeschützt für andere Hosts freigeben. Für Fernzugriff einen authentifizierten Reverse-Proxy verwenden.
- **`FLASK_SECRET_KEY` immer setzen** – und zwar auf einen langen, zufälligen Wert
  bei jeder Verwendung außerhalb des lokalen Entwicklungsrechners.
- Sync-Vorgänge laufen **synchron** innerhalb des HTTP-Requests – daher am besten
  für kleinere Bibliotheken oder manuelle Einzelläufe geeignet. Für große
  Bibliotheken empfiehlt sich der direkte CLI-Aufruf.

---

## CLI vs. Weboberfläche – Vergleich

| Merkmal | CLI | Weboberfläche |
|---|---|---|
| Installations­aufwand | Gering | Mittel |
| Automatisierung / Cronjob | ✅ | ❌ |
| Visuelle Statusanzeige | ❌ | ✅ |
| Authentifizierung | N/A | ❌ (Reverse-Proxy empfohlen) |
| Große Bibliotheken | ✅ | ⚠️ (synchron) |
| Docker-Unterstützung | ✅ | ✅ |
| Alle Sync-Optionen | ✅ | ✅ (per UI-Checkbox) |

**Empfehlung:** CLI für automatisierte, regelmäßige Syncs verwenden; die
Weboberfläche für manuelle Einzelsync-Vorgänge oder wenn eine grafische
Benutzeroberfläche bevorzugt wird.
