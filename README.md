# BrewStore Source

The official BrewStore source. One file, three stores: it parses as a
**BrewStore native** source (`bruStoreVersion`), an **AltStore** source,
and an **ESign** source — the app entries carry both `bundleID` and
`bundleIdentifier`, so every reader finds what it needs.

## Add it

Paste this URL as a source in BrewStore, AltStore, or ESign:

```
https://raw.githubusercontent.com/Brew-Store/BrewStore-Source/main/source.json
```

Or tap to add it to BrewStore directly:

[Add to BrewStore](brewstore://source?url=https%3A%2F%2Fraw.githubusercontent.com%2FBrew-Store%2FBrewStore-Source%2Fmain%2Fsource.json)

## What's in it

| Entry | Type | Notes |
|---|---|---|
| BrewStore v1.3.0 | Free app | Button says **Get** everywhere. |
| BrewStore (Paid Test) v1.2.0 | Paid app, **$0** | In BrewStore the button says **Pay**. No checkout link is set on purpose, so tapping Pay goes straight to the "I paid — download" confirmation — nothing is charged. AltStore and ESign don't read prices, so they show it as a free app. |
| Test Tweak | Tweak (zip) | Harmless — just a text file in a zip. Tests the Tweaks tab and the inject flow. |
| Test Tweak 2 | Tweak (zip) | A second harmless test tweak. |

## Store differences

- **Tweaks** are a BrewStore-only section. AltStore and ESign ignore
  the `tweaks` array, so they only ever see the two apps.
- **The $0 paid app** is paid only in BrewStore. Other stores show it
  as free, because the price fields are BrewStore native.
- Both apps download real BrewStore IPAs from the
  [BrewStore releases](https://github.com/Brew-Store/BrewStore/releases).

## Files

- `source.json` — the source itself.
- `icon.png` — the BrewStore icon, used as the source and app icon.
- `test-tweak.zip`, `test-tweak-2.zip` — the two harmless test tweaks.
