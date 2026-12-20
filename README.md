# RitualHelper

Community plugin for [GameHelper2](https://github.com/Gordin/GameHelper2) (Path of Exile 2).

Ritual reward **live pricing** from poe.ninja in the Ritual UI. Port maintained by **MordWraith** (original concept: **caio** / AutoRitualPricer). Build from source.

Bundled in [MordWraith/Gamehelper-Core](https://github.com/MordWraith/Gamehelper-Core).

## Features

- Live prices from poe.ninja / poe2scout (Ritual currencies, uniques, charms)
- Item names from game memory (base + unique via icon art)
- Pricing diagnostics overlay (Advanced tab)
- **Defer marking** (tab "Defer marking"): frames the rewards you want to defer, by name or by minimum value (whole stack), with a count above the grid. Highlight only - you defer them yourself; the plugin never clicks. Idea and feature set: [POEFixer/RitualHelper](https://github.com/POEFixer/RitualHelper) (GPL-3.0), reimplemented here.
- DE/EN settings via GameHelper localization

## Install (plugin updater)

In GameHelper: **Settings > Plugins > Add from GitHub**, enter `MordWraith/RitualHelper`. The updater installs the latest release and keeps it up to date.

## Release (maintainers)

1. Set `<Version>` in `RitualHelper.csproj` (e.g. 1.0.1), build in Release inside a GameHelper checkout (`dotnet build -c Release`).
2. The build writes `bin/PluginRelease/RitualHelper.zip` and `plugin.json`.
3. Create a GitHub release tagged `v<Version>` with both files attached.

## Requirements

- GameHelper2 or Gamehelper-Core source tree
- **.NET 10 SDK** (`net10.0-windows`, x64)

## Build & install

```bash
git clone https://github.com/Gordin/GameHelper2.git
cd GameHelper2
git clone https://github.com/MordWraith/RitualHelper.git Plugins/RitualHelper
dotnet build Plugins/RitualHelper/RitualHelper.csproj -c Release
```

Enable **RitualHelper** in GameHelper -> Plugins.

## Config

| Path | Purpose |
|------|---------|
| `config/settings.txt` | JSON plugin settings |
| `item_names.json` | Item id to display name bridge (shipped with plugin) |

## Credits

- **caio** — AutoRitualPricer original
- **MordWraith** — Gamehelper-Core port and maintenance
