# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Password & additional protection

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Data & help

Password protection encrypts the database. TOTP protects access within the app. A key file or supported hardware key can add another requirement to the database password. You can change protection settings and create backups with drafts open in either calculator. Your drafts stay open. Backups contain only saved data.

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

Connect a supported FIDO2 key and start the check. Enter the key’s user PIN in the separate dialog. In VapiCore’s PIN window, right-click the field to show “Paste”. During setup the key may flash twice. The first touch registers it and the second confirms the new access method. On later unlocks VapiCore requests one confirmation from the registered key. In the Windows Security dialog, choose the external security key. Windows stores a credential on the key during setup. If you cancel, this credential may remain on the key. VapiCore changes database protection only when you confirm.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & check devices**

GnuPG needs the card’s public certificate on each computer. Enter the PIN in the GnuPG window or on the card reader. Insert the card and choose “Check devices”. If the certificate is missing, choose “Choose public key file” and open the public file from your card backup (often .asc). PureBoot can also export it from the boot menu. VapiCore checks that it matches the card. Choose “Import” to add it to this computer’s GnuPG keyring. On a new computer, choose “Check key” if the certificate is included with the database. On Windows you need GnuPG, available with Gpg4win. Check the card with gpg --card-status. If it is missing, unplug other security keys and close other smartcard programs.

**Keep the public key with the database**

This option is on when you set up a card. VapiCore stores the public certificate in the .access.json file beside the database. Take both files together or create a database backup ZIP. The certificate may contain a name and email address. On the new computer, insert the card, choose “Check key” and confirm the import if prompted. Then unlock with your card and database password as usual. If the certificate was not included, you can choose its public file when unlocking. Under additional protection you can turn this option on or off for an existing card. Existing backups keep their original contents.

**Confirm protection**

Verify the key and acknowledge the reminder about keeping it safe. VapiCore applies the change. Additional protection shows which methods are active.

**Remove additional keys**

Under Additional protection, choose the option to remove keys. If you have several keys, select only those you want to remove. Enter your database password and confirm. VapiCore verifies the keys you keep. Select the existing key file or respond to the prompt for each device. You do not need the key you are removing. Your password, TOTP settings and the key file on disk stay unchanged.

<a name="lock"></a>

## Lock the app

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Lock button & tray menu**

Lock VapiCore from Database settings, the padlock in the footer or the tray menu. Locking discards unsaved changes in all windows without asking. Save anything you want to keep first. To unlock, enter your password and use any additional keys or codes you set up.

## Related chapters

- [Setup & unlock](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Setup-unlock)
- [Appearance & interaction](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Appearance-interaction)
- [Database & data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder)
- [Backups & restore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
