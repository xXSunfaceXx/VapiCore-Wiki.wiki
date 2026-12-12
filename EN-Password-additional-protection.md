# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Password & additional protection

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Data & help

Password protection encrypts the database. TOTP protects access within the app. A key file or supported hardware key can add another requirement to the database password.

<a name="password"></a>

## Database password

A confirmed protection change remains effective even if you cancel a later step. Old copies stored outside the app keep their previous protection. Pay attention to backup notices after changing the password.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Enable encryption & change password**

Enabling encryption requires a new password and confirmation. Changing it also requires the current password. Next applies the validated change. Cancel discards the input. Use a long, unique password and keep it safe.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-decrypt.png" width="20" height="20" alt=""> **Remove encryption**

This deliberate choice leaves the database unencrypted. Active TOTP and additional keys must be removed first. The app guides you through the required steps. Password entry and explicit confirmation are required to remove encryption.

<a name="totp"></a>

## Authenticator & recovery codes

TOTP is not an additional encryption key for a copied database file. A recovery code also cannot replace a lost key file or hardware key.

1. Choose Set up TOTP and confirm your current password. Replacing existing TOTP also requires its current code or a valid recovery code.
2. Scan the QR code or enter the setup key in your authenticator app. Enter the current six-digit code in VapiCore and choose Next.
3. Keep the recovery codes separately and safely. Confirm that you have saved them and click Activate TOTP. Your new authenticator takes effect at this point. Each recovery code can be used once.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/totp-authenticator.png" width="20" height="20" alt=""> **Change & disable TOTP**

When changing authenticators, open Explanation to see how long the old authenticator remains valid. To disable TOTP, enter your password and a current code or recovery code.

<a name="factor"></a>

## Hardware key & key file

Create ZIP automatically includes the companion file used for unlocking. Keep your personal key file or hardware key separate.

**Method & current password**

Open Hardware key & key file in the unlocked database. Enter the current database password and choose the method to add. If you add a FIDO2 key or an OpenPGP card alongside a key file, you can choose between them when unlocking.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/keyfile.png" width="20" height="20" alt=""> **Create or choose a key file**

Enable Create new key file to create one, or choose an existing file with Check key. Keep a safe copy separate from the database. Changing its contents later makes it unusable as that key.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/fido.png" width="20" height="20" alt=""> **Check FIDO2 key**

Connect a supported FIDO2 key and start the check. Enter the key’s user PIN in the separate dialog. During setup the key may flash twice. The first touch registers it and the second confirms the new access method. On later unlocks VapiCore requests one confirmation from the registered key.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & check devices**

Insert the card and choose “Check devices”. If VapiCore finds the card but its public key is missing, choose “Choose public key file”. Look for this file (often .asc) in your card backup. With PureBoot you can export the current public key from the boot menu. VapiCore checks the file against the encryption key on your card. Choose “Import” to save the matching public key in this computer’s GnuPG keyring. The file confirmation uses your VapiCore theme. Continue with the selected card. If a PIN is needed, follow the prompt from GnuPG or your card reader. On a new computer you can also choose the file when unlocking the database.

**Confirm protection**

Verify the key and acknowledge the reminder about keeping it safe. VapiCore applies the change. Additional protection shows which methods are active.

**Remove additional keys**

Enter the current database password and confirm to remove all registered additional keys. The database stays password-protected. Your key file is kept.

<a name="lock"></a>

## Lock the app

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Lock button & tray menu**

Lock app under Database, the footer lock and the tray action use the same locking process. Save or discard any pending edits when prompted. Unlocking requires the password, additional key and TOTP where configured.

## Related chapters

- [Setup & unlock](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Setup-unlock)
- [Appearance & interaction](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Appearance-interaction)
- [Database & data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder)
- [Backups & restore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
