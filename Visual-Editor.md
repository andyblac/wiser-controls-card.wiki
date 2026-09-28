# Visual editor

Open the dashboard editor and select the Wiser Rooms card to configure it.

## General settings

- **Title** sets the card heading. When empty, a single-type card uses the type
  name (for example **Heating**); a multi-type card uses only its section headings.
- **Devices per row** accepts 1–6 and is always honoured. Give the card enough
  width in Home Assistant's Layout tab when using several columns.
- **Hubs** selects one or more detected Wiser config entries. All detected hubs
  are selected by default.

## Device types

Use **All / Heating / Shutters / Lights / Smart plugs** to select one or several
types. Multiple types appear as separate sections, each with its own status and
bulk actions.

## Configuration modes

### Individual

Each detected entity has its own numbered tab. Select a tab to configure only
that entity. The eye button changes visibility and the arrow buttons change the
display order.

### Master

Master mode applies one configuration to every entity of a type. When several
types are selected, named tabs such as **Heating** and **Smart plugs** appear.
Each tab has an independent Master configuration and preview.

Adding a type creates a clean Master configuration using that type's defaults;
settings are never copied from a different type. Removing a type discards its
inactive Master configuration, so adding it again starts clean.

Switching from Individual to Master uses an entity of the same type to initialise
that type. Switching back expands each type's Master configuration into
individual entity settings.

## Hide rooms

In Master mode, **Hide rooms** selects entities that should not be rendered.
Hiding an entity changes only this card. It does not disable or control the
entity in Home Assistant.

## Panels

- **Content** controls the name, icon, colour, primary state, readings and
  schedule text.
- **Interactions** provides Home Assistant's Tile interaction controls.
- **Features** uses Home Assistant's native Tile feature editor and controls
  feature placement.

The preview shows one entity for the active Individual room or Master type.
