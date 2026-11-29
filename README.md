# PMO Toolkit — Releases

Install with the setup in `installers/` (or through Sahra Hub). Installed copies update themselves from this page.
The bare program file is also in [Releases](../../releases/latest) and `builds/`, used by the in-app updater.

Requirements: Windows 10/11, Microsoft Edge WebView2 Runtime, Microsoft Project and Microsoft Excel.

© 2026 Eng. Amr Karam. All rights reserved.

## Installer
`installers/` holds a normal Windows installer of the same version (listed as `installer` in
`latest.json`; Sahra Hub installs from it). It installs per user to
`%LOCALAPPDATA%\Programs\PMO Toolkit`. Make it with `python3 make_installer.py builds/<exe> <version>`
after updating `latest.json` (needs `makensis`).
