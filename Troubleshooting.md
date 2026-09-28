# Troubleshooting

## Card not found

Confirm that `/wiser/wiser-rooms-card.js` is registered as a JavaScript module
when resources are managed manually. Restart Home Assistant and hard-refresh the
browser after installation.

## Old version still displayed

The frontend can retain an older JavaScript bundle. Try, in order:

1. Reload the dashboard.
2. Hard-refresh the browser.
3. Clear Home Assistant frontend cache.
4. Test in a private browser window.
5. Confirm the version displayed at the bottom of the visual editor.

Local `-dev.N` builds are test assets. Published beta updates compare published
versions such as `0.1.1-beta.2` and `0.1.1-beta.3`.

## Devices are missing

- Confirm the entity belongs to the Wiser integration and is enabled.
- Check the selected Hubs and device-type buttons.
- Check **Hide rooms**, `excluded_entities` and any explicit `entities` list.
- New devices appear automatically only when an explicit `entities` list is not
  limiting the card.

## Controls or feature editor are unavailable

The feature editor relies on Home Assistant's native Tile components. Update Home
Assistant and reload the browser. Unavailable entities cannot be controlled.

## Secondary status causes a configuration error

Use a list for `state_content`, even when showing one item:

```yaml
state_content:
  - state
```

Current builds also normalise a single scalar value automatically. In Master
mode, make sure entity-map keys belong to rooms of the active type.

## A new Master type has Heating settings

Update to a current build. New Master types now start from their own defaults.
Remove and re-add the affected type to discard an older retained configuration.

## Reporting a problem

Open an [issue](https://github.com/andyblac/wiser-rooms-card/issues) with:

- Card and Home Assistant versions
- Relevant card YAML
- Entity domain and important attributes
- Browser-console error text
- A screenshot when the issue is visual
