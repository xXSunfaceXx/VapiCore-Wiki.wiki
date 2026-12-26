# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Technische Hilfe

Wähle dein Betriebssystem für die Installation. Wenn VapiCore bereits eingerichtet ist, kannst du direkt beim passenden Fehlerbild einsteigen.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| System | Pakete und Themen |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren)** | [Universal-DMG · Apple Silicon & Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren#install) |
| **[Fehler eingrenzen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Fehlerdiagnose)** | Datenordner fehlt · Speichern schlägt fehl · Sicherheitsschlüssel · Diagnosebericht |

Wähle unter **Releases → Assets** das Paket für dein Betriebssystem.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Häufige Fragen

### Wie wähle ich einen anderen Datenordner?

Wähle einen anderen gültigen Datenordner oder einen leeren Ordner für ein neues Profil. Lies die Rückfrage in der Fußleiste und bestätige Wechseln und neu starten. Die bisherigen Daten werden weder verschoben noch mit dem neuen Profil zusammengeführt.

[Speicherort verstehen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner#location)

### Wie öffne ich eine ZIP-Sicherung?

Zum Öffnen entpackst du das gesamte ZIP in einen leeren Ordner. Klicke im Einrichtungsmanager auf „Vorhandene Datenbank übernehmen“ und wähle die entpackte Datenbank. Eigene Kategoriesymbole und importierte Sprachdateien sind enthalten. Der Einrichtungsmanager kann Datenbankdateien bis 1 GiB übernehmen.

[Sicherungen erstellen & auswählen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung#create)

### Meine OpenPGP-Karte wird erkannt. Wie füge ich ihren öffentlichen Schlüssel hinzu?

GnuPG braucht auf jedem Computer das öffentliche Zertifikat deiner Karte. Die PIN gibst du im Fenster von GnuPG oder am Kartenleser ein. Stecke die Karte ein und klicke auf „Geräte prüfen“. Fehlt das Zertifikat, wähle „Öffentliche Schlüsseldatei auswählen“ und öffne die öffentliche Datei aus deiner Kartensicherung (oft .asc). Bei PureBoot kannst du sie auch im Bootmenü exportieren. VapiCore prüft, ob sie zur Karte passt. Mit „Importieren“ bestätigst du die Aufnahme in den GnuPG-Schlüsselbund dieses Computers. Auf einem neuen Computer reicht „Schlüssel prüfen“, wenn das Zertifikat der Datenbank beiliegt. Unter Windows brauchst du GnuPG, zum Beispiel aus Gpg4win. Mit gpg --card-status kannst du die Karte prüfen. Wird sie nicht erkannt, ziehe weitere Sicherheitsschlüssel ab und schließe andere Kartenprogramme.

[Hardwarekey & Schlüsseldatei](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz#factor)

### Wie entferne ich nur einen meiner zusätzlichen Schlüssel?

Wähle unter „Zusätzlicher Schutz“ die Option zum Entfernen von Schlüsseln. Sind mehrere eingerichtet, markiere nur die, die du entfernen möchtest. Gib dein Datenbankpasswort ein und bestätige. VapiCore prüft die Schlüssel, die aktiv bleiben. Wähle dafür die bisherige Schlüsseldatei aus oder bestätige die Abfrage am jeweiligen Gerät. Den entfernten Schlüssel brauchst du dazu nicht. Passwort und TOTP bleiben unverändert. Die Schlüsseldatei auf deinem Datenträger bleibt erhalten.

[Hardwarekey & Schlüsseldatei](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz#factor)

### Wie erstelle ich einen Diagnosebericht?

Klicke auf Bericht erstellen. Der Bericht zeigt unter anderem Appversion, Systemangaben, technische Einstellungen und zusammengefasste Ereignisse. Prüfe den Inhalt vor dem Weitergeben.

[Diagnosebericht weitergeben](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Debug-Diagnose#report)

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch)
