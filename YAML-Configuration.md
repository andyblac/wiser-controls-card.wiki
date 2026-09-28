# YAML configuration

The visual editor is recommended, but every option is stored as normal dashboard
YAML.

## Minimal card

```yaml
type: custom:wiser-rooms-card
```

## Common options

| Option | Description |
| --- | --- |
| `title` | Card title. Use an empty string for type-only headings |
| `room_columns` | Devices per row, from 1 to 6 |
| `hubs` | Wiser config-entry IDs to include; omit for all hubs |
| `room_type` | Legacy single filter: `all`, `heating`, `shutters`, `lights` or `plugs` |
| `room_types` | One or more selected device types |
| `entities` | Explicit entity selection and order |
| `excluded_entities` | Entities hidden from this card |
| `room_order` | Detected entities in display order |
| `room_configuration` | `master` for per-type Master settings; omit for Individual |
| `room_options` | Individual settings keyed by entity ID |
| `master_options` | Backwards-compatible single-type Master settings |
| `master_options_by_type` | Master settings keyed by device type |

## Multiple types

```yaml
type: custom:wiser-rooms-card
title: Wiser
room_columns: 3
room_types:
  - heating
  - plugs
```

## Explicit rooms

```yaml
type: custom:wiser-rooms-card
title: Upstairs heating
entities:
  - climate.wiser_bedroom
  - climate.wiser_office
```

Bulk actions are limited to eligible entities included by the card.

## Individual configuration

```yaml
room_configuration: individual
room_options:
  climate.lounge_wiser_room_heating:
    name:
      - type: area
    color: state
    hide_state: false
    state_content:
      - hvac_action
      - percentage_demand
    temperature_focus: current
    show_temperatures: true
    show_next_schedule: true
    features_position: inline
    native_features:
      - type: custom:wiser-secondary-status-feature
        entity: climate.lounge_itrv
        state_content:
          - current_temperature
          - temperature
      - type: climate-hvac-modes
      - type: target-temperature
```

`room_configuration: individual` is equivalent to omitting
`room_configuration`; the visual editor normally omits it.

## Master configuration by type

```yaml
room_configuration: master
master_options_by_type:
  heating:
    color: state
    state_content:
      - hvac_action
      - percentage_demand
    features_position: inline
    native_features:
      - type: climate-hvac-modes
      - type: target-temperature
  plugs:
    color: state
    hide_state: false
    state_content:
      - state
    native_features:
      - type: toggle
```

Each type is independent. Adding a type in the visual editor starts with that
type's defaults instead of copying another type's settings.

## Secondary-status mappings in Master mode

```yaml
native_features:
  - type: custom:wiser-secondary-status-feature
    entities:
      switch.kitchen_wiser_smart_plug_outlet: sensor.kitchen_wiser_smart_plug_power
    state_content:
      - state
  - type: toggle
```

Entity mappings are scoped to rooms of the active Master type.

## Legacy controls

Older configurations remain supported:

```yaml
features:
  - modes
  - temperature
  - advance
```

An empty `native_features` list or `show_controls: false` hides controls. Legacy
settings are translated to the corresponding native features when required.
