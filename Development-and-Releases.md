# Development and releases

## Requirements

Use Node.js 22 or later. The project has no npm dependencies.

## Tests

```sh
npm test
```

The test suite covers discovery, services, editor persistence, Master/Individual
conversion, native features, custom header features, layout and localisation.

## Development builds

```sh
npm run build:dev
```

The bundle is written to `dist/wiser-rooms-card.js`; metadata is written to
`dist/build-info.json`. A successful development build advances the `-dev.N`
suffix in `package.json`.

Examples:

- `0.1.1-beta.3-dev.9` → `0.1.1-beta.3-dev.10`
- `0.1.1-beta.3` → `0.1.1-beta.4-dev.1`
- `0.1.1` → `0.1.2-dev.1`

## Preparing a beta or development release

```sh
npm test
npm run build
```

For a beta development version, the normal build removes the trailing dev
component. For example, `0.1.1-beta.3-dev.10` becomes `0.1.1-beta.3`.

Commit the generated package version and create the matching tag, such as
`v0.1.1-beta.3`. The release workflow rejects a tag that does not match the
semantic package version and attaches `wiser-rooms-card.js`.

## Preparing a stable release

Before preparing the stable release, remove all temporary beta configuration
migrations, together with their legacy tests and documentation:

- `native_features` and string feature shortcuts
- `show_controls`
- Singular `room_type`
- Single-type `master_options`

Stable builds are deliberately blocked while any migration marker remains in
the source.

```sh
npm test
npm run build:release
```

A stable release build removes the beta and development suffix. For example,
`0.1.1-beta.3-dev.10` becomes `0.1.1`.

## Resource URL

Build output reports the cache-busting dashboard resource URL, for example:

```text
/wiser/wiser-rooms-card.js?v=0.1.1-beta.3-dev.10
```

The Wiser integration can consume the built or published asset from this
repository.
