# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Passwort & zusätzlicher Schutz

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Daten & Hilfe

Passwortschutz verschlüsselt die Datenbank. TOTP schützt den Zugang in der App. Eine Schlüsseldatei oder ein unterstützter Hardwarekey kann das Datenbankpasswort zusätzlich ergänzen.

<a name="password"></a>

## Datenbankpasswort

Ein bereits bestätigter Schutzwechsel bleibt wirksam, auch wenn du einen späteren Schritt abbrichst. Außerhalb der App gespeicherte alte Kopien behalten ihren bisherigen Schutz. Beachte Hinweise zu Sicherungen nach einem Passwortwechsel.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Verschlüsselung aktivieren & Passwort ändern**

Aktivieren verlangt ein neues Passwort und dessen Wiederholung. Ändern verlangt zusätzlich das aktuelle Passwort. Weiter übernimmt die geprüfte Änderung. Abbrechen verwirft die Eingabe. Verwende ein langes, einzigartiges Passwort, das du sicher aufbewahrst.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-decrypt.png" width="20" height="20" alt=""> **Verschlüsselung entfernen**

Um die Datenbank unverschlüsselt zu speichern, deaktiviere zuerst TOTP, falls es aktiv ist. Eingerichtete Zusatzschlüssel entfernst du gemeinsam. Gib anschließend dein Passwort ein und bestätige das Entfernen des Passwortschutzes.

<a name="totp"></a>

## Authenticator & Wiederherstellungscodes

TOTP ist kein zusätzlicher Verschlüsselungsschlüssel für eine kopierte Datenbankdatei. Ein Wiederherstellungscode ersetzt auch keine verlorene Schlüsseldatei und keinen verlorenen Hardwarekey.

1. Wähle TOTP einrichten und bestätige dein aktuelles Passwort. Beim Ersetzen eines vorhandenen TOTP wird auch der bisherige Code oder ein gültiger Wiederherstellungscode benötigt.
2. Scanne den QR-Code oder gib den Einrichtungsschlüssel in deiner Authenticator-App ein. Trage den aktuellen sechsstelligen Code in VapiCore ein und wähle „Weiter“.
3. Bewahre die Wiederherstellungscodes getrennt und sicher auf. Bestätige, dass du sie gespeichert hast, und klicke auf TOTP aktivieren. Erst dann gilt der neue Authenticator. Jeder Wiederherstellungscode ist einmal verwendbar.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/totp-authenticator.png" width="20" height="20" alt=""> **TOTP ändern & deaktivieren**

Beim Wechsel erklärt der Abschnitt „Erklärung“, wie lange der bisherige Authenticator gültig ist. Zum Deaktivieren brauchst du dein Passwort und einen aktuellen Code oder Wiederherstellungscode.

<a name="factor"></a>

## Hardwarekey & Schlüsseldatei

„ZIP erstellen“ sichert die zum Entsperren benötigte Begleitdatei automatisch mit. Bewahre deine persönliche Schlüsseldatei oder deinen Hardwarekey getrennt auf.

**Verfahren & aktuelles Passwort**

Öffne Hardwarekey & Schlüsseldatei in der entsperrten Datenbank. Gib das aktuelle Datenbankpasswort ein und wähle das gewünschte Verfahren. Wenn du zur Schlüsseldatei einen FIDO2-Schlüssel oder eine OpenPGP-Karte hinzufügst, kannst du beim Entsperren zwischen ihnen wählen.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/keyfile.png" width="20" height="20" alt=""> **Schlüsseldatei erstellen oder wählen**

Aktiviere Neue Schlüsseldatei erstellen, um eine Datei anzulegen, oder wähle eine vorhandene über Schlüssel prüfen. Bewahre eine sichere Kopie getrennt von der Datenbank auf. Ein späteres Ändern des Dateiinhalts macht sie als Schlüssel unbrauchbar.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/fido.png" width="20" height="20" alt=""> **FIDO2-Schlüssel abfragen**

Schließe einen unterstützten FIDO2-Schlüssel an und starte die Abfrage. Gib im separaten Dialog die Benutzer-PIN des Schlüssels ein. Bei der Einrichtung kann der Schlüssel zweimal blinken. Die erste Berührung registriert ihn, die zweite bestätigt den neuen Zugang. Beim späteren Entsperren fragt VapiCore den registrierten Schlüssel einmal ab.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & Geräte prüfen**

Stecke die Karte ein und klicke auf „Geräte prüfen“. Erkennt VapiCore die Karte, aber ihr öffentlicher Schlüssel fehlt, klicke auf „Öffentliche Schlüsseldatei auswählen“. Die Datei (oft .asc) bekommst du aus der Sicherung deiner Karte. Bei PureBoot kannst du den aktuellen öffentlichen Schlüssel im Bootmenü exportieren. VapiCore vergleicht die Datei mit dem Entschlüsselungsschlüssel auf der Karte. Bestätige „Importieren“, um den passenden öffentlichen Schlüssel im GnuPG-Schlüsselbund dieses Computers zu speichern. Fahre mit der ausgewählten Karte fort. Die Bestätigung der Datei siehst du im VapiCore-Farbschema. Verlangt die Karte eine PIN, folge der Aufforderung von GnuPG oder deinem Kartenleser. Auf einem neuen Computer findest du dieselbe Dateiauswahl beim Entsperren.

**Schutz bestätigen**

Prüfe den Schlüssel und bestätige den Hinweis zur Aufbewahrung. VapiCore übernimmt die Änderung. Unter Zusätzlicher Schutz siehst du, welche Verfahren aktiv sind.

**Zusätzliche Schlüssel entfernen**

Mit dem aktuellen Datenbankpasswort und deiner Bestätigung entfernst du alle eingerichteten Zusatzschlüssel. Die Datenbank bleibt passwortgeschützt. Deine Schlüsseldatei bleibt erhalten.

<a name="lock"></a>

## App sperren

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Sperrbutton & Tray-Menü**

App sperren unter Datenbank, das Schloss rechts in der Fußleiste und die Tray-Aktion öffnen denselben Sperrvorgang. Speichere oder verwerfe angezeigte offene Eingaben. Entsperren führt wieder über Passwort, Zusatzschlüssel und gegebenenfalls TOTP.

## Passende Kapitel

- [Einrichten & entsperren](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Einrichten-entsperren)
- [Erscheinungsbild & Bedienung](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Erscheinungsbild-Bedienung)
- [Datenbank & Datenordner](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner)
- [Sicherungen & Wiederherstellung](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
