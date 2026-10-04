# Features

## Native Tile features

The **Features** panel uses Home Assistant's native Tile feature editor and
renderer. Available features are filtered for the selected entity type.

Typical defaults are:

- Heating: HVAC modes, target temperature and climate presets
- Shutters: open/close and position
- Lights: Toggle and brightness
- Appliances: Toggle

Features can be reordered, edited or removed. **Bottom** stacks them beneath the
header. **Inline** places them in columns below the header.

## Secondary status

Add **Secondary status** to show state or attribute values from the selected
entity or another entity. Clicking it opens more-info for that entity.

```yaml
features:
  - type: custom:wiser-secondary-status-feature
    entity: sensor.lounge_temperature
    state_content:
      - state
```

The entity is optional. Without it, Secondary status follows the room being
rendered. In Master mode, the editor provides one optional entity mapping per
room of the active type.

Enable **Show state labels** to display values as `Label: value`. When the primary
state is hidden, Secondary status moves into the freed primary-state row.

When labels are hidden, hover a primary or secondary status value to see the
label of its source field, such as **Current temperature**, **Target
temperature**, **Current action** or **Percentage demand**.

Secondary status is pinned before normal controls and appears in the room header;
it does not consume a bottom feature row.

## Next schedule

**Next schedule** adds a calendar action that advances an eligible heating room
to its next schedule period. The normal schedule text remains in the room header.

## Override end time

Override end time is available as a header feature and as Secondary-status state
content. It displays the calculated end time and remaining duration when an
override or boost is active.

## Content

The Content panel provides:

- Composed or custom name
- Icon and state-aware colour
- Show/hide primary state
- Primary state-content selection
- Current/target temperature emphasis for heating
- Show/hide readings and next schedule

Names, state labels and entity values use Home Assistant's native components and
localisation.

## Interactions

Card and icon tap actions are available by default. Add hold or double-tap
actions as needed. Card tap defaults to More info. Light and appliance icon taps
default to Toggle; other icon taps default to More info.
