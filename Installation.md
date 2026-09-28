# Installation

## Requirements

- Home Assistant with supported Wiser entities
- A current browser with JavaScript modules enabled
- A Home Assistant version that provides native Tile-card features for the
  visual feature editor

## Bundled with the Wiser integration

The Wiser integration can register the card automatically for storage-mode
dashboards. After updating the integration:

1. Restart Home Assistant.
2. Perform a hard refresh in the browser.
3. Add **Wiser Rooms** from the dashboard card picker.

On Home Assistant 2026.6 or newer, selecting a supported Wiser heating,
shutter, light or smart-plug entity also suggests **Wiser Rooms** in the
Community cards section. The suggested card is initially limited to the
selected entity.

## HACS or standalone installation

When the card is installed as a standalone frontend repository, install or
update it through HACS, restart Home Assistant if requested and refresh the
browser. Add this repository as a custom Dashboard repository if it is not yet
listed in HACS.

## Manual resource

For YAML-managed resources, register this URL as a JavaScript module:

```text
/wiser/wiser-rooms-card.js
```

Then add the card:

```yaml
type: custom:wiser-rooms-card
```

## Updating

After every update, reload the browser so Home Assistant loads the new
JavaScript bundle. If the displayed version is still old, clear the frontend
cache or open the dashboard in a private browser window.

Development versions such as `0.1.1-beta.3-dev.10` are local test builds.
Published beta releases use versions such as `0.1.1-beta.3`.
