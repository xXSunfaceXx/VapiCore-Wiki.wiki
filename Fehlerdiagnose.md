# Probleme eingrenzen und melden

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Fehlerdiagnose) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Troubleshooting) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Depannage) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Solucion-de-problemas)

<a name="profile"></a>

## Nach dem Start erscheint wieder die Einrichtung

Hast du eine vorhandene Datenbank erwartet, schließe zuerst ihren Datenträger an. Prüfe Laufwerksbuchstabe oder Einhängepunkt und wähle im Einrichtungsmanager den **bisherigen Datenordner**. Nach dem Wechsel in der Fußleiste folgt bei einem geschützten Profil die Entsperrung. Ein leerer Ordner ist die richtige Wahl, wenn du eine neue Datenbank anlegen möchtest. [Einrichten und entsperren](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Einrichten-entsperren)

**Eine ZIP-Sicherung liegt vor.** Entpacke das ganze Sicherungs-ZIP in einen leeren Ordner. Wähle im Einrichtungsmanager **Vorhandene Datenbank übernehmen** und dann die entpackte Datenbank. Die Übernahme erstellt eine Kopie. Halte die zugehörigen Entsperrmittel bereit. [Sicherung öffnen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung#create)

<a name="storage"></a>

## Speichern schlägt fehl oder das Profil ist belegt

Prüfe freien Speicherplatz, Schreibschutz und den Sitz des Datenträgers. Beende eine zweite VapiCore-Instanz mit demselben Profil, auch im Infobereich eines anderen Rechners. Öffne das Profil anschließend einmal neu. Meldet VapiCore eine ausstehende Wiederherstellung, beende die App und sichere den vollständigen Profilordner, bevor du weiterarbeitest. Lasse die Datenbank und ihre Begleitdateien zusammen. [Datenbank und Datenordner](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner)

<a name="hardware"></a>

## Der eingesteckte Schlüssel wird nicht gefunden

Prüfe zuerst, welches Verfahren du ausgewählt hast. **FIDO2** und **OpenPGP** sind getrennte Funktionen. Stecke den Schlüssel direkt ein und wähle in VapiCore **Geräte prüfen** beim OpenPGP-Verfahren oder die FIDO2-Abfrage beim FIDO2-Verfahren.

Bei OpenPGP unter Linux zeigt `gpg --card-status` im Terminal, ob GnuPG die Karte erreicht. Meldet die Shell, dass `gpg` fehlt, installiere GnuPG mit der Softwareverwaltung deiner Distribution. Liefert die Datenbank den öffentlichen Schlüssel mit, stecke die Karte ein und klicke beim Entsperren auf **Schlüssel prüfen**. Fehlt das Zertifikat auf diesem Computer, zeigt VapiCore den Fingerabdruck an. Bestätige den Import in deinen lokalen GnuPG-Schlüsselbund. Ohne mitgenommenes Zertifikat wähle **Öffentliche Schlüsseldatei auswählen** und öffne die öffentliche Datei deiner Karte. Beende und öffne das Flatpak vollständig, falls der GnuPG-Agent erst nach der App gestartet ist. [Hardwarekey und Schlüsseldatei](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz#factor)

<a name="update-limit"></a>

## Nur eine Updatequelle funktioniert

Du kannst über GitHub nach Updates suchen, aber GitLab meldet **HTTP 429**? GitLab begrenzt vorübergehend die Zahl der Anfragen. Das kann alle Geräte mit derselben öffentlichen IP-Adresse betreffen. Wähle unter [Updatequelle](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Netzwerk-ATF-App-Updates#updates) **GitHub** oder warte bis zum angezeigten Zeitpunkt. Wenn du nur einen allgemeinen Serverfehler siehst, kann dieser auch andere Ursachen haben.

<a name="report"></a>

## Eine Fehlermeldung weitergeben

1. Notiere Betriebssystem, Paketart, den betroffenen Bildschirm, den genauen Meldungstext sowie den letzten Schritt vor dem Fehler. Schreibe kurz dazu, was du erwartet hast.
2. Wenn VapiCore aufgeht, öffne **Einstellungen → Debug → Bericht erstellen**. Lies den Bericht durch und wähle **Report kopieren** oder **Report speichern**. Bei einem Startfehler reicht zunächst der Meldungstext. [Diagnosebericht](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Debug-Diagnose#report)
3. Entferne persönliche Pfade aus Terminalausgaben. Behalte Datenbank, Schlüsseldateien, PIN und Wiederherstellungscodes bei dir. Wähle für deine Fehlermeldung eines der beiden Portale. [GitHub Issues](https://github.com/xXSunfaceXx/VapiCore/issues) · [GitLab Issues](https://gitlab.com/xXSunfaceXx/VapiCore/-/issues)

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)
