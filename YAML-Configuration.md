# YAML configuration

The visual editor is recommended, but every option is stored as normal dashboard
YAML.

## Minimal card

```yaml
type: custom:wiser-controls-card
```

## Common options

| Option | Description |
| --- | --- |
| `title` | Card title. Use an empty string for type-only headings |
| `device_columns` | Devices per row, from 1 to 6 |
| `mobile_device_columns` | Mobile devices per row for the Wiser panel; defaults to 1 |
| `hubs` | Wiser config-entry IDs to include; omit for all hubs |
| `device_types` | One or more selected device types |
| `entities` | Explicit entity selection and order |
| `excluded_entities` | Entities hidden from this card |
| `device_order` | Detected entities in display order |
| `device_configuration` | `master` for per-type Master settings; omit for Individual |
| `device_options` | Individual settings keyed by entity ID |
| `master_options_by_type` | Master settings keyed by device type |

## Multiple types

```yaml
type: custom:wiser-controls-card
title: Wiser
device_columns: 3
mobile_device_columns: 1
device_types:
  - heating
  - plugs
```

## Explicit rooms

```yaml
type: custom:wiser-controls-card
title: Upstairs heating
entities:
  - climate.wiser_bedroom
  - climate.wiser_office
```

Bulk actions are limited to eligible entities included by the card.

## Individual configuration

```yaml
device_configuration: individual
device_options:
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
    features:
      - type: custom:wiser-secondary-status-feature
        entity: climate.lounge_itrv
        state_content:
          - current_temperature
          - temperature
      - type: climate-hvac-modes
      - type: target-temperature
```

`device_configuration: individual` is equivalent to omitting
`device_configuration`; the visual editor normally omits it.

## Master configuration by type

```yaml
device_configuration: master
master_options_by_type:
  heating:
    color: state
    state_content:
      - hvac_action
      - percentage_demand
    features_position: inline
    features:
      - type: climate-hvac-modes
      - type: target-temperature
  plugs:
    color: state
    hide_state: false
    state_content:
      - state
    features:
      - type: toggle
```

Each type is independent. Adding a type in the visual editor starts with that
type's defaults instead of copying another type's settings.

## Secondary-status mappings in Master mode

```yaml
features:
  - type: custom:wiser-secondary-status-feature
    entities:
      switch.kitchen_wiser_smart_plug_outlet: sensor.kitchen_wiser_smart_plug_power
    state_content:
      - state
  - type: toggle
```

Entity mappings are scoped to rooms of the active Master type.

## Migrating from Wiser Rooms Card

Existing visual-editor configurations are migrated when opened and saved. For
manually maintained YAML, change `type: custom:wiser-rooms-card` to
`type: custom:wiser-controls-card` and use these generic key names:

| Previous key | Current key |
| --- | --- |
| `room_columns` | `device_columns` |
| `mobile_room_columns` | `mobile_device_columns` |
| `room_types` | `device_types` |
| `room_order` | `device_order` |
| `room_configuration` | `device_configuration` |
| `room_options` | `device_options` |

Legacy keys remain accepted and are normalised internally, but new
configurations should use the current names.

## Breaking changes in 0.1.1

The stable release removes temporary configuration aliases used by beta builds.
Update manually maintained YAML before upgrading:

- Replace singular `room_type` with a `device_types` list. Omit `device_types` to
  show every supported type.
- Move single-type `master_options` beneath the relevant key in
  `master_options_by_type`.
- Rename `native_features` to `features`.
- Replace string feature shortcuts with Home Assistant feature objects.
- Replace `show_controls: false` with an empty `features: []` list.

For example, replace:

```yaml
room_type: heating
master_options:
  native_features:
    - type: climate-hvac-modes
show_controls: false
```

with:

```yaml
device_types:
  - heating
master_options_by_type:
  heating:
    features: []
```

An empty `features` list hides controls.
