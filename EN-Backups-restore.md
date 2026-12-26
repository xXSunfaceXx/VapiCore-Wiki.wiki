# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="28" height="28" alt=""> Backups & restore

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Data & help

Backups preserve an earlier database state. Restoring replaces the current state with the selected backup.

<a name="create"></a>

## Create & select backups

To open the backup, extract the entire ZIP into an empty folder. In the setup assistant, click “Import an existing database” and select the extracted database. Custom category icons and imported language files are included. The setup assistant can import database files up to 1 GiB.

The app keeps the seven newest managed backups. Creating more backups may replace older ones. Copy important versions to a separate safe location as well. After an interrupted change of protection, VapiCore checks your backups the next time you open the database. If you removed encryption and still see a warning, choose “Decrypt backups with the previous password” under Database password. Enter your previous password.

**Create ZIP**

Choose a file name and a location, such as a USB drive. The ZIP includes the current database and instructions in README.txt. After extraction, keep the database and its .access.json file together in the same folder if that file is present. An encrypted database stays encrypted.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="20" height="20" alt=""> **Automatic backups**

Choose Off, hourly, daily, weekly or monthly. New databases default to monthly. Automatic backups require the app to be running and unlocked. A schedule does not replace an additional copy on another drive.

**Back up now & refresh**

Back up now saves the current state even with automatic backups off. Refresh reloads the list. Available backup shows each backup’s date, size and encryption status.

<a name="restore"></a>

## Restore or delete

Open backups with a compatible VapiCore version. An older app may not read a newer database format. When changing passwords or keys, retain any credentials needed for older external backups. If recovery is still requested after restarting, close the app and copy the entire data folder. Work on copies only. For a SQLCipher or SQLite backup, copy one candidate to an empty folder as Recovery.db. Copy its matching factor companion alongside as Recovery.db.access.json. In setup for a new profile, select the single file and open it with the credentials for that snapshot. Check the contents before moving other files. Keep everything and contact support if the companion is uncertain or the backup uses the old encrypted container format.

1. Choose the backup by its date. Back up your current state first if needed, because restoring replaces changes made since the backup.
2. Click Restore and confirm in the footer to load the backup. Restoring discards unsaved changes in all windows. Cancelling keeps them. If you restore a protected database, you’ll need to unlock it again. If you use extra protection and the .access.json file is missing or has changed, VapiCore stops before replacing the database. Keep the app open, put the .access.json file for your current database back next to it and try again.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Delete selected backup**

Delete affects only the backup selected in the dropdown. Confirm or cancel the footer prompt. This button cannot delete the active database.

## Related chapters

- [Database & data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder)
- [Password & additional protection](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection)
- [Reset selected data](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Reset-selected-data)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion)
