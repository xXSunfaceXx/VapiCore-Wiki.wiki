# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="28" height="28" alt=""> Sicherungen & Wiederherstellung

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Daten & Hilfe

Sicherungen bewahren einen früheren Stand deiner Datenbank. Eine Wiederherstellung ersetzt den aktuellen Stand durch die ausgewählte Sicherung.

<a name="create"></a>

## Sicherungen erstellen & auswählen

Zum Öffnen entpackst du das gesamte ZIP in einen leeren Ordner. Klicke im Einrichtungsmanager auf „Vorhandene Datenbank übernehmen“ und wähle die entpackte Datenbank. Eigene Kategoriesymbole und importierte Sprachdateien sind enthalten. Der Einrichtungsmanager kann Datenbankdateien bis 1 GiB übernehmen.

Die App behält die sieben neuesten verwalteten Sicherungen. Beim Erstellen weiterer Sicherungen können ältere ersetzt werden. Kopiere wichtige Stände zusätzlich an einen eigenen sicheren Ort. Nach einem unterbrochenen Schutzwechsel prüft VapiCore deine Sicherungen beim nächsten Öffnen. Hast du die Verschlüsselung entfernt und siehst noch eine Warnung, wähle unter Datenbankpasswort „Backups mit dem bisherigen Passwort entschlüsseln“. Gib dafür dein bisheriges Passwort ein.

**ZIP erstellen**

Wähle einen Dateinamen und einen Speicherort, zum Beispiel auf einem USB-Stick. Die ZIP-Datei enthält den aktuellen Stand und eine Anleitung in README.txt. Lass die Datenbank nach dem Entpacken mit der zugehörigen .access.json im selben Ordner, falls diese Datei vorhanden ist. Eine verschlüsselte Datenbank bleibt verschlüsselt.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="20" height="20" alt=""> **Automatische Backups**

Wähle Aus, stündlich, täglich, wöchentlich oder monatlich. Neue Datenbanken verwenden monatlich. Automatische Sicherungen benötigen eine laufende, entsperrte App. Ein Zeitplan ersetzt keine zusätzliche Kopie auf einem anderen Datenträger.

**Jetzt sichern & Aktualisieren**

Jetzt sichern erstellt eine Sicherung des aktuellen Stands, auch wenn die Automatik aus ist. Aktualisieren liest die Liste erneut. Verfügbares Backup zeigt Datum, Größe und Verschlüsselungsstatus der Sicherungen.

<a name="restore"></a>

## Wiederherstellen oder löschen

Öffne Sicherungen mit einer kompatiblen VapiCore-Version. Eine ältere App kann ein neueres Datenbankformat möglicherweise nicht lesen. Bewahre bei Passwort- oder Schlüsselwechseln die benötigten Zugangsdaten auch für ältere externe Sicherungen auf. Bleibt nach einem abgebrochenen Schutzwechsel die Rettungsmeldung stehen, schließe die App und sichere den gesamten Datenordner. Arbeite nur mit Kopien. Für eine SQLCipher- oder SQLite-Sicherung kopiere genau einen Kandidaten unter dem Namen Rettung.db in einen leeren Ordner. Kopiere den dazugehörigen Faktorbegleiter als Rettung.db.access.json daneben. Wähle im Einrichtungsmanager eines neuen Profils die Einzeldatei und öffne sie mit den zum Sicherungsstand gehörenden Zugangsdaten. Prüfe Daten und Stand, bevor du weitere Dateien verschiebst. Bei unbekannter Zuordnung oder einem alten verschlüsselten Container bewahre alle Dateien und wende dich an den Support.

1. Wähle die gewünschte Sicherung anhand des Datums. Sichere bei Bedarf zuerst deinen jetzigen Stand, denn spätere Änderungen werden durch Wiederherstellen ersetzt.
2. Klicke auf „Wiederherstellen“. Wenn du abbrichst, bleiben deine Eingaben erhalten. Bestätigst du in der Fußleiste, lädt VapiCore die Sicherung und verwirft ungespeicherte Eingaben in allen Fenstern. Eine geschützte Datenbank musst du danach erneut entsperren. Fehlt bei zusätzlichem Schutz die passende .access.json oder hat sie sich geändert, stoppt VapiCore vor dem Austausch. Lass die App geöffnet und lege die zu deiner aktuellen Datenbank gehörende .access.json wieder neben die Datenbankdatei. Versuche es dann erneut.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Ausgewählte Sicherung löschen**

Löschen betrifft nur die im Dropdown ausgewählte Sicherung. Bestätige oder brich die Rückfrage in der Fußleiste ab. Die aktive Datenbank kann über diesen Button nicht gelöscht werden.

## Passende Kapitel

- [Datenbank & Datenordner](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner)
- [Passwort & zusätzlicher Schutz](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz)
- [Daten gezielt zurücksetzen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Daten-gezielt-zurucksetzen)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion)
