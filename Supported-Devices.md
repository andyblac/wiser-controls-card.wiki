# Supported devices

The card discovers enabled entities from the Wiser integration and groups them
into the following types.

## Heating

Heating rooms show current and target temperatures, HVAC activity, schedule
information and native climate controls. Depending on the entity, controls can
include Schedule/Auto, Manual/Heat, Cool, Off, target temperature and presets.

- **Follow schedule** returns eligible rooms to Auto and cancels active overrides.
- **Cancel overrides** targets eligible overridden or boosted rooms.
- **All off** places every available, shown heating room into Wiser's normal Off
  mode. Wiser frost protection remains active.
- Hot water and entities from other integrations are never included.

Passive rooms show their target range and open Home Assistant's full controls for
range adjustment.

## Shutters

Wiser shutters support open, stop, close and position controls when exposed by
the entity. The section action is **Close all**. Scheduled shutters can also use
**Resume schedules**.

## Lights and dimmers

Lights support on/off and brightness where available. Their section includes
**All off**, and scheduled devices can use **Resume schedules**.

## Smart plugs

Smart plugs show their current state, schedule information and Toggle control.
Their section includes **All off**, and scheduled devices can use **Resume
schedules**.

## Availability and safety

Unavailable devices remain visible but cannot be controlled. Bulk actions target
only eligible devices of their own type. A failure for one device is reported
without allowing that type's action to affect another device category.

Heating actuators, standalone iTRVs, PowerTags and smoke alarms are not currently
separate card types.
