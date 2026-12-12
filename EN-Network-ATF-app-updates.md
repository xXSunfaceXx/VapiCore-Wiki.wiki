# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="28" height="28" alt=""> Network, ATF & app updates

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Personalise

Local data remains available offline. Enable internet access for ATF requests, external links and update checks.

<a name="permission"></a>

## Allow internet access

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="20" height="20" alt=""> **Allow internet connections & footer button**

The switch and internet icon on the right of the footer control the same permission. It applies to VapiCore, not your computer’s entire internet connection. Offline, you can keep using saved recipes, ingredients and statistics.

<a name="atf"></a>

## Update the ATF catalogue

The catalogue count and dates show your local data state. Catalogue and statistics may have been updated at different times. The bundled data is available before you update it yourself.

If an individual flavour has no statistics or needs refreshing, open ATF statistics from its ingredient context menu and use Refresh statistics. This requires a matching ATF reference and internet permission. Not every ATF entry has usable statistics.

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

Automatic checks GitHub first. If GitHub is temporarily unavailable, VapiCore tries the configured GitLab mirror. Select a provider to check only that source.

**Update notice, download & install**

A matching update produces a footer notice. Open it and follow the offered action. Downloading alone does not install anything. If Restart and install is offered, save pending work first and wait for completion.

**Cancel**

While the app checks for an update, downloads it or verifies it, Cancel stops that operation. The action appears on the settings page and in the footer progress message. Replacing the app files after installation starts is a separate step.

## Related chapters

- [Stock, statistics & flavour map](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Stock-statistics-flavour-map)
- [Manage manufacturers](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Manage-manufacturers)
- [Debug & diagnostics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Debug-diagnostics)
- [Backups & restore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Netzwerk-ATF-App-Updates) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Network-ATF-app-updates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reseau-ATF-mises-a-jour) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Red-ATF-actualizaciones)
