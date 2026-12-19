# Troubleshoot and report a problem

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Fehlerdiagnose) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Troubleshooting) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Depannage) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Solucion-de-problemas)

<a name="profile"></a>

## Setup opens again when I expected my database

Connect the drive that holds your database. Check its drive letter or mount point, choose the **existing data folder** in setup and confirm the switch in the footer. A protected profile then asks you to unlock it. Choose an empty folder if you want to create a new database. [Set up and unlock](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Setup-unlock)

**I have a backup ZIP.** Extract the entire backup into an empty folder. In setup choose the option to take over an existing database and select the extracted database. This creates a copy. Have the unlock credentials for that database ready. [Open a backup](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore#create)

<a name="storage"></a>

## Saving fails or the profile is in use

Check free disk space, write protection and the connection to the drive. Quit any other VapiCore session using the same profile, including sessions running in the system tray. Reopen the profile once. If VapiCore reports incomplete recovery, quit and back up the entire profile folder before proceeding. Keep the database and accompanying files together. [Database and data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder)

<a name="hardware"></a>

## My security key is plugged in but cannot be found

Check the selected method. **FIDO2** and **OpenPGP** are separate functions. Plug the key in directly and use the device check under OpenPGP, or query the FIDO2 key under FIDO2.

For OpenPGP on Linux, `gpg --card-status` in a terminal shows whether GnuPG can reach the card. If the command is missing, install GnuPG through your distribution's software manager. If the public certificate travels with the database, insert the card and choose **Check key** when unlocking. If the certificate is missing on this computer, VapiCore shows the fingerprint. Confirm the import into your local GnuPG keyring. If the database has no copy, choose **Choose public key file** and open the public file for your card. Quit and reopen the Flatpak if the GnuPG agent was started after VapiCore. [Hardware keys and key files](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection#factor)

<a name="update-limit"></a>

## Only one update source works

Does GitHub work while GitLab returns **HTTP 429**? GitLab has temporarily limited requests. This can affect all devices that share your public IP address. Select **GitHub** under [Update source](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Network-ATF-app-updates#updates) or wait until the time shown. A generic server error can also have other causes.

<a name="report"></a>

## Send a useful issue report

1. Note the operating system, package type, screen, exact message and last action before the error. Say what you expected to happen.
2. If the app opens, go to **Settings → Debug** and generate a report. Review it, then copy or save it. If startup fails, the error text is enough to start with. [Diagnostic report](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Debug-diagnostics#report)
3. Remove personal paths from any terminal output. Keep your database, key files, PINs and recovery codes private. Choose either tracker to report the issue. [GitHub Issues](https://github.com/xXSunfaceXx/VapiCore/issues) · [GitLab Issues](https://gitlab.com/xXSunfaceXx/VapiCore/-/issues)

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)
