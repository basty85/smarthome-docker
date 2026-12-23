# Energie – PV, Batterie & Netz (SolarEdge)

PV-Anlage SolarEdge SE10K (PV) + SE4000H (Batterie LG RESU, Zähler M1), eingebunden per Modbus (`solaredge_modbus_multi`).

## Auf einen Blick

| Kennzahl | Entity | Formel |
|---|---|---|
| Eigenverbrauchsquote | `sensor.pv_selfconsumption_ratio` | (Erzeugung − Einspeisung) / Erzeugung (Tag) |
| Autarkiequote | `sensor.pv_autarkie_ratio` | 1 − Netzbezug / Hausverbrauch (Tag) |
| Wechselrichter-Wirkungsgrad | `sensor.pv_inverter_effectiveness` | AC / DC (SE10K), begrenzt 0,85–1,0 |
| Stromkosten Bezug | `sensor.pv_grid_import_cost_{daily,weekly,monthly,yearly}` | Netzbezug × Arbeitspreis + Grundpreis anteilig seit Periodenbeginn |
| Einspeisevergütung | `sensor.pv_grid_export_compensation_{daily,…}` | Einspeisung × `input_number.pv_grid_export_price` (0,08 €/kWh) |
| PV-Ersparnis (Jahr) | `sensor.pv_savings_yearly` | (Erzeugung − Einspeisung) × Arbeitspreis (ohne Grundpreis, fällt ohnehin an) |

**Eigenverbrauchsquote vs. SolarEdge-App:** Die App rechnet nur „direkt ins Haus / Erzeugung“ und zählt
PV-Ladung der Batterie erst beim Entladen. HA zählt PV→Batterie sofort als Eigenverbrauch
(Standarddefinition, unabhängig vom Entladezeitpunkt) → HA-Wert liegt an Tagen mit Batterieladung etwas höher.

## Dateien

Alle Dateien liegen in [`homeassistant/config/packages/energy/`](../homeassistant/config/packages/energy/).

| Datei | Inhalt |
|---|---|
| [`pv_template.yaml`](../homeassistant/config/packages/energy/pv_template.yaml) | Quoten, Leistungsflüsse in W (PV→Haus, Netz→Haus, Batterie laden/entladen, Hausverbrauch, …) |
| [`pv_sensor.yaml`](../homeassistant/config/packages/energy/pv_sensor.yaml) | Riemann-Integrale W → kWh (Batterie, Hausverbrauch, PV→Haus), 24h-Mittel Wirkungsgrad |
| [`pv_utility_meter.yaml`](../homeassistant/config/packages/energy/pv_utility_meter.yaml) | Tages-/Wochen-/Monats-/Jahreszähler |
| [`pv_cost.yaml`](../homeassistant/config/packages/energy/pv_cost.yaml) | Strompreise (`input_number`), Kosten-/Vergütungssensoren je Periode, PV-Ersparnis |

## Strompreise

Tarif: Naturwerke „Naturstrom Premium classic“ (Festpreis, keine API) – Werte aus Rechnung / CHECK24.

| Helper | Wert | Bedeutung |
|---|---|---|
| `input_number.pv_grid_import_price` | 0,2969 €/kWh | Arbeitspreis brutto |
| `input_number.pv_grid_base_price` | 199,97 €/Jahr | Grundpreis brutto |
| `input_number.pv_grid_export_price` | 0,08 €/kWh | Einspeisevergütung |

- Gegenprobe Jahresrechnung 07.09.2025–06.09.2026: 8.551 kWh × 0,2969 + 199,97 = 2.738,76 € ✔
- Preise stehen **nur** in `pv_cost.yaml` (`initial:` → wird bei jedem HA-Start gesetzt, Änderungen in der UI gehen beim Neustart verloren).
- Das Energie-Dashboard nutzt `pv_grid_import_price` / `pv_grid_export_price` als Preis-Entity (Netz → Preis-Entity);
  den Grundpreis kennt das Dashboard nicht → Dashboard-Kosten < Kostensensoren.
- Grundpreis-Anteil = Tage seit `last_reset` des Utility-Meters / 365 × Grundpreis.
- Kosten = Menge der Periode × **aktueller** Preis → eine Preisänderung wirkt rückwirkend auf die laufende Periode.

## Utility-Meter

| Meter (`_daily/_weekly/_monthly/_yearly`) | Quelle | `periodically_resetting` |
|---|---|---|
| `pv_panel_production_*` | `sensor.technikraum_solaredge_se10k_ac_energy_kwh` | `false` |
| `pv_grid_imported_power_*` | `sensor.technikraum_solaredge_se4000h_m1_imported_kwh` | `false` |
| `pv_grid_exported_power_*` | `sensor.technikraum_solaredge_se4000h_m1_exported_kwh` | `false` |
| `pv_panel_to_house_*` | `sensor.pv_panel_to_house_kwh` | Standard |
| `pv_house_consumption_*` | `sensor.pv_house_consumption_kwh` | Standard |
| `pv_battery_in_*` | `sensor.pv_battery_charge_kwh` | Standard |
| `pv_battery_out_*` | `sensor.pv_battery_discharge_kwh` | Standard |

## Regeln

- SolarEdge-Lebenszeitzähler (SE10K, M1) laufen nie rückwärts → `periodically_resetting: false`.
  Dann wird Energie, die während HA-Neustart oder Modbus-Ausfall (`unavailable`) erzeugt wurde, nachgezählt.
- Batterie-Meter nutzen die eigenen Integrale, **nicht** `…_battery1_charged/discharged`:
  Diese Zähler der Batterie setzen sich unregelmäßig zurück und sind deshalb in HA deaktiviert.
- `sensor.pv_battery_charge_kwh` hat seit einem Ausreißer am 07.07.2026 einen absurden Absolutwert (~505 MWh);
  die Deltas (Meter, Energie-Dashboard) stimmen.
- HA-Container hat `stop_grace_period: 2m` (docker-compose). Ohne das killt Docker HA nach 10 s,
  der Restore-State ist dann bis zu 15 min alt und Tageszähler verlieren Werte.

## Änderungen vornehmen

- `unique_id`s und Meter-Namen nicht ändern (Energie-Dashboard, Lovelace, Sprachassistent nutzen sie).
- Neue Meter auf SolarEdge-Lebenszeitzähler immer mit `periodically_resetting: false`.
- Nach Änderung: `check_config`, dann `docker compose restart homeassistant`.
