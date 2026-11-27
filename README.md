# LimoTech updates

Public update manifests and installers for LimoTech.

- Desktop manifest: [`desktop/latest.json`](desktop/latest.json)
- Desktop installers are attached to [Releases](https://github.com/rambomicho/limotech-updates/releases)

These files are not secrets. The Windows installer does not contain passwords, API tokens, or a Google client secret. Sign-in details stay on the office PC in `%APPDATA%\LimoTech` and Windows Credential Manager, which the installer never deletes.

The LimoTech desktop program reads:

`https://raw.githubusercontent.com/rambomicho/limotech-updates/main/desktop/latest.json`
