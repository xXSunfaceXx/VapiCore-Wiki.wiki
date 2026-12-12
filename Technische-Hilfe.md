# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Technische Hilfe

Wähle dein Betriebssystem für die Installation. Wenn VapiCore bereits eingerichtet ist, kannst du direkt beim passenden Fehlerbild einsteigen.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| System | Pakete und Themen |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren)** | [DMG · Apple Silicon / Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren#install) |
| **[Fehler eingrenzen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Fehlerdiagnose)** | Datenordner fehlt · Speichern schlägt fehl · Sicherheitsschlüssel · Diagnosebericht |

Paketdateien findest du bei einer Veröffentlichung unter **Releases → Assets**. Ein privates GitHub-Repo zeigt ohne Zugriff 404. Sind auf GitLab keine Pakete aufgeführt, ist dort noch kein Download veröffentlicht.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Häufige Fragen

### Wie wähle ich einen anderen Datenordner?

Wähle einen anderen gültigen Datenordner oder einen leeren Ordner für ein neues Profil. Lies die Rückfrage in der Fußleiste und bestätige Wechseln und neu starten. Die bisherigen Daten werden weder verschoben noch mit dem neuen Profil zusammengeführt.

[Speicherort verstehen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner#location)

### Wie öffne ich eine ZIP-Sicherung?

Zum Öffnen entpackst du das gesamte ZIP in einen leeren Ordner. Klicke im Einrichtungsmanager auf „Vorhandene Datenbank übernehmen“ und wähle die entpackte Datenbank. Eigene Kategoriesymbole und importierte Sprachdateien sind enthalten. Der Einrichtungsmanager kann Datenbankdateien bis 1 GiB übernehmen.

[Sicherungen erstellen & auswählen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung#create)

### Meine OpenPGP-Karte wird erkannt. Wie füge ich ihren öffentlichen Schlüssel hinzu?

Stecke die Karte ein und klicke auf „Geräte prüfen“. Erkennt VapiCore die Karte, aber ihr öffentlicher Schlüssel fehlt, klicke auf „Öffentliche Schlüsseldatei auswählen“. Die Datei (oft .asc) bekommst du aus der Sicherung deiner Karte. Bei PureBoot kannst du den aktuellen öffentlichen Schlüssel im Bootmenü exportieren. VapiCore vergleicht die Datei mit dem Entschlüsselungsschlüssel auf der Karte. Bestätige „Importieren“, um den passenden öffentlichen Schlüssel im GnuPG-Schlüsselbund dieses Computers zu speichern. Fahre mit der ausgewählten Karte fort. Die Bestätigung der Datei siehst du im VapiCore-Farbschema. Verlangt die Karte eine PIN, folge der Aufforderung von GnuPG oder deinem Kartenleser. Auf einem neuen Computer findest du dieselbe Dateiauswahl beim Entsperren.

[Hardwarekey & Schlüsseldatei](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz#factor)

### Wie erstelle ich einen Diagnosebericht?

Klicke auf Bericht erstellen. Der Bericht zeigt unter anderem Appversion, Systemangaben, technische Einstellungen und zusammengefasste Ereignisse. Prüfe den Inhalt vor dem Weitergeben.

[Diagnosebericht weitergeben](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Debug-Diagnose#report)

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch)
