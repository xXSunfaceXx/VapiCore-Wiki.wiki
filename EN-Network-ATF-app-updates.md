# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="28" height="28" alt=""> Network, ATF & app updates

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Personalise

Local data remains available offline. Enable internet access for ATF requests, external links and update checks.

<a name="permission"></a>

## Allow internet access

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="20" height="20" alt=""> **Allow internet connections & footer button**

The switch and internet icon on the right of the footer control the same permission. It applies to VapiCore, not your computer’s entire internet connection. Offline, you can keep using saved recipes, ingredients and statistics.

<a name="atf"></a>

## Update the ATF catalogue

The catalogue count and dates show your local data state. Catalogue and statistics may have been updated at different times. The bundled data is available before you update it yourself. The statistics date changes only when VapiCore imports at least one set of statistics and finishes updating all the requested statistics.

To reload ATF data for a flavour, open Ingredient statistics from its context menu. Click “Refresh statistics” on the “ATF curves” tab. This requires an ATF link and internet permission. Not every ATF entry has usable statistics.

**Flavours & manufacturers**

Updates the public catalogue and adds new flavours and manufacturers. It does not automatically add new flavours to your personal stock. You can then choose them from the catalogue.

**Statistics: own ingredients**

Loads ATF statistics for matched flavours in your ingredient list. This needs fewer requests than the full catalogue. Flavours without an unambiguous ATF match are reported.

**Statistics: entire catalogue**

Loads statistics for every flavour in the local catalogue. This replaces Own ingredients as the statistics scope. It may take around 20 to 30 minutes because requests are paced. Saved statistics can be viewed offline.

**Update & cancel**

Choose at least one scope and click Update. All switches start unselected. You can update the catalogue together with one statistics scope. The footer shows progress and results. Cancel stops the current retrieval, retaining entries already saved.

<a name="updates"></a>

## Update VapiCore

The available update path depends on the installed edition. If no update service is available, this view cannot start an installation. After an error, read the message and reload the status before repeating an installation with an unclear outcome.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="20" height="20" alt=""> **Check for updates**

Choose Off, daily, weekly or monthly for scheduled checks. Check for updates now starts one check. Internet permission and an update service for this edition must be available.

**Update source**

Automatic checks GitHub first. If GitHub is temporarily unavailable, VapiCore tries the configured GitLab mirror. Select a provider to check only that source. If a provider reports too many requests, it may also be counting requests from other devices that share your public IP address. Choose the other source or try again later. Any wait time shown in the footer applies to the affected provider.

**Update notice, download & install**

Open the update notice in the footer. Downloading an update keeps your entries intact. If Restart and install is available, save anything you want to keep before selecting it. Restarting discards unsaved changes in all windows.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Flatpak with the update service**

Click the bell in the footer and choose “Download in browser”. VapiCore only verifies the update information. Once the download finishes, save your work and quit VapiCore. Open the downloaded .flatpak file and confirm the update in the system installer.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Linux archive (.tar.gz)**

Click the bell in the footer and choose “Save archive as…”. VapiCore downloads and verifies the archive. Choose a folder and confirm the file name in the save dialog. Save your work and quit VapiCore. Extract the .tar.gz file to a new folder and launch VapiCore there. If you use a menu entry, recreate it from the new copy. Keep your database folder.

**Cancel**

While VapiCore checks for updates, downloads an update or verifies it, click “Cancel” in the settings or footer to stop it. Cancel a Flatpak download in your browser. “Cancel” cannot stop an installation already in progress.

## Related chapters

- [Stock, statistics & flavour map](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Stock-statistics-flavour-map)
- [Manage manufacturers](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Manage-manufacturers)
- [Debug & diagnostics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Debug-diagnostics)
- [Backups & restore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Netzwerk-ATF-App-Updates) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Network-ATF-app-updates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reseau-ATF-mises-a-jour) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Red-ATF-actualizaciones)
