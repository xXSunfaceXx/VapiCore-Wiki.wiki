# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/user-database.png" width="28" height="28" alt=""> Setup & unlock

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Getting started

Setup chooses your data folder and database protection. You then select the features you want to use.

<a name="start"></a>

## Language, appearance & location

If you moved the entire profile, select the data folder in its new location, or click Choose database and open the database file in its profile subfolder. Confirm the switch in the footer. If the old folder is empty or was deleted, select an empty data folder. After restarting, you can create a database there or import a copy of a database file you saved separately.

**Language & palette**

First-time setup starts with the Midnight palette. Choose your language and palette at the top. If you choose a different folder for a new database, setup keeps your palette when it restarts. Use Ctrl and the mouse wheel to adjust the interface size.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-folder.png" width="20" height="20" alt=""> **Choose data folder**

Choose an empty folder for a new database or the data folder of an existing one. You can still change folders or import a database file after entering a password. If you’ve started setting up TOTP, turn it off first. Confirm the folder change in the footer.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/user-database.png" width="20" height="20" alt=""> **Use an existing database**

Select an existing database file to copy it into the new data folder. Use that file’s credentials if it is protected. The password you entered for a new database won’t be applied to the copy.

<a name="create"></a>

## New database

If TOTP setup expires, restart it with the offered retry button and use the newly displayed secret. Next remains disabled until you confirm saving the newly generated recovery codes.

**Database name**

Give the new database a recognisable name. You can manage its name and location later under Database.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Encryption, password & confirmation**

Encryption is off by default for a new database. To protect it, enable database encryption and enter your password twice. Choose a long, unique password or a long, random passphrase and keep it safe.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/totp-authenticator.png" width="20" height="20" alt=""> **Set up TOTP**

With encryption enabled, you can also set up a time-based code. Scan the QR code with your authenticator app or enter the displayed secret. Enter the current six-digit code and keep the recovery codes shown afterwards.

**Next, Back & Start VapiCore**

Next opens feature selection. The left arrow returns to the previous step. Choose your features and finish with Start VapiCore. You can start without optional features and enable them later.

<a name="unlock"></a>

## Open a protected database

1. Enter the database password. If you have set up several keys, choose whichever you have with you. The password and any one registered key file or hardware key are enough for this step.
2. Click Unlock database. If TOTP is enabled, a separate field then asks for the current code or an unused recovery code.
3. Confirm again. The left arrow on the code screen returns to password entry. After repeated incorrect codes, wait for the displayed delay to expire.

## Related chapters

- [Database & data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder)
- [Password & additional protection](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection)
- [Stock, statistics & flavour map](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Stock-statistics-flavour-map)
- [Appearance & interaction](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Appearance-interaction)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Einrichten-entsperren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Setup-unlock) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Configurer-deverrouiller) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Configurar-desbloquear)
