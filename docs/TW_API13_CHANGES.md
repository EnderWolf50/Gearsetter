# Gearsetter Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/VeraNala/Gearsetter> (remote `upstream`, default branch `main`). The fork is remote `origin`.
- Base: `21a2b8cef9a38b2317b869696c68d8cb1ba80cc1` (tag `v4.0`, "API 13", 2025-08-10). At this commit `Gearsetter/Gearsetter.csproj` uses `Dalamud.NET.Sdk/13.0.0`, `net9.0-windows`, `Version` `4.0`, and lockfile restore.
- Evidence: the next first-parent upstream commit, `9f896b56f31b12f5ab7eaaad1567a44ac8707ccd` ("API 14", 2025-12-19), moves `Gearsetter/Gearsetter.csproj` from `Dalamud.NET.Sdk/13.0.0` to `14.0.1` and the target framework to `net10.0-windows7.0`. Its first parent is the base.
- Submodules: `LLib` at `f1716ee4827e68c0c6a601928cc0b479dd7dbccd` ("Clean up", 2025-08-06), the commit the base pins. It is fetched from the mirror `https://github.com/qstxiv/LLib.git`; see Changes.
- Other remotes compared: `reference` (`https://github.com/cycleapple/Gearsetter`, branch `api13-tw`). Its merge base with upstream is the same base commit, and its one commit on top, `357ce3602d8cd8d0bb1c1a38294706c308fde699` ("Localize Gearsetter interface for zh-TW"), translates the interface, rewrites `RepoUrl` and sets `Version` `4.0.0.1`. None of it is ported: it holds no fix the Taiwan client needs. It keeps the original `git.carvel.li` submodule URL.

## Changes

- `.gitmodules`: the `LLib` submodule URL moves from `https://git.carvel.li/liza/LLib.git`, whose host no longer resolves in DNS, to the GitHub mirror `https://github.com/qstxiv/LLib.git`, which serves the pinned commit unchanged. Without it the submodule cannot be cloned and the plugin cannot be built. The pinned LLib commit and LLib's contents are unchanged.
- Traditional Chinese (Taiwan) interface localization: added `Gearsetter/Loc.cs`, embedded `Gearsetter/Localization/zh-TW.json` (38 catalog entries) in `Gearsetter/Gearsetter.csproj`, recorded the string audit in `docs/zh-TW-inventory.tsv`, and wrapped player-facing UI, table header, command help, and chat strings in `Gearsetter/GearsetterPlugin.cs`, `Gearsetter/Windows/ConfigWindow.cs`, and `Gearsetter/Windows/EquipmentBrowserWindow.cs` with `Loc.T`/`Loc.F` (active only when Dalamud's `UiLanguage == "tw"`, falling back to English otherwise). Hard-coded the manifest `Punchline` and `Description` in `Gearsetter/Gearsetter.json`.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory. The commands pass it explicitly as `DalamudLibPath`. Run from the repository root after `git submodule update --init --recursive`:

```bash
dotnet restore Gearsetter/Gearsetter.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build Gearsetter/Gearsetter.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

`global.json` and `LLib/global.json` ask for .NET SDK 9.0 with `latestMinor` roll-forward.

Last verified build: 2026-11-27, commit `32d6f2bcd4bd4d5948a3c3791390fd882957aa98`. The commit that adds this record changes no source, so its build is identical.

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 4.0.
- Package: `Gearsetter/dist/Gearsetter/Gearsetter-4.0.zip`. `LLib/RenameZip.targets` renames DalamudPackager's `latest.zip` to `Gearsetter-<Version>.zip` after packaging.
- Package SHA-256: `d4c8f235eaa8fe4f051a94822659be939d2c941c17c00c3d2cd911cbdb789a63`.

## Runtime verification

Confirmed in game: none.

Mechanical checks on 2026-11-27:

- `scripts/sigscan.py` in the home repository found no byte-pattern literals in the checkout, and the source defines no `[FieldOffset]` structs or hard-coded offsets of its own. Game memory goes through the Dalamud-provided FFXIVClientStructs (`RaptureGearsetModule`, `PlayerState`, `InventoryManager`).
- No Taiwan failure pattern was found in the shipped code. `Gearsetter/GameData/GameDataHolder.cs` reads `ClassJob.NameEnglish` only when the client language is English and otherwise the current-language `Name`. The Grand Company area check uses territory IDs 128, 130 and 132. `Gearsetter.DataProcessor`, which parses English item names, is offline data tooling and is not packaged.

Pending in the Taiwan client:

- Load and reload Gearsetter.
- `/gup` lists upgrades for every gearset, and the chat item links change the gearset when clicked.
- `/gbrowser` opens the equipment browser with Traditional Chinese class/job and category names, and the owned-items and level filters work.
- With "Show recommendations when entering Grand Company area" enabled, entering the player's Grand Company city prints recommendations.
- Gearsets whose names contain `_`, `Eureka` or `Bozja` are skipped by `/gup`; this matches the player's own gearset names, so a gearset named in Chinese for those areas is not skipped. That is upstream behaviour on every client.
- With Dalamud language set to `tw`, open `/gbrowser`, the configuration window, and run `/gup` to verify all labels, stat column headers, slot names, and chat output display in Traditional Chinese; then switch Dalamud to English and verify the windows and chat output revert to English.

## Rebase policy

Do not fast-forward `api13` across the API 14 transition `9f896b5`; the base is its first parent, so no newer upstream revision stays on API 13. Review and cherry-pick later upstream fixes individually, only once their API 13 compatibility is shown. Keep the `LLib` URL change when rebasing, and keep the base above when rebuilding or distributing this branch.
