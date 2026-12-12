# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Technical help

Choose your operating system to install the app, or go straight to a symptom if you already use VapiCore.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| System | Packages and topics |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS)** | [DMG · Apple Silicon / Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS#install) |
| **[Troubleshoot a problem](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Troubleshooting)** | Missing data folder · Unable to save · Security key · Diagnostic report |

Published packages appear under **Releases → Assets**. A private GitHub repository returns 404 without access. An empty GitLab release list means no download has been published there yet.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Common questions

### How do I choose a different data folder?

Choose another valid data folder or an empty folder for a new profile. Read the footer prompt and confirm Switch and restart. Existing data is neither moved nor merged with the new profile.

[Understand the storage location](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder#location)

### How do I open a ZIP backup?

To open the backup, extract the entire ZIP into an empty folder. In the setup assistant, click “Import an existing database” and select the extracted database. Custom category icons and imported language files are included. The setup assistant can import database files up to 1 GiB.

[Create & select backups](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore#create)

### My OpenPGP card is detected. How do I add its public key?

Insert the card and choose “Check devices”. If VapiCore finds the card but its public key is missing, choose “Choose public key file”. Look for this file (often .asc) in your card backup. With PureBoot you can export the current public key from the boot menu. VapiCore checks the file against the encryption key on your card. Choose “Import” to save the matching public key in this computer’s GnuPG keyring. The file confirmation uses your VapiCore theme. Continue with the selected card. If a PIN is needed, follow the prompt from GnuPG or your card reader. On a new computer you can also choose the file when unlocking the database.

[Hardware key & key file](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection#factor)

### How do I create a diagnostic report?

Click Create report. It includes the app version, system information, technical settings and event summaries. Review its contents before sharing.

[Share a diagnostic report](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Debug-diagnostics#report)

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual)
