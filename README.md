# StageCast Studio — downloads & updates

This repository hosts the Windows installers for **StageCast Studio**, a video switcher and live-streaming program for events and teaching.

## Download

Get the latest installer from **[Releases → Latest](../../releases/latest)**: `StageCast-Studio-Setup-<version>.exe`

- Install over an older version — scenes, settings and projects are kept.
- If Windows shows "Windows protected your PC", click **More info → Run anyway** (the installer is not code-signed yet).

## Automatic updates

Version 0.3.0 and newer check this repository for updates at startup and every 4 hours. When a new version is published here, a window pops up in the program: **Update now** or **Close**. No reinstall is needed.

Each release must contain these three files (built by `npm run dist:win`):

| File | Purpose |
|---|---|
| `StageCast-Studio-Setup-<version>.exe` | Installer / update package |
| `StageCast-Studio-Setup-<version>.exe.blockmap` | Lets the program download only the changed parts |
| `latest.yml` | Tells installed copies which version is newest (with a sha512 checksum) |

Releases must be published (not draft or pre-release), tagged `v<version>`.

> Keep this repository public so installed copies can see new versions, and protect the GitHub account with two-factor authentication: whoever can publish here can update every installed copy.
