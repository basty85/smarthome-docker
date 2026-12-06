# Covers – Jalousien & Rolladen

Zeitgesteuerte Steuerung aller Jalousien und Rolladen in Home Assistant, plus wetterabhängige Beschattung im Sommerbetrieb.

## Auf einen Blick

| Cover | Typ | Morgens (Sonnenaufgang) | Mittags (Beschattung ²) | Abends (Sonnenuntergang) |
|---|---|---|---|---|
| Musikzimmer | Rolladen | offen | – | 30 |
| WC | Rolladen | offen | – | 30 |
| Gästezimmer (früher Büro) | Rolladen | offen | – | 30 |
| Bad | Rolladen | offen | – | 20 (Sichtschutz) |
| Esszimmer | Jalousie | 100 / 100 | – | 20 / 25 |
| Ankleide ³ | Jalousie | – (sonst 100 / 100, bei Beschattung ² 0 / 100) | – | – (sonst 30 / 0) |
| Wohnzimmer links | Jalousie | – | 20 / 40 | 100 / 100 ¹ |
| Wohnzimmer mitte | Jalousie | – | 60 / 40 | 100 / 100 ¹ |
| Wohnzimmer rechts | Jalousie | – | 20 / 45 | 100 / 100 ¹ |
| Kinderzimmer links / oben / rechts | Jalousie | – | – | 0 / 0 |
| Schlafzimmer links / oben / rechts | Jalousie | – | – | – |

Werte: Rolladen = Position, Jalousie = Position / Tilt.
**0 = geschlossen, 100 = offen** (gilt für Position und Tilt).

¹ Westseite: wird abends nach der Mittagsbeschattung wieder geöffnet.
² Nur wenn `binary_sensor.cover_beschattung` an ist – siehe [Beschattung](#beschattung-sommerbetrieb).
³ Derzeit aus allen Automationen entfernt (in `cover_morning` / `cover_evening` auskommentiert). Zum Reaktivieren Kommentare entfernen.

## Dateien

Alle Dateien liegen in [`homeassistant/config/packages/covers/`](../homeassistant/config/packages/covers/).

| Datei | Inhalt |
|---|---|
| [`cover_schedule.yaml`](../homeassistant/config/packages/covers/cover_schedule.yaml) | Automationen `cover_sunrise` / `cover_sunset` (nur Zeitpunkt) und Scripts `cover_morning` / `cover_evening` (Zielwerte pro Cover) |
| [`cover_shading.yaml`](../homeassistant/config/packages/covers/cover_shading.yaml) | Schalter `input_boolean.cover_sommerbetrieb`, `binary_sensor.cover_beschattung`, Automation `cover_noon_shading` + Script `cover_shading_noon` |
| [`cover_scripts.yaml`](../homeassistant/config/packages/covers/cover_scripts.yaml) | Helper `script.cover_blind_set` – setzt Position + Tilt in der richtigen Reihenfolge |
| [`cover_livingroom_scripts.yaml`](../homeassistant/config/packages/covers/cover_livingroom_scripts.yaml) | Manuelle Dashboard-Scripts `wohnzimmer_jalousien_auf` / `_zu` |
| [`cover_groups.yaml`](../homeassistant/config/packages/covers/cover_groups.yaml) | Gruppen `cover.rolladen`, `cover.jalousien_kinderzimmer`, `cover.jalousien_schlafzimmer`, `cover.terrasse_jalousien_westseite` |
| [`cover_awning_template.yaml`](../homeassistant/config/packages/covers/cover_awning_template.yaml) | Template-Cover „Pergola Seitenmarkise invertiert“ (Overkiz) |

## Ablauf

```
sun: sunrise ──► automation.cover_sunrise ──► script.cover_morning
sun: sunset  ──► automation.cover_sunset  ──► script.cover_evening
sun_next_noon ─► automation.cover_noon_shading ─► script.cover_shading_noon   (nur bei Beschattung)
                                                  │
                         Rolladen  ◄──────────────┤ cover.set_cover_position / open_cover
                         Jalousien ◄──────────────┘ script.cover_blind_set (parallel, 1 s Abstand)
```

## Beschattung (Sommerbetrieb)

| Entity | Bedeutung |
|---|---|
| `input_boolean.cover_sommerbetrieb` | Saisonschalter (Dashboard) – ersetzt das Umbenennen der `*_dynamic.rules` in OpenHAB |
| `binary_sensor.cover_beschattung` | **an** = Sommerbetrieb an **und** `sensor.weather_cloudiness_4h` < 75 % |

- **Mittags** (`sensor.sun_next_noon`, Sonnenhöchststand): Westseite Wohnzimmer beschatten. Abends öffnet `cover_evening` sie wieder.
- **Morgens**: Ankleide fährt runter mit offenen Lamellen (0 / 100) statt ganz zu öffnen – **derzeit deaktiviert** ³.
- Bewölkung kommt aus der OpenWeatherMap-Stundenvorhersage (+4 h, [`weather_template.yaml`](../homeassistant/config/packages/weather/weather_template.yaml)).
- Ist der Sensor nicht verfügbar, gilt die Beschattung als **aus** (sichere Seite: normaler Ablauf).
- Adaptive Cover Pro (Marketplace, ehem. HACS) ist installiert, aber **nicht** eingerichtet und wird nicht genutzt.

## Regeln für Jalousien (Position + Tilt)

Hardware: OPUS BRiDGE Aktoren, EnOcean **D2-05-02**, angebunden über `enoceanmqtt`
([`enoceanmqtt/config/mapping.yaml`](../enoceanmqtt/config/mapping.yaml)).
Position- und Tilt-Befehle sind **getrennte Telegramme** (`ANG=127` bzw. `POS=127` = „unverändert“).
Am Fahrtende stellt der Aktor die Lamellen selbst nach Fahrtrichtung ein – ein zu früh gesendeter Tilt geht verloren.

Deshalb Jalousien **immer** über `script.cover_blind_set` setzen:

| Richtung | Reihenfolge |
|---|---|
| runter (Ziel < aktuelle Position) | Position → warten bis erreicht (±2 %, max. 90 s) → 1 s → Tilt |
| hoch / gleich | Tilt → 2 s → Position |

Aufruf (nicht blockierend, mehrere Jalousien laufen parallel):

```yaml
- action: script.turn_on
  target:
    entity_id: script.cover_blind_set
  data:
    variables:
      blind: cover.esszimmer_jalousie_cover
      position: 20
      tilt: 25
```

Weitere Regeln:

- Rolladen haben **keinen Tilt** – nur `cover.set_cover_position` / `open_cover` / `close_cover`.
- Zwischen Befehlen an verschiedene Geräte **1 s Pause** (EnOcean-Funk, sonst gehen Telegramme verloren).
- Nur Entity-IDs und Standard-Actions (`cover.*`) verwenden, **keine GUI-Device-Actions** (`device_id`).

## Entities

| Entity | Raum | Typ | EnOcean-Adresse |
|---|---|---|---|
| `cover.music_studio_rolladen_cover` | Musikzimmer | Rolladen | 050BF81B |
| `cover.wc_rolladen_cover` | WC | Rolladen | 0507DFC4 |
| `cover.gastezimmer_rolladen_cover` | Gästezimmer | Rolladen | 0507C5A1 |
| `cover.bad_rolladen_cover` | Bad | Rolladen | 0507DFD9 |
| `cover.esszimmer_jalousie_cover` | Esszimmer | Jalousie | 050BF881 |
| `cover.ankleide_jalousie_cover` | Ankleide | Jalousie | 0507DF11 |
| `cover.wohnzimmer_jalousie_{links,mitte,rechts}_cover` | Wohnzimmer | Jalousie | 050BF2A4 / 050BF887 / 050BF866 |
| `cover.kinderzimmer_jalousie_{links,oben,rechts}_cover` | Kinderzimmer | Jalousie | 0507DEB1 / 0507DF6A / 0507DF21 |
| `cover.schlafzimmer_jalousie_{links,oben,rechts}_cover` | Schlafzimmer | Jalousie | 0507DD7A / 0507DFC6 / 0507DEE3 |

## Änderungen vornehmen

- **Zielwert ändern:** Zeile in `for_each` von `cover_morning` / `cover_evening` anpassen.
- **Cover hinzufügen:** Rolladen in den Rolladen-Block, Jalousie in den Jalousien-Block (mit Position + Tilt).
- **Zeitpunkt / Offset:** `offset` in den Automationen `cover_sunrise` / `cover_sunset`.
- **Testen ohne Sonnenstand:** Entwicklerwerkzeuge → Aktionen → `script.cover_evening`, `script.cover_shading_noon` oder `script.cover_blind_set`.
- **Beschattung saisonal:** `input_boolean.cover_sommerbetrieb` im Dashboard umschalten.
- Danach diese Datei aktualisieren.

## Herkunft

Übernommen aus OpenHAB (`01_deprecated/openhab/conf/rules/`).
OpenHAB nutzte die umgekehrte Skala (0 = offen, 1 = zu): `HA = 100 − OpenHAB × 100`.

| OpenHAB-Regel | Home Assistant |
|---|---|
| `sunrise_static.rules` | `cover_morning` |
| `sunset_static.rules` | `cover_evening` |
| `noon_dynamic.rules` | `cover_noon_shading` → `cover_shading_noon` |
| `sunrise_dynamic.rules` | Ankleide-Zeile in `cover_morning` |
| Umbenennen `.rules` ↔ `.rule` (Sommer/Winter) | `input_boolean.cover_sommerbetrieb` |
