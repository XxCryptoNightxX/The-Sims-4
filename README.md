# The Sims 4 personal snapshot

This repository contains a historical user-data snapshot: mods, saves, Tray content, screenshots, settings, and generated files. It is not an installer or a verified current mod pack. Existing third-party files retain their creators' rights; their presence here does not establish permission to redistribute them.

See the [snapshot and compatibility manifest](BACKUP-MANIFEST.md) before using any files. Mod versions, required packs, creator permissions, and compatibility with your installed game still need verification. Do not treat this snapshot as your only backup.

## Make a separate backup first

1. Close the game and any editor using its files. Locate your active game user-data folder and confirm it by its recent saves rather than assuming this repository is the active folder.
2. Copy the entire active folder to a separate, dated backup location. Keep the original intact. If a synchronization service manages the folder, understand its restore behavior before replacing anything.
3. Check that the copy includes the saves and Tray files you expect and that representative file sizes match. Record the installed game version and which mod versions were in use. A successful copy alone does not prove that a save will load.

## Restore cautiously

1. Keep the game closed. Preserve the current active folder as a separate rollback copy; do not overwrite or delete it while testing a restore.
2. Work from a copy of the chosen backup. Treat `saves/` and `Tray/` as related user content and preserve their original structure. Avoid combining partial snapshots until you know what each file belongs to.
3. Keep archived mods separate initially. Check each creator's current compatibility and installation instructions for the installed game version, required packs, and dependencies. Do not assume an old script or compressed archive is ready to install.
4. Use the game's normal load/recovery workflow to check a copied save. First verify the expected household and lot; only then test any verified mods in small groups. Some custom content depends on mods, so an initial check without them may look different.
5. Do not save over the only copy of an important save during testing. If content is missing or loading fails, close without saving and return to the preserved rollback copy. Keep both backups until the restored content has been checked.

No restore, game launch, archive extraction, or mod compatibility test was performed for this documentation update.

## Keep future commits focused

The new [.gitignore](.gitignore) excludes future runtime logs, selected caches, compressed archives, and video captures. It does not remove or stop tracking files already committed, and it does not exclude ordinary mod packages, saves, or Tray content. Review `git status` before committing; keep new personal backups outside this source repository.
