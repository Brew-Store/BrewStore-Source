# BrewStore

The official BrewStore source. Two apps: the latest BrewStore
and TapRoom, its creator-side companion.

It parses as a **BrewStore native** source (`bruStoreVersion`), an
**AltStore** source, and an **ESign** source — the app entry carries
both `bundleID` and `bundleIdentifier`, so every reader finds what
it needs.

## Add it

Paste this URL as a source in BrewStore, AltStore, or ESign:

```
https://raw.githubusercontent.com/Brew-Store/BrewStore-Source/main/source.json
```

Or tap to add it to BrewStore directly:

[Add to BrewStore](brewstore://source?url=https%3A%2F%2Fraw.githubusercontent.com%2FBrew-Store%2FBrewStore-Source%2Fmain%2Fsource.json)

## What's in it

| Entry | Version | Notes |
|---|---|---|
| BrewStore | 1.3.2 | The latest release. Free — button says **Get**. Older version (1.3.1) is in the entry's `versions` array. |
| TapRoom | 1.0.6 | Build, preview, validate, and publish a BrewStore source from your phone. Free — button says **Get**. Older versions (1.0.0–1.0.5) are in the entry's `versions` array. |

## Files

- `source.json` — the source itself.
- `icon.png` — the BrewStore icon, used as the source and app icon.
