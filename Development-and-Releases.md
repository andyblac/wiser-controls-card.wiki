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

The bundle is written to `dist/wiser-controls-card.js`; metadata is written to
`dist/build-info.json`. A successful development build advances the `-dev.N`
suffix in `package.json`.

Examples:

- `0.1.2-beta.4-dev.9` → `0.1.2-beta.4-dev.10`
- `0.1.2-beta.3` → `0.1.2-beta.4-dev.1`
- `0.1.2` → `0.1.3-dev.1`

## Preparing a beta or development release

```sh
npm test
npm run build
```

For a beta development version, the normal build removes the trailing dev
component. For example, `0.1.2-beta.4-dev.10` becomes `0.1.2-beta.4`.

Commit the generated package version and create the matching tag, such as
`v0.1.2-beta.4`. The release workflow rejects a tag that does not match the
semantic package version and attaches `wiser-controls-card.js`.

## Preparing a stable release

Document removed beta aliases as breaking changes in the release announcement.

```sh
npm test
npm run build:release
```

A stable release build removes the beta and development suffix. For example,
`0.1.2-beta.4-dev.10` becomes `0.1.2`.

## Resource URL

Build output reports the cache-busting dashboard resource URL, for example:

```text
/wiser/wiser-controls-card.js?v=0.1.2-beta.4-dev.10
```

The Wiser integration can consume the built or published asset from this
repository.
