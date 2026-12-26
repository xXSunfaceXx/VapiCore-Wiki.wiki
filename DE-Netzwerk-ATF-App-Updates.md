# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="28" height="28" alt=""> Netzwerk, ATF & App-Updates

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Anpassen

Lokale Daten bleiben offline nutzbar. Aktiviere den Internetzugriff für ATF-Abrufe, externe Links und die Updatesuche.

<a name="permission"></a>

## Internet erlauben

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="20" height="20" alt=""> **Internetverbindungen erlauben & Fußleistenbutton**

Der Schalter und das Internetsymbol rechts in der Fußleiste steuern dieselbe Freigabe. Die Freigabe betrifft VapiCore, nicht die Internetverbindung deines gesamten Computers. Offline kannst du mit gespeicherten Rezepten, Zutaten und Statistiken weiterarbeiten.

<a name="atf"></a>

## ATF-Katalog aktualisieren

Katalogeinträge und Datumsangaben zeigen deinen lokalen Stand. Katalog und Statistiken können zu unterschiedlichen Zeitpunkten aktualisiert worden sein. Ohne eigene Aktualisierung ist der mitgelieferte Stand verfügbar. Das Datum der Statistikaktualisierung ändert sich nur, wenn VapiCore mindestens eine Statistik übernimmt und den Statistiklauf vollständig abschließt.

Um die ATF-Daten eines Aromas neu zu laden, öffne im Kontextmenü der Zutat die Zutatenstatistik. Klicke im Reiter „ATF-Kurven“ auf „Statistik auffrischen“. Dafür brauchst du eine ATF-Zuordnung und Internetfreigabe. Nicht jeder ATF-Eintrag enthält auswertbare Statistikdaten.

**Aromen & Hersteller**

Aktualisiert den öffentlichen Katalog und ergänzt neue Aromen und Hersteller. Dadurch wird kein neues Aroma automatisch als persönlicher Bestand angelegt. Du kannst es anschließend aus dem Katalog auswählen.

**Statistiken: eigene Zutaten**

Lädt ATF-Statistiken für zugeordnete Aromen deiner Zutatenliste. Das spart gegenüber dem gesamten Katalog Abrufe. Aromen ohne eindeutige ATF-Zuordnung werden als solche gemeldet.

**Statistiken: gesamter Katalog**

Lädt Statistiken für alle Aromen des lokalen Katalogs. Diese Wahl ersetzt eigene Zutaten als Statistikumfang. Sie kann etwa 20 bis 30 Minuten dauern, weil die Abfragen begrenzt werden. Bereits gespeicherte Statistiken lassen sich offline ansehen.

**Aktualisieren & Abbrechen**

Wähle mindestens einen Umfang und klicke auf Aktualisieren. Alle Schalter starten ohne Auswahl. Katalog und ein Statistikumfang können gemeinsam aktualisiert werden. Die Fußleiste zeigt Fortschritt und Ergebnis. Abbrechen beendet den laufenden Abruf, bereits übernommene Einträge bleiben erhalten.

<a name="updates"></a>

## VapiCore aktualisieren

Der verfügbare Updateweg hängt von der installierten Ausgabe ab. Ist kein Aktualisierungsdienst verfügbar, kann diese Ansicht keine Installation starten. Bei einem Fehler prüfe die Meldung und lade zuerst den Status neu, statt einen unklaren Installationsvorgang erneut auszulösen.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="20" height="20" alt=""> **Nach Updates suchen**

Wähle Aus, täglich, wöchentlich oder monatlich für die regelmäßige Prüfung. Jetzt nach Updates suchen startet eine einzelne Prüfung. Dafür müssen Internetfreigabe und ein Aktualisierungsdienst für diese Ausgabe verfügbar sein.

**Updatequelle**

„Automatisch“ prüft zuerst GitHub. Ist GitHub vorübergehend nicht erreichbar, versucht VapiCore den eingerichteten GitLab-Spiegel. Wählst du einen Anbieter direkt, sucht die App nur dort. Meldet ein Anbieter zu viele Anfragen, kann das auch an anderen Geräten mit derselben öffentlichen IP-Adresse liegen. Wähle die andere Quelle oder prüfe später erneut. Zeigt die Fußleiste eine Wartezeit an, gilt sie für den betroffenen Anbieter.

**Updatehinweis, Herunterladen & Installieren**

Öffne den Updatehinweis in der Fußleiste. Beim Herunterladen bleiben deine Eingaben erhalten. Wenn „Neustarten und installieren“ angeboten wird, speichere vorher, was du behalten möchtest. Beim Neustart gehen ungespeicherte Eingaben in allen Fenstern verloren.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Flatpak mit Aktualisierungsdienst**

Klicke in der Fußleiste auf die Glocke und wähle „Im Browser herunterladen“. VapiCore prüft dabei nur die Updateinformationen. Speichere nach dem Download deine Arbeit und beende VapiCore. Öffne die heruntergeladene .flatpak-Datei und bestätige das Update im Installationsprogramm.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Linux-Archiv (.tar.gz)**

Klicke in der Fußleiste auf die Glocke und wähle „Archiv speichern unter …“. Nach dem Download prüft VapiCore das Archiv. Wähle im Fenster „Speichern unter“ einen Ordner und bestätige den Dateinamen. Speichere deine Arbeit und beende VapiCore. Entpacke die .tar.gz-Datei in einen neuen Ordner und starte dort VapiCore. Falls du einen Menüeintrag verwendest, schreibe ihn aus der neuen Kopie neu. Bewahre deinen Datenbankordner auf.

**Abbrechen**

Während VapiCore ein Update sucht, herunterlädt oder prüft, kannst du in den Einstellungen oder in der Fußleiste auf „Abbrechen“ klicken. Einen Flatpak-Download brichst du direkt im Browser ab. Mit „Abbrechen“ kannst du eine laufende Installation nicht stoppen.

## Passende Kapitel

- [Bestand, Statistik & Aromakarte](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Bestand-Statistik-Aromakarte)
- [Hersteller verwalten](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Hersteller-verwalten)
- [Debug & Diagnose](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Debug-Diagnose)
- [Sicherungen & Wiederherstellung](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Netzwerk-ATF-App-Updates) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Network-ATF-app-updates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reseau-ATF-mises-a-jour) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Red-ATF-actualizaciones)
