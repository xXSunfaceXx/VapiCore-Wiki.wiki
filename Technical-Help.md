# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Technical help

Choose your operating system to install the app, or go straight to a symptom if you already use VapiCore.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| System | Packages and topics |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS)** | [Universal DMG · Apple Silicon & Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS#install) |
| **[Troubleshoot a problem](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Troubleshooting)** | Missing data folder · Unable to save · Security key · Diagnostic report |

Under **Releases → Assets**, choose the package for your operating system.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Common questions

### How do I choose a different data folder?

Choose another valid data folder or an empty folder for a new profile. Read the footer prompt and confirm Switch and restart. Existing data is neither moved nor merged with the new profile.

[Understand the storage location](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder#location)

### How do I open a ZIP backup?

To open the backup, extract the entire ZIP into an empty folder. In the setup assistant, click “Import an existing database” and select the extracted database. Custom category icons and imported language files are included. The setup assistant can import database files up to 1 GiB.

[Create & select backups](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore#create)

### My OpenPGP card is detected. How do I add its public key?

GnuPG needs the card’s public certificate on each computer. Enter the PIN in the GnuPG window or on the card reader. Insert the card and choose “Check devices”. If the certificate is missing, choose “Choose public key file” and open the public file from your card backup (often .asc). PureBoot can also export it from the boot menu. VapiCore checks that it matches the card. Choose “Import” to add it to this computer’s GnuPG keyring. On a new computer, choose “Check key” if the certificate is included with the database. On Windows you need GnuPG, available with Gpg4win. Check the card with gpg --card-status. If it is missing, unplug other security keys and close other smartcard programs.

[Hardware key & key file](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection#factor)

### How do I remove just one of my additional keys?

Under Additional protection, choose the option to remove keys. If you have several keys, select only those you want to remove. Enter your database password and confirm. VapiCore verifies the keys you keep. Select the existing key file or respond to the prompt for each device. You do not need the key you are removing. Your password, TOTP settings and the key file on disk stay unchanged.

[Hardware key & key file](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection#factor)

### How do I create a diagnostic report?

Click Create report. It includes the app version, system information, technical settings and event summaries. Review its contents before sharing.

[Share a diagnostic report](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Debug-diagnostics#report)

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual)
