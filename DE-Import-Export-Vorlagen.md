# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="28" height="28" alt=""> Import, Export & Vorlagen

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Daten & Hilfe

Übertrage unterstützte Aromalisten und Rezeptformeln oder nutze eine eigene CSV nach dem Vorlagenschema. Prüfe immer die Vorschau, bevor du Daten übernimmst.

<a name="sources"></a>

## Die passende Importquelle

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="20" height="20" alt=""> **Importieren**

Öffne die Importtaste bei Zutaten oder Rezepten. Im Drawer wählst du eine Quelle. Ein Import legt gespeicherte Daten an, er stellt noch kein Liquid her.

**Datei / Vorlage & Datei auswählen**

Für ATF-Aromalisten und ATF-Rezepte in JSON/CSV, unterstützte ELR-/VCC-Dateien, VapiCore-Rezeptdateien und ausgefüllte CSV-Vorlagen. Das Format wird erkannt. Falls mehrere Formate passen, wählst du das richtige aus.

**Ordner mit Rezeptdateien**

Wähle einen Ordner mit unterstützten Rezeptdateien für einen Sammelimport. Prüfe die Zusammenfassung und starte die Übernahme. Die Fußleiste zeigt den Fortschritt. Der Sammelimport ersetzt nicht den Einzelimport einer eigenen CSV-Vorlage.

**ATF-Rezeptlinks**

Füge einen öffentlichen ATF-Rezeptlink pro nummerierter Zeile ein. Lange Links kannst du durch seitliches Scrollen vollständig lesen. Klicke anschließend auf Importieren. Dafür muss Internet erlaubt sein. Danach prüfst du die Aromen und entscheidest über Zutatenliste und Kaufliste.

**ELR-Text & Einfügen**

Füge den von ELR angebotenen Rezepttext ein, zum Beispiel Markdown, BBCode, HTML oder Text. Einfügen liest deine Zwischenablage nach dem Klick. Lade die Vorschau und prüfe die erkannten Aromen und Prozente.

**QR-Bild**

Wähle die gespeicherte QR-Karte unter Importieren → QR-Bild. Eine Zutatenkarte öffnet die Zutatenvorschau, eine Rezeptkarte die Rezeptvorschau. Prüfe die Angaben und klicke auf Übernehmen.

<a name="preview"></a>

## Vorschau verstehen & übernehmen

**Gelesen, Neu, Bereits vorhanden, Duplikate & Ungültig**

Diese Zahlen unterscheiden erkannte Datensätze von tatsächlich neuen Einträgen. Bereits eigene Zutaten werden nicht erneut angelegt oder ihr Bestand nochmals addiert. Ein Tabellenfilter kann vorhandene Einträge trotzdem ausblenden.

**Rezeptnamen & gleichnamige Rezepte**

Sind Name, Aromen und Prozente gleich, wird das Rezept übersprungen. Deine Notiz und Reifezeit bleiben erhalten. Hat eine andere Rezeptur denselben Namen, ändere ihren Namen in der markierten Zeile oder wähle die Zeile ab. Beim Ordnerimport werden solche Varianten automatisch umbenannt.

**Fehlende Aromen auswählen**

Die Liste zeigt die Aromen der ausgewählten Rezepte, die in deiner Zutatenliste fehlen. Auch bei 0 ml gilt ein Aroma in der Zutatenliste als vorhanden. Es bleibt im importierten Rezept enthalten.

**In Zutatenliste importieren & auf Kaufliste setzen**

„Auswahl in Zutatenliste übernehmen“ ist bei neuen Rezeptimporten eingeschaltet. Die markierten fehlenden Aromen werden mit dem Rezept gespeichert. Schalte die Option aus, wenn du nur das Rezept möchtest. Den Schalter für die Kaufliste kannst du unabhängig davon setzen.

**Bestand ausschließen**

Wenn ein Anbieterimport wegen aktiver Gebindeverwaltung eine Bestandsbestätigung verlangt, kannst du die Aromadaten ohne fremde Bestandsmengen übernehmen. Die eigene CSV-Vorlage bietet dafür den gesonderten Anfangsgebindeweg.

**Übernehmen, Abbrechen & Wiederholen**

Übernehmen speichert die geprüfte Auswahl. Eine Vorschau allein ändert nichts. Bei einem abgebrochenen Sammelimport bleiben bereits bestätigte Dateien übernommen. Lies die Abschlussmeldung und prüfe die übrigen Dateien vor einer Wiederholung.

<a name="templates"></a>

## Eigene Tabellen vorbereiten

Speichere das gewünschte Tabellenblatt als CSV mit UTF-8. Wähle im Tabellenprogramm das richtige Trennzeichen, nicht Leerzeichen. Eine Überschrift wie Preis/ml darf nicht über mehrere Zellen verteilt werden. ODS, XLSX, beliebige Textlisten und automatisch berechnete Tabellenblöcke werden nicht direkt als Vorlage eingelesen.

1. Fülle je Zutat eine Zeile. Hersteller und Aromaname sind Pflicht. Lass unbekannte optionale Werte leer und entferne Summen- oder Überschriftszeilen innerhalb der Daten.
2. Speichere als CSV. Öffne Zutaten oder Rezepte, dann Importieren, Datei / Vorlage und Datei auswählen.
3. Prüfe Eintragszahlen, nicht übernommene Spalten, Behälter und gegebenenfalls Anfangsgebinde. Korrigiere die Datei bei Fehlern und bestätige erst danach mit Übernehmen.

**Vorlage & Vorlagensprache**

Öffne Importvorlagen unter Einstellungen. Wähle Zutatenliste oder Rezepte und die gewünschte Sprache. Die Erklärung zeigt genau die Überschriften der heruntergeladenen CSV. Alle vier Vorlagensprachen funktionieren unabhängig von der Appsprache.

**CSV-Vorlage herunterladen & Erklärung**

Lade die leere Kopfzeile herunter und fülle sie, oder benenne vorhandene Spalten exakt nach der Erklärung um. Jede Überschrift gehört in eine eigene Zelle. Öffne Erklärung für den vollständigen Importweg.

<a name="ingredient-columns"></a>

## Alle Spalten der Zutatenvorlage

Single%, Empfehlung% und Max% sind deine eigenen Dosierungen. Benenne eine allgemeine Prozent-Spalte nur dann so um, wenn sie wirklich diese Bedeutung hat. Dichte, Aromakategorien und ATF-Statistiken gehören nicht zu den aktuellen Vorlagenspalten.

**Hersteller**

Herstellerkürzel oder vollständiger Herstellername.

**Aromaname**

Name des Aromas oder der Base. Verwende für ATF-Treffer den offiziellen Aromanamen.

**Typ**

Aroma, PG, VG, VPG oder Nikotin. Leer bedeutet Aroma.

**Bestand/ml**

Dein gesamter vorhandener Bestand in ml, zum Beispiel 10 oder 10 ml. Leer lassen, wenn unbekannt.

**Behälter**

Behältername, höchstens 24 Zeichen. Zuordnung und neue Behälter werden vor der Übernahme angezeigt.

**Position**

Position im Behälter, bis zu 6 Buchstaben, Ziffern oder Bindestriche. Ohne Position wird nur der Behälter zugeordnet.

**Bestandsalarm/ml**

Bestand in ml, ab dem die App einen niedrigen Bestand markiert.

**Notiz**

Deine persönliche Notiz zur Zutat.

**Single%**

Deine Dosierung in %, wenn du dieses Aroma allein verwendest.

**Max%**

Deine persönliche Höchstdosierung dieses Aromas in %.

**Empfehlung%**

Deine empfohlene Dosierung dieses Aromas in Mischungen, in %.

**Sterne**

Deine Bewertung von 0 bis 5. Halbe Sterne sind möglich, zum Beispiel 4,5.

**Reifetage**

Deine Reifezeit in ganzen Tagen, zum Beispiel 7.

**Preis/ml**

Preis für 1 ml. Beispiel: 3,50 für 10 ml ergibt 0,35. Ohne Währungssymbol eintragen.

**Kaufdatum**

Kaufdatum als TT.MM.JJJJ, zum Beispiel 23.11.2026.

**Händler**

Name des Händlers, bei dem du die Zutat gekauft hast.

**Shop-URL**

Webadresse der Produktseite beim Händler.

**Tags**

Tags mit Komma trennen.

**PG**

PG-Anteil der Zutat in %. Bei VPG und Nikotin mindestens PG oder VG angeben.

**VG**

VG-Anteil der Zutat in %. PG und VG ergeben zusammen 100. Ein fehlender Anteil wird ergänzt.

**Nikotin**

Nikotinstärke in mg/ml, zum Beispiel 20. Nur bei Typ Nikotin ausfüllen.

<a name="template-storage"></a>

## Lager & ATF-Zuordnung beim Import

**Behälterzuordnung in der Vorschau**

Vorhandene eindeutige Behälternamen werden zugeordnet. Unbekannte Namen erscheinen als Neu anlegen und entstehen erst mit Übernehmen. Prüfe Tippfehler. Position benötigt einen Behälter, ein Behälter darf ohne Position bleiben.

**Anfangsgebinde**

Bei aktiver Zutatengebindeverwaltung erzeugt positiver Vorlagenbestand genau ein Gebinde je neuer Zutat mit dieser Gesamtmenge und dem Lagerort. Das ist keine Aufteilung in reale Flaschengrößen. Ohne positiven Bestand darf dabei kein Lagerort angegeben werden.

**Eindeutige ATF-Treffer**

Herstellerkürzel und korrekter ATF-Aromaname ermöglichen den Abgleich. Ein eindeutiger Treffer ergänzt die ATF-Verknüpfung. Ohne Treffer bleibt die Zutat mit deinem Hersteller erhalten. Ähnliche Schreibweisen werden nicht einfach als identisches Aroma angenommen.

<a name="recipe-template"></a>

## Rezeptvorlage ausfüllen

Eine Zeile beschreibt ein Aroma des Rezepts. Rezeptname und gemeinsame Angaben stehen am Anfang der Rezeptgruppe. Die optionale Rezeptkennung trennt verschiedene Rezepte mit gleichem Namen. Aromaanteile beziehen sich auf das fertige Liquid und werden nicht auf 100 % Aroma umgerechnet. Lass berechnete Gramm, Milliliter, PG, VG und Nikotin aus dieser Rezeptvorlage heraus.

**Rezeptname**

Name des Rezepts.

**Hersteller**

Herstellerkürzel oder vollständiger Herstellername.

**Aromaname**

Name des Aromas. Verwende für ATF-Treffer den offiziellen Aromanamen.

**Anteil**

Aromaanteil am fertigen Liquid in Prozent.

**Reifetage**

Deine Reifezeit in ganzen Tagen, zum Beispiel 7.

**Notiz**

Deine Notiz zum Rezept. Gemeinsame Rezeptangaben können in der ersten Zeile der Rezeptgruppe stehen.

**Rezeptkennung**

Für mehrere Rezepte mit gleichem Namen. Gleiche Kennung für alle Zeilen eines Rezepts.

<a name="export"></a>

## Aromalisten & Rezepte exportieren

Exportieren veröffentlicht nichts auf ATF und meldet dich dort nicht an. Für eine vollständige Sicherung einschließlich eigener Zutaten, Preise, Lager, Bestände und Einstellungen verwende ein Datenbankbackup. Premixe und fertige Liquids sind keine austauschbaren Rezeptformeln.

Für „QR in Zwischenablage“ öffne das Kontextmenü einer einzelnen ausgewählten oder einer unmarkierten Zeile. Hast du mehrere Zeilen markiert, hebe die Mehrfachauswahl auf, um eine davon direkt zu kopieren. Beim Einfügen als Datei trägt die Karte denselben Namen wie beim PNG-Export.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/export.png" width="20" height="20" alt=""> **Alle oder Auswahl**

Für ATF-Dateien kannst du alle Einträge oder die markierten Zeilen exportieren.

**ATF JSON, CSV oder JSON + CSV**

Wähle das gewünschte Austauschformat. JSON + CSV schreibt beide Dateien. Bei ATF-Aromalisten können nur passend zugeordnete Aromen übertragen werden. Beachte die Meldung über ausgelassene Einträge.

**Bestand, Kosten & Notizen beim Aromalistenexport**

Diese drei optionalen Angaben sind anfangs ausgeschaltet. Aktiviere nur die persönlichen Daten, die du weitergeben möchtest. Der Aromalistenexport ist kein vollständiges Datenbankbackup.

**VapiCore JSON für ein Rezept**

Teilt die Aromarezeptur mit ihren Rezeptangaben und Notizen. Persönliche Zielmenge, Nikotinstärke, PG/VG-Ziel, Bestände und Gebinde werden nicht als Herstellungsauftrag mitgegeben.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **QR erzeugen, kopieren & speichern**

Wähle im Exportdialog das QR-Format und markiere genau eine Rezeptzeile. Zum direkten Teilen wählst du im Kontextmenü des Rezepts „QR in Zwischenablage“. Danach kannst du die Karte als Bild einfügen. Unter dem Code stehen der Rezeptname und die nummerierten Aromen mit Hersteller und Prozentwert. Unter der Liste steht der Gesamtanteil aller Aromen. Klicke zum Kopieren auf die Karte. Ein grünes Häkchen mit „Kopiert“ erscheint beim Klickpunkt. Du kannst die Karte auch als PNG speichern und teilen. Rezeptnotizen entfallen beim QR-Export. Ist das Rezept für einen einzelnen Code zu groß, verwende den Dateiexport.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **Eine Zutat als QR-Bild teilen**

Mit „QR in Zwischenablage“ im Kontextmenü kopierst du die Karte der Zutat. Sie enthält Name, Hersteller, Typ und Zusammensetzung. Möchtest du auch den Bestand oder die ATF-URL teilen, öffne Export, wähle das QR-Format und aktiviere die gewünschten Schalter. In der Vorschau kannst du das Bild kopieren oder als PNG speichern.

## Passende Kapitel

- [Rezepte](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rezepte)
- [Kaufliste & Einkäufe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Kaufliste-Einkaufe)
- [Lagermanager](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Lagermanager)
- [Gebinde & Verbrauchsreihenfolge](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Gebinde-Verbrauchsreihenfolge)
- [ATF-Katalog & Aromastatistik](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-ATF-Katalog-Aromastatistik)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Import-Export-Vorlagen) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Import-export-templates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Import-export-modeles) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Importacion-exportacion-plantillas)
