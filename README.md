# WayfarerSpells Launcher

A Windows version manager for the WayfarerSpells RuneScape: Dragonwilds mod.
Requires Windows PowerShell 5.1 or newer. It detects a Steam installation, installs the chosen bundled mod, and supplies UE4SS v4 if it is missing.
It does not alter game saves. Press L for the newest bundled gameplay mod.

## Download

Use the [latest stable GitHub release](https://github.com/TheRotcod/WayfarerSpells/releases/latest) asset named `WayfarerSpells-Launcher.bat`. Run it locally to check for a new launcher release. Downloading and replacing the launcher requires the user's explicit approval. On error or decline the current launcher remains useful offline. A successful update retains the previous file as a versioned backup.

The launcher trusts releases in `TheRotcod/WayfarerSpells`. It compares the release tag with its own version, checks the reported size and SHA-256, then validates the version marker before replacing the batch file.

## Publishing

Release tags must use `vMAJOR.MINOR.PATCH` (for example `v0.7.0`). Upload the complete launcher using the exact asset name `WayfarerSpells-Launcher.bat`. Publish a stable release, not a prerelease. GitHub must report a SHA-256 digest for the asset. Upload the asset and verify its contents before making the release public. Obtain the repository owner's approval before publishing or syncing each update.

Launcher version and bundled gameplay-mod version are independent. Version 0.7.0 includes the previously built mod versions 0.5.0, 0.4.0, 0.3.0, 0.2.0 revision 2 and 0.1.0, plus the supplied UE4SS v4 distribution and its original license. The Lodestone runtime formula replacement is not included.
