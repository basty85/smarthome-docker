# Klima – Lüftung & Wärmepumpe

NIBE VVM 500 (über myUplink) – Lüfterstufe abhängig von Außen- vs. Innentemperatur.

## Auf einen Blick

| Bedingung (20 min stabil) | Aktion auf `select.vvm_500_fan_speed` |
|---|---|
| Außen > Küche + 2 °C | `Speed 1` („Hitzeschutz“) |
| Außen < Küche − 1 °C | `Normal` |

Sensoren: `sensor.draussen_gw1100a_outdoor_temperature` (außen, GW1100A),
`sensor.kuche_innenraumklimasensor_temperatur` (Küche).

## Dateien

Alle Dateien liegen in [`homeassistant/config/packages/climate/`](../homeassistant/config/packages/climate/).

| Datei | Inhalt |
|---|---|
| [`climate_ventilation.yaml`](../homeassistant/config/packages/climate/climate_ventilation.yaml) | Automationen „Lüftung - Reduzieren“ / „Lüftung - Normal“ |
| [`climate_heatpump_template.yaml`](../homeassistant/config/packages/climate/climate_heatpump_template.yaml) | Template-Select `NIBE Lüftungsmodus` – zeigt `Speed 1` als „Hitzeschutz“ an |

## Regeln

- Template-Trigger prüfen beide Sensoren mit `is_number()` – beim HA-Start sind sie noch `unavailable`
  und würden sonst Template-Fehler werfen.
- Zwischen 1 °C kühler und 2 °C wärmer bleibt die aktuelle Stufe (Hysterese).
- Automation-IDs stammen aus der GUI und bleiben unverändert.
