# Copilot Instructions – smarthome-docker

Docker-basiertes Smarthome mit **Home Assistant** (+ Mosquitto, enoceanmqtt, Z-Wave JS UI, Music Assistant).
Das alte OpenHAB/Homegear-Setup liegt nur noch als Referenz in `01_deprecated/`.

## Dokumentation immer mitpflegen

- Jede Änderung an Automationen, Scripts, Gruppen, Zielwerten oder Entities **muss** im selben Commit
  in der passenden Datei unter [`docs/`](../docs/) nachgezogen werden (z. B. [`docs/covers.md`](../docs/covers.md)).
- Gibt es für ein Thema noch keine Doku, `docs/<thema>.md` nach dem Muster von `docs/covers.md` anlegen
  („Auf einen Blick“-Tabelle, Dateien, Ablauf, Regeln, Entities, Änderungen vornehmen).
- Doku auf Deutsch, knapp, Tabellen statt Fließtext.

## Arbeitsverzeichnis = Live-Config

- Das Repo ist direkt per Volume in die laufenden Container gemountet. Jede Dateiänderung ist sofort live.
- Keine Branch-Wechsel / Checkouts auf alte Stände, kein `git stash` / `git reset --hard` im Arbeitsverzeichnis –
  das ändert sofort die laufende Konfiguration.
- Container schreiben als root: Laufzeitdaten (`*/data/`, `.storage/`, Datenbanken, Logs, Marketplace-Komponenten, ehem. HACS)
  gehören nicht in Git, sondern in `.gitignore`. Neue Volumes sofort ignorieren.

## Home Assistant – Struktur

- YAML-Konfiguration liegt thematisch in `homeassistant/config/packages/<thema>/`
  (`covers`, `lighting`, `climate`, `energy`, `weather`), geladen rekursiv über `!include_dir_named packages`.
- **Dateinamen müssen repo-weit eindeutig sein** (Dateiname = Package-Name) → Präfix pro Thema
  (`cover_*`, `light_*`, `climate_*`, `pv_*`, `weather_*`).
- `automations.yaml` / `scripts.yaml` / `scenes.yaml` bleiben für GUI-erstellte Objekte.
  Bewährte GUI-Automationen in das passende Package überführen.
- Automationen bestimmen nur den **Zeitpunkt**, die Logik/Zielwerte stehen in **Scripts**.
- Nur Entity-IDs und Standard-Actions verwenden (`cover.set_cover_position`, `light.turn_on`, …),
  **keine GUI-Device-Actions** (`device_id`, `type: …`).
- Aktuelle Syntax: `triggers:` / `actions:` / `action:` / `trigger:` (nicht `service:` / `platform:`).
- Bestehende `id`s und `unique_id`s nie ändern (sonst neue Entities, Historie/Dashboards brechen).
  Script-IDs, die im Dashboard genutzt werden, beibehalten.
- Wiederkehrende Werte als `repeat: for_each`-Tabelle (eine Zeile pro Gerät), keine YAML-Anker.
- Kommentare in YAML auf Deutsch.

## Covers (Details: [`docs/covers.md`](../docs/covers.md))

- Position/Tilt: **0 = zu, 100 = offen**.
- **Rolladen** (nur Position) und **Jalousien** (Position + Tilt) getrennt behandeln.
- Jalousien immer über `script.cover_blind_set` setzen
  (runter: Position → warten bis erreicht → Tilt; hoch: Tilt → Pause → Position).
- Zwischen Befehlen an verschiedene EnOcean-Geräte **1 s Pause**.

## Validieren

Vor jedem Commit von HA-Konfiguration:

```bash
docker exec homeassistant python -m homeassistant --script check_config -c /config
```

Packages, Gruppen und neue Scripts brauchen danach einen HA-Neustart (`docker compose restart homeassistant`).

## Updates der Plattformen

- Image-Versionen in `docker-compose.yml` sind **fest gepinnt** (kein `:latest` / `:stable`).
- Vor einem Update: neues Image pullen, `check_config` mit dem neuen Image gegen eine **Kopie** der Config
  (nie read-write gegen die Live-Config), Container stoppen, Backup nach `backups/`, dann starten.
- Danach Logs auf `ERROR` prüfen – besonders Custom Integrations (Requirement-Konflikte mit HA Core).

## Git

- Conventional Commits auf Englisch (`feat(covers): …`, `fix: …`, `chore: …`).
- Pre-commit-Hooks (detect-secrets, check-yaml, …) laufen beim Commit; keine Secrets committen (`.env`, Keys).
- Hauptbranch: `master`.
