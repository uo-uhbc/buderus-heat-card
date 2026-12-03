# Buderus Heat Card

Animated all-in-one heating schematic card for Home Assistant: boiler, heating circuit, domestic hot water tank and solar thermal in **one** view. Built for Buderus/Bosch systems connected via [EMS-ESP](https://github.com/emsesp/EMS-ESP32), but works with any entities.

**Read-only by design:** tapping an element only opens the more-info dialog. The card never calls a service, so it cannot change anything on your heating system.

![Active](images/preview-active.png)

## Examples

| Idle | Light theme |
|---|---|
| ![Idle](images/preview-idle.png) | ![Light theme](images/preview-light.png) |

| Heating element in the tank | Without solar thermal |
|---|---|
| ![Heating element in the tank](images/preview-heater-tank.png) | ![Without solar thermal](images/preview-no-solar.png) |

| Second heating circuit with mixer (underfloor heating) |
|---|
| ![Second heating circuit with mixer](images/preview-hc2.png) |

## Features

- Boiler with live temperature display and animated flame while the burner is on
- Charging circuit (boiler → upper heat exchanger of the tank)
- Optional solar circuit (collector → solar pump → lower heat exchanger)
- Optional electric heating element in the DHW tank (e.g. for PV surplus)
- Heating circuit with pump and radiator, flow actual / target
- Optional second heating circuit with mixer, e.g. underfloor heating (mixer position, pump, flow actual / target, mode)
- Tank colored by top and bottom temperature
- Animated flow only while the respective pump is running; idle circuits are greyed out
- Visual editor in the dashboard UI, no YAML required
- Follows the Home Assistant light and dark theme, respects `prefers-reduced-motion`

## Installation

### HACS (recommended)

Installing via [HACS](https://hacs.xyz) is the recommended way: you get update notifications and the dashboard resource is registered automatically.

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=pasimatics&repository=buderus-heat-card&category=plugin)

Click the button above, or add it manually:

1. Open **HACS** → three-dot menu → **Custom repositories**
2. Add `https://github.com/pasimatics/buderus-heat-card` with category **Dashboard**
3. Install **Buderus Heat Card** and reload the browser

### Manual

Only if you don't use HACS:

1. Copy `dist/buderus-heat-card.js` to `/config/www/buderus-heat-card/`
2. Add the resource `/local/buderus-heat-card/buderus-heat-card.js` (type: JavaScript module)

## Configuration

The card has a **visual editor**: add it via *Add card → Buderus Heat Card* and pick the entities per section (boiler & burner, heating circuit, heating circuit 2, hot water, solar thermal, heating element), set the title, solar and heating circuit 2 visibility and animation, and optionally override the labels (each label field shows its default text). The editor is shown in German or English depending on your Home Assistant language. It writes compact YAML: empty entities and labels are left out, and keys the editor doesn't expose are kept.

Everything can also be configured in YAML:

```yaml
type: custom:buderus-heat-card
title: Heizungsanlage
entities:
  outside: sensor.boiler_outdoortemp
  boiler_temp: sensor.boiler_boiltemp
  burner: binary_sensor.boiler_burngas
  burner_power: sensor.boiler_curburnpow
  flow: sensor.boiler_curflowtemp
  flow_target: sensor.thermostat_hc1_targetflowtemp
  heating_pump: binary_sensor.boiler_heatingpump
  heating_pump_mod: sensor.boiler_heatingpumpmod
  dhw_charging: binary_sensor.boiler_dhw_charging
  charge_pump: binary_sensor.boiler_dhw_chargepump
  tank_top: sensor.boiler_dhw_curtemp
  tank_bottom: sensor.solar_cylbottomtemp
  collector: sensor.solar_collectortemp
  solar_pump: binary_sensor.solar_solarpump
  solar_pump_mod: sensor.solar_solarpumpmod
  mode: sensor.thermostat_hc1_modetype
```

The entity IDs above are the EMS-ESP defaults (boiler, RC30/RC35 thermostat, SM10 solar module). Adjust them to your installation; any entity left empty is simply not shown.

### Options

| Option | Default | Description |
|---|---|---|
| `title` | `Heizungsanlage` | Card title; set to `""` to hide the header |
| `animation` | `true` | Animated pipe flow |
| `solar` | auto | Show the solar thermal part. Omitted (auto) = shown when a solar entity is set; `true` = always shown; `false` = hidden |
| `hc2` | auto | Show the second heating circuit with mixer. Omitted (auto) = shown when an `hc2_*` entity is set; `true` = always shown; `false` = hidden |
| `hc2_mixer_min` | `-100` | Value of `hc2_mixer` for the fully cold position: `-100` for an MM10 (range -100 … +100), `0` for MM100/MM200/IPM (range 0 … 100) |
| `entities` | – | Entity mapping, see below |
| `labels` | – | Override value labels, e.g. `labels: { tank_top: "WW oben" }` |

### Entities

| Key | Typical entity | Shown as |
|---|---|---|
| `outside` | outdoor temperature | value |
| `mode` | heating circuit mode (day/night) | value |
| `boiler_temp` | boiler temperature | boiler display |
| `burner` | burner / flame (on/off) | flame + status |
| `burner_power` | burner modulation (%) | burner value |
| `flow` / `flow_target` | flow temperature actual / target | radiator value (only while the heating pump runs; otherwise "aus" or "WW-Vorrang" during DHW charging) |
| `heating_pump` / `heating_pump_mod` | heating pump on/off / modulation | pump + value |
| `charge_pump` / `dhw_charging` | DHW charge pump / charging active | charging circuit |
| `tank_top` / `tank_bottom` | tank temperatures | tank color + values |
| `collector` | collector temperature | value |
| `solar_pump` / `solar_pump_mod` | solar pump on/off / modulation | solar circuit |
| `heater` / `heater_power` | electric heating element on/off / power (W) | heating rod + value (optional) |
| `hc2_flow` / `hc2_flow_target` | heating circuit 2 flow temperature actual / target | floor heating value (only while the circuit 2 pump runs; otherwise "aus" or "WW-Vorrang") |
| `hc2_pump` / `hc2_pump_mod` | heating circuit 2 pump on/off / modulation | pump + value |
| `hc2_mixer` | mixer valve position (%) | mixer + value |
| `hc2_mode` | heating circuit 2 mode (day/night) | value |

Label keys: `outside`, `mode`, `burner`, `charge`, `tank_top`, `tank_bottom`, `collector`, `solar_pump`, `flow`, `circuit`, `heating_pump`, `heater`, `hc2_circuit`, `hc2_flow`, `hc2_pump`, `hc2_mixer`, `hc2_mode`.

### Second heating circuit with mixer

For a mixed circuit such as underfloor heating (in EMS-ESP typically a mixer module MM100/MM200), set the `hc2_*` entities. The circuit branches off the boiler flow before the first heating circuit pump and runs through the mixer and its own pump; the boiler pipes shared by both circuits show flow while either pump runs. The pipe after the mixer is colored by the mixer position, from blue (fully cold) over purple to red (fully hot); without `hc2_mixer` it takes the color of the circuit 2 flow temperature, like the floor heating.

```yaml
entities:
  hc2_flow: sensor.mixer_hc2_flowtemphc
  hc2_flow_target: sensor.thermostat_hc2_targetflowtemp
  hc2_pump: binary_sensor.mixer_hc2_pumpstatus
  hc2_mixer: sensor.mixer_hc2_valvestatus
  hc2_mode: sensor.thermostat_hc2_modetype
```

Adjust the entity IDs to your installation.

### Example without solar thermal, with heating element in the tank

```yaml
type: custom:buderus-heat-card
solar: false
entities:
  burner: binary_sensor.boiler_burngas
  boiler_temp: sensor.boiler_boiltemp
  heater: switch.heizstab
  heater_power: sensor.heizstab_leistung
  tank_top: sensor.boiler_dhw_curtemp
  flow: sensor.boiler_curflowtemp
  heating_pump: binary_sensor.boiler_heatingpump
```

The heating element is shown as active when `heater` is on, or – if only `heater_power` is set – when the power is above 5 W. Like everything else in this card it is display-only; tapping it opens more-info.

## Deutsch

Animierte Home-Assistant-Karte mit dem Gesamtschema der Heizungsanlage: Kessel, Heizkreis, optionaler zweiter Heizkreis mit Mischer (z. B. Fußbodenheizung), Warmwasserspeicher und Solarthermie in einer Ansicht. Gedacht für Buderus/Bosch-Anlagen über EMS-ESP. Die Karte lässt sich komplett über den visuellen Editor einrichten (Entitäten nach Bereichen, Titel, Solarthermie und Heizkreis 2 jeweils automatisch/immer/aus, Animation, eigene Beschriftungen); die Editor-Oberfläche ist auf Deutsch, bei anderer HA-Sprache auf Englisch. Empfohlene Installation über HACS (siehe oben). Die Karte ist eine reine Anzeige: Antippen öffnet nur das Info-Fenster, es werden keine Dienste aufgerufen.
