# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Passwort & zusätzlicher Schutz

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Daten & Hilfe

Passwortschutz verschlüsselt die Datenbank. TOTP schützt den Zugang in der App. Eine Schlüsseldatei oder ein unterstützter Hardwarekey kann das Datenbankpasswort zusätzlich ergänzen. Du kannst den Schutz ändern und Sicherungen erstellen, während in den Rechnern Entwürfe offen sind. Die Entwürfe bleiben erhalten. Nur gespeicherte Daten gelangen in die Sicherung.

<a name="password"></a>

## Datenbankpasswort

Ein bereits bestätigter Schutzwechsel bleibt wirksam, auch wenn du einen späteren Schritt abbrichst. Außerhalb der App gespeicherte alte Kopien behalten ihren bisherigen Schutz. Beachte Hinweise zu Sicherungen nach einem Passwortwechsel.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Verschlüsselung aktivieren & Passwort ändern**

Aktivieren verlangt ein neues Passwort und dessen Wiederholung. Ändern verlangt zusätzlich das aktuelle Passwort. Weiter übernimmt die geprüfte Änderung. Abbrechen verwirft die Eingabe. Verwende ein langes, einzigartiges Passwort, das du sicher aufbewahrst.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-decrypt.png" width="20" height="20" alt=""> **Verschlüsselung entfernen**

Um die Datenbank unverschlüsselt zu speichern, deaktiviere zuerst TOTP, falls es aktiv ist. Entferne dann alle Zusatzschlüssel, einzeln oder gemeinsam. Gib anschließend dein Passwort ein und bestätige das Entfernen des Passwortschutzes.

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

Schließe einen unterstützten FIDO2-Schlüssel an und starte die Abfrage. Gib im separaten Dialog die Benutzer-PIN des Schlüssels ein. Im PIN-Fenster von VapiCore kannst du mit einem Rechtsklick ins Feld „Einfügen“ aufrufen. Bei der Einrichtung kann der Schlüssel zweimal blinken. Die erste Berührung registriert ihn, die zweite bestätigt den neuen Zugang. Beim späteren Entsperren fragt VapiCore den registrierten Schlüssel einmal ab. Im Windows-Sicherheitsdialog wähle den externen Sicherheitsschlüssel. Windows legt bei der Einrichtung einen Zugang auf dem Schlüssel an. Brichst du danach ab, kann der Eintrag auf dem Schlüssel bestehen bleiben. Erst deine Bestätigung in VapiCore ändert den Datenbankschutz.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & Geräte prüfen**

GnuPG braucht auf jedem Computer das öffentliche Zertifikat deiner Karte. Die PIN gibst du im Fenster von GnuPG oder am Kartenleser ein. Stecke die Karte ein und klicke auf „Geräte prüfen“. Fehlt das Zertifikat, wähle „Öffentliche Schlüsseldatei auswählen“ und öffne die öffentliche Datei aus deiner Kartensicherung (oft .asc). Bei PureBoot kannst du sie auch im Bootmenü exportieren. VapiCore prüft, ob sie zur Karte passt. Mit „Importieren“ bestätigst du die Aufnahme in den GnuPG-Schlüsselbund dieses Computers. Auf einem neuen Computer reicht „Schlüssel prüfen“, wenn das Zertifikat der Datenbank beiliegt. Unter Windows brauchst du GnuPG, zum Beispiel aus Gpg4win. Mit gpg --card-status kannst du die Karte prüfen. Wird sie nicht erkannt, ziehe weitere Sicherheitsschlüssel ab und schließe andere Kartenprogramme.

**Öffentlichen Schlüssel mit der Datenbank mitnehmen**

Die Mitnahme ist beim Einrichten voreingestellt. VapiCore speichert das öffentliche Zertifikat in der Begleitdatei mit der Endung .access.json. Nimm sie zusammen mit der Datenbank mit oder erstelle eine Datenbank-ZIP. Das Zertifikat kann Name und E-Mail-Adresse enthalten. Am neuen Computer steckst du die Karte ein, klickst auf „Schlüssel prüfen“ und bestätigst bei Bedarf den Import. Danach folgt die übliche Entsperrung mit Karte und Datenbankpasswort. Ohne mitgenommenes Zertifikat kannst du beim Entsperren die öffentliche Datei selbst auswählen. Unter „Zusätzlicher Schutz“ kannst du die Mitnahme auch für eine bereits eingerichtete Karte ein- oder ausschalten. Bereits erstellte Sicherungen behalten ihren Inhalt.

**Schutz bestätigen**

Prüfe den Schlüssel und bestätige den Hinweis zur Aufbewahrung. VapiCore übernimmt die Änderung. Unter Zusätzlicher Schutz siehst du, welche Verfahren aktiv sind.

**Zusätzliche Schlüssel entfernen**

Wähle unter „Zusätzlicher Schutz“ die Option zum Entfernen von Schlüsseln. Sind mehrere eingerichtet, markiere nur die, die du entfernen möchtest. Gib dein Datenbankpasswort ein und bestätige. VapiCore prüft die Schlüssel, die aktiv bleiben. Wähle dafür die bisherige Schlüsseldatei aus oder bestätige die Abfrage am jeweiligen Gerät. Den entfernten Schlüssel brauchst du dazu nicht. Passwort und TOTP bleiben unverändert. Die Schlüsseldatei auf deinem Datenträger bleibt erhalten.

<a name="lock"></a>

## App sperren

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Sperrbutton & Tray-Menü**

Du kannst VapiCore unter Datenbank, über das Schloss in der Fußleiste oder im Tray-Menü sperren. Die Sperre verwirft ungespeicherte Eingaben in allen Fenstern ohne Rückfrage. Speichere vorher, was du behalten möchtest. Zum Entsperren brauchst du das Passwort und die zusätzlich eingerichteten Schlüssel oder Codes.

## Passende Kapitel

- [Einrichten & entsperren](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Einrichten-entsperren)
- [Erscheinungsbild & Bedienung](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Erscheinungsbild-Bedienung)
- [Datenbank & Datenordner](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner)
- [Sicherungen & Wiederherstellung](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
