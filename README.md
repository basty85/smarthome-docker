# 🏠 Smarthome Docker

Docker-basiertes Smarthome auf Basis von **Home Assistant**. Die komplette Konfiguration ist versioniert,
Laufzeitdaten der Container bleiben außerhalb von Git.

> ⚠️ Dieses Verzeichnis ist direkt in die laufenden Container gemountet – jede Dateiänderung ist sofort live.
> Keine Checkouts alter Stände, kein `git stash` / `git reset --hard` im Arbeitsverzeichnis.

## Dienste

| Container | Image | Zweck | Web-UI |
|---|---|---|---|
| `homeassistant` | `ghcr.io/home-assistant/home-assistant` | Zentrale Automatisierung | http://&lt;host&gt;:8123 |
| `mosquitto` | `eclipse-mosquitto` | MQTT-Broker (enoceanmqtt ↔ HA) | – (Port 1883) |
| `enoceanmqtt` | `makgitdev/ha_enoceanmqtt_dev-aarch64` | EnOcean USB300 → MQTT (OPUS BRiDGE Jalousien/Rolladen) | – |
| `zwavejs` | `zwavejs/zwave-js-ui` | Z-Wave (Aeotec Z-Stick 7), HA via WebSocket :3000 | http://&lt;host&gt;:8091 |
| `music-assistant-server` | `ghcr.io/music-assistant/server` | Musik / Spotify | http://&lt;host&gt;:8095 |

Alle Container laufen mit `network_mode: host`. Versionen sind in [`docker-compose.yml`](docker-compose.yml) fest gepinnt.

## Struktur

```text
smarthome-docker/
├── docker-compose.yml
├── docs/                         # Doku pro Thema (siehe unten)
├── homeassistant/config/
│   ├── configuration.yaml
│   ├── automations.yaml          # nur GUI-erstellte Automationen
│   ├── packages/                 # YAML-Konfiguration nach Thema
│   │   ├── covers/               # Jalousien, Rolladen & Beschattung
│   │   ├── lighting/             # Bewegungslicht
│   │   ├── climate/              # Lüftung / Wärmepumpe
│   │   ├── energy/               # PV, Batterie, Zähler
│   │   └── weather/              # Wettervorhersage-Sensoren
│   └── custom_components/        # solaredge_modbus versioniert, Marketplace-Komponenten (ehem. HACS) ignoriert
├── enoceanmqtt/config/           # enoceanmqtt.conf (Geräte), mapping.yaml (EEP → HA)
├── mosquitto/config/
├── zwavejs/config/
├── music-assistant/data/         # Laufzeitdaten, nicht in Git
├── backups/                      # lokale Backups, nicht in Git
└── 01_deprecated/                # altes OpenHAB/Homegear-Setup (Referenz, nicht in Git)
```

## Dokumentation

| Thema | Doku |
|---|---|
| Jalousien, Rolladen & Beschattung | [docs/covers.md](docs/covers.md) |
| Lüftung & Wärmepumpe | [docs/climate.md](docs/climate.md) |

Regeln für Änderungen (auch für Copilot): [.github/copilot-instructions.md](.github/copilot-instructions.md).

## Bedienung

```bash
docker compose up -d                         # alles starten
docker compose restart homeassistant         # HA neu starten (nötig nach Änderungen an packages/)
docker compose logs -f homeassistant         # Logs

# HA-Konfiguration prüfen (vor jedem Commit)
docker exec homeassistant python -m homeassistant --script check_config -c /config
```

Automationen und Scripts lassen sich alternativ in HA unter *Entwicklerwerkzeuge → YAML* neu laden.

## Updates

1. Version in `docker-compose.yml` anpassen, `docker compose pull <dienst>`
2. Bei HA: `check_config` mit dem neuen Image gegen eine **Kopie** der Config
3. Container stoppen, Backup nach `backups/`, `docker compose up -d <dienst>`
4. Logs auf `ERROR` prüfen (Custom Integrations!)

Custom Integrations werden über den **Marketplace** aktualisiert (seit HA 2026.11 im Core, ersetzt HACS).

## Netzwerk & Zugriff

| | |
|---|---|
| URL Home Assistant (intern + extern) | `https://home.sebastianmeyer.org` |
| URL Music Assistant | `https://music.sebastianmeyer.org` (eigener Proxy-Host, im HA-Dashboard als iframe-Tab) |
| Reverse Proxy | Nginx Proxy Manager auf `192.168.1.51` (Admin :81), Websockets an |
| Zertifikat | Sectigo Wildcard `*.sebastianmeyer.org` inkl. Intermediate, gültig bis **12.03.2027** |
| DNS im Heimnetz | UniFi-Gateway `192.168.1.1` – alle Geräte nutzen es als DNS (kein `8.8.8.8` direkt) |
| Lokale DNS-Einträge | `home.` / `music.sebastianmeyer.org → 192.168.1.51` (UniFi Policy Table) |
| Öffentliches DNS (IONOS) | `home` = A-Record via Dynamic DNS, `music` = CNAME auf `home` |
| Notzugang ohne Proxy | `http://192.168.1.37:8123` |

`external_url` / `internal_url` stehen in `configuration.yaml` (UI dafür gesperrt).

## Hardware

- **EnOcean:** USB300 (FTDI FT232R) → `/dev/enocean`
- **Z-Wave:** Aeotec Z-Stick 7 (CP2102N) → `/dev/zwave`
- USB-Geräte sind über `/dev/serial/by-id/…` gemappt (stabil über Reboots).

## Historie

- **2018 – Juni 2026:** OpenHAB + Homegear (liegt in `01_deprecated/`, Git-Stand auf Commit `6c6f9c3`)
- **seit Juni 2026:** Home Assistant, EnOcean über enoceanmqtt statt Homegear
