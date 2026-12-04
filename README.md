# Daybreak releases

Installers and update files for **Daybreak**, a desktop dashboard for macOS and Windows.
This repository holds release files only; Daybreak's source code is private.

## Install

Open the [latest release](https://github.com/Neo-Land/daybreak-releases/releases/latest) and download:

- **macOS** (Apple silicon and Intel): `Daybreak_<version>_universal.dmg`. Open it and drag
  Daybreak into Applications. The first time, macOS can't verify the developer: choose
  **Done**, then **System Settings → Privacy & Security → Open Anyway**.
- **Windows:** `Daybreak_<version>_x64-setup.exe`. If SmartScreen appears, choose
  **More info → Run anyway**.

After that, Daybreak keeps itself up to date: it checks this repository for new versions
and offers to install them.

## Verifying updates

Every update is signed. Daybreak only installs an update whose signature matches the key
built into the app, so a file that didn't come from Daybreak's own release builds is refused.
