# Snapshot and compatibility manifest

Metadata inventory checked on 2026-12-25 against commit `729d100f10da720f5a24a79b99f7d564ef8661a7`. No game assets or archives were downloaded, opened, extracted, or tested. Counts describe tracked files in that commit, not a running game's current folder.

| Area | Recorded contents | Restore or compatibility status |
| --- | --- | --- |
| `Mods/` | 358 files, including 283 `.package` files, 22 `.ts4script` files, and 4 `.rar` archives; `Mods/Resource.cfg` is present. | Individual mod names, creator sources, versions, licenses, required packs, dependencies, and supported game patches remain unverified. Counts do not equal the number of distinct mods. |
| `saves/` | 305 files. | Save/household identity, required packs and successful loading remain unverified. Preserve a separate copy before testing. |
| `Tray/` | 381 files. | Keep related files together in their original structure; required custom content remains unverified. |
| `Screenshots/` | 205 files. | Reference captures, not proof of current compatibility. |
| `Recorded Videos/` | 1 file. | Existing capture left unchanged. Future video captures are ignored by extension. |
| Root settings and generated data | Game version record, settings, logs, caches, and a lock file are present. | Historical settings are not a recommendation for a different installation. Generated files do not substitute for a saves/Tray backup. |

`GameVersion.txt` contains the printable version string `1.66.139.1020`. This is only a historical record; it does not establish the installed game version, the creation version of every save, or compatibility of any mod.

## Fill in before installing a mod

Keep one row per distinct mod in your own working manifest. Obtain versions and installation instructions from the creator, not from an archive's filename alone.

| Mod and local filename(s) | Creator's official source | Mod version | Supported game patch | Required packs/dependencies | Permission/license | Date and result of your check |
| --- | --- | --- | --- | --- | --- | --- |
| To be identified | Not yet recorded | Unverified | Unverified | Unverified | Unverified | Not tested |

See [backup and restore steps](README.md#make-a-separate-backup-first). Retain dated copies outside this repository, and never overwrite the only copy of a working save.
