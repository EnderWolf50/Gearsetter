# Gearsetter Taiwan API 13 branch

`api13` keeps VeraNala/Gearsetter at its last Dalamud API 13 revision for the Taiwan client (game 7.3), plus the changes in `docs/TW_API13_CHANGES.md`. Read that record before changing this branch.

## Invariants

- The `LLib` submodule URL in `.gitmodules` stays on `https://github.com/qstxiv/LLib.git`: the original host, `git.carvel.li`, no longer resolves. Keep the submodule pinned at `f1716ee4827e68c0c6a601928cc0b479dd7dbccd` unless an upstream API 13 revision moves it.
- A Release build packages `Gearsetter/dist/Gearsetter/Gearsetter-<Version>.zip`, not `latest.zip`: `LLib/RenameZip.targets` renames the DalamudPackager output.
