# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Rechner.png" width="28" height="28" alt=""> Rechner

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Zutaten & Mischen

Im Rechner entwickelst du eine Rezeptur, berechnest ihre Mengen und entscheidest beim Speichern, ob nur die Formel oder auch eine Herstellung erfasst wird.

<a name="start"></a>

## Eine Rezeptur berechnen

1. Trage die Zielmenge in ml und die gewünschte Nikotinstärke ein. Stelle das PG/VG-Ziel über die Prozentfelder der PG- und VG-Zeile ein.
2. Wähle die benötigten Basen aus deiner Zutatenliste. Füge mit Plus Aromazeilen hinzu, wähle jeweils ein Aroma und trage seinen Prozentanteil ein.
3. Prüfe die Summenzeile und mögliche Meldungen in der Fußleiste. Gib der Rezeptur einen Namen und ergänze nach Bedarf Sterne, Reifetage, Kategorien, Tags und Notizen.
4. Lass die Herstellungsoptionen ausgeschaltet, wenn du nur die Formel speichern möchtest. Aktiviere die passende Option zum Erfassen einer Herstellung und klicke dann auf die Diskette.

<a name="targets"></a>

## Zielmix & Trägerverhältnis

**Menge (ml)**

Die Zielmenge ist das gewünschte Gesamtvolumen des fertigen Liquids. Eine andere Menge skaliert die berechneten Zutatenmengen, ohne die Aromaprozentwerte zu ändern. Im Premixmodus bleibt sie die spätere fertige Liquidmenge.

**Nikotin (mg/ml)**

Trage die gewünschte Stärke des fertigen Liquids ein. Ist die gewählte Nikotinbasis zu schwach oder bringt sie für den Zielmix zu viel PG oder VG mit, markiert der Rechner sie rot und setzt für sie 0 ml an. Die Fußzeile hilft dir, eine passende Basis zu wählen. Bei „Nur aus Nikotin“ ist das Zielfeld gesperrt. Dann bestimmt die Mischung die Endstärke.

**Prozentfelder bei PG & VG**

Diese Felder bestimmen das Zielverhältnis des gesamten Liquids. Sie sind nicht die einzufüllenden Einzelmengen von reinem PG und VG. Der Rechner berücksichtigt bereits den Trägeranteil aus Aromen und Nikotinbasen und berechnet nur den fehlenden Rest.

<a name="recipe-data"></a>

## Name & Rezeptangaben

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/recipe-name.png" width="20" height="20" alt=""> **Rezeptname**

Zum Speichern ist ein Name erforderlich. Bei einer geöffneten Rezeptur bleibt derselbe Name die Bearbeitung dieses Eintrags. Ein neuer Name speichert eine neue Rezeptur. Zum bloßen Umbenennen nutze die entsprechende Listenaktion.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/search.png" width="20" height="20" alt=""> **Lupe im Rezeptnamen**

Die Lupe öffnet deine durchsuchbare Rezeptliste. Wähle eine Rezeptur, um sie im Rechner zu laden. Offene Änderungen müssen gegebenenfalls vor dem Ersetzen bestätigt werden. Prüfe nach dem Laden, ob alle benötigten Zutaten gewählt sind.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Bewertung**

Die Sterne bewerten die Rezeptur, nicht ihre einzelnen Aromen. Ganze und halbe Sterne sind möglich. Die Rezeptbewertung kann später auch die Auswertung in der Aromakarte filtern.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Reifetage**

Diese Angabe gehört zur Rezeptur und wird bei einer Herstellung für die Reifezeit verwendet. Das bloße Eintragen von Tagen erzeugt weder Liquid noch Bestandsverbrauch.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags & Aromakategorien**

Trenne Tags mit Kommas. Im Kategorienmenü kannst du mehrere Kategorien auswählen. Diese Zuordnungen gehören zur Rezeptur und werden nicht automatisch auf ihre Zutaten übertragen.

<a name="ingredient-rows"></a>

## Zutaten wählen & Anteile bearbeiten

**Zutatenfeld**

Klicke auf das Feld einer Zeile. Suche nach der Zutat und nutze bei Bedarf Typ- und Herstellerfilter. Die Liste enthält deine eigenen Zutaten. Der ausgewählte Eintrag zeigt Hersteller, Namen und verfügbaren Bestand. Bei Nikotinbasen steht zusätzlich die Stärke der Basis in mg/ml dabei.

**Typ**

Der Typ folgt der gewählten Zutat. Feste Basenzeilen erwarten den passenden Typ. In einer zusätzlich angelegten Zeile kannst du eine erlaubte Zutat auswählen, beispielsweise ein Aroma oder eine weitere Basis.

**% bei einer hinzugefügten Zutat**

Trage den Anteil dieser Zutat am Zielmix ein. 2 % bei 100 ml entsprechen 2 ml. Eine geleerte Prozentangabe wird zu 0. Das Ändern eines Rezeptanteils verändert keine eigenen Single-, Empfehlungs- oder Max-Werte der Zutat. Der Rechner markiert fehlende Zutaten und lässt sie in der Vorschau aus. Die Summen für Menge, Gewicht und Anteile beziehen sich auf die übrigen Zutaten. Fehlt die Nikotinbasis, zeigt die Summe die ohne sie erreichte Nikotinstärke. Prüfe die Werte nach deiner Auswahl erneut.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Plus & X**

Plus ergänzt eine neue Zeile. Das kleine X entfernt nur diese Zeile aus dem Entwurf, nicht die Zutat aus deiner Zutatenliste. Die festen Grundzeilen bleiben abhängig vom gewählten Mischmodus bestehen.

<a name="columns"></a>

## Die berechneten Spalten lesen

**Arom.**

Diese Spalte zeigt den Aromabeitrag einer Zeile zum gesamten Zielmix. PG, VG, VPG und Nikotinbasis enthalten in diesem Rechenmodell keinen Aromaanteil und werden dort mit einem Platzhalter angezeigt.

**mg/ml**

Der Zeilenwert beschreibt den Beitrag zur Nikotinstärke des Zielmixes. Er ist nicht die Flaschenstärke der gewählten Basis. Die Summe zeigt die erreichte Stärke.

**PG % & VG %**

Die berechneten Spalten zeigen den jeweiligen Beitrag jeder Zutat zum gesamten PG/VG-Verhältnis. Dadurch erkennst du auch den PG- oder VG-Anteil, den ein Aroma oder eine Nikotinbasis bereits mitbringt.

**ml & g oder mg**

ml ist die berechnete Teilmenge. Das Gewicht entsteht aus dieser Menge und der Dichte der gewählten Zutat. Die globale Einheit g oder mg sowie die Anzeige-Rundung wählst du unter Standardwerte.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Summe & Kosten**

Die Summenzeile fasst Volumen, Gewicht, Aroma, Nikotin und Trägeranteile zusammen. Die Kosten verwenden die gespeicherten Zutatenpreise. Ein vorangestelltes ≥ bedeutet, dass nur bekannte Kosten enthalten sind. Ohne ausreichende Preisangaben kann kein Preis angezeigt werden.

<a name="special-modes"></a>

## Besondere Mischmodi

Nur aus Nikotin und Nur mit VPG Base schließen sich gegenseitig aus. Beide stehen im Premixmodus nicht zur Verfügung. Bereits eingetragene widersprüchliche Zusatzzeilen musst du prüfen und gegebenenfalls entfernen, bevor du speichern kannst.

**Nur aus Nikotin**

Dieser Modus verwendet Aromen und Nikotinbasis ohne zusätzliches reines PG, VG oder VPG. Die Basis füllt die verbleibende Zielmenge. Nikotinstärke und Trägerverhältnis ergeben sich daraus. Der VPG-Modus ist währenddessen gesperrt.

**Nur mit VPG Base**

Die gewählte VPG-Basis ergänzt die restliche Zielmenge. Das tatsächliche PG/VG-Verhältnis ergibt sich aus allen Zutaten. Beim Ausschalten wird die spezielle VPG-Auswahl entfernt. Eine bewusst als zusätzliche normale Zeile gewählte VPG-Zutat bleibt davon getrennt.

<a name="premix"></a>

## Premix berechnen

Eine Premixrezeptur und hergestellter Premixbestand sind unterschiedliche Dinge. Premix herstellen bucht Konzentratbestand. Ein Premix startet keine eigene Liquidreifezeit. Fertiges Liquid entsteht erst beim anschließenden Mischen aus dem Premix.

**Premixmodus**

Im Premixmodus berechnet die App das Konzentrat für die angegebene spätere Liquidmenge. Es wird nicht mit PG und VG auf das fertige Volumen aufgefüllt. Bei 100 ml Zielmenge und insgesamt 10 % Aroma ergeben die Aromen deshalb 10 ml Konzentrat.

**Nikotin erlauben**

Ohne Nikotin besteht der Premix nur aus Aromen. Das Nikotinfeld im Zielmix ist dann ausgegraut. Schalte „Nikotin erlauben“ ein, um die Zielstärke einzugeben und eine Nikotinbasis auszuwählen. Beim späteren Mischen aus Premixbestand berücksichtigt der Rechner die Zusammensetzung der hergestellten Charge.

<a name="production"></a>

## Speichern, herstellen & Bestand verwenden

Bei aktiver Gebindeverwaltung werden benötigte Zutatenmengen aus den nicht leeren Gebinden in ihrer gespeicherten Reihenfolge entnommen. Eine neue Herstellung erhält ein neues Ausgabegebinde. Reicht der Bestand nicht, musst du die Mengen oder den Bestand vor der Herstellung korrigieren.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Rezept speichern**

Die Diskette speichert die aktuelle Rezeptur. Wenn eine Herstellungsoption aktiv ist, gehört die entsprechende Herstellung zum selben Speichervorgang. Prüfe die Schalter deshalb vor jedem Speichern.

**Liquid herstellen & Premix herstellen**

Aktiviere im Premixmodus „Premix herstellen“, bevor du speicherst. Die verwendeten Zutaten werden abgezogen und der Konzentratbestand wird gebucht. Im Rezeptmodus kannst du die Formel auch ohne Herstellung speichern.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Reifezeit starten**

Bei ausgeschalteter Bestandsautomatik kannst du im Rechner ein Liquid mit Reifezeit erfassen, ohne Zutaten abzubuchen. Der angezeigte Preis dient dann nur als Vorschau. Wenn du das Liquid aus der Rezeptliste neu mischst, speichert VapiCore die bekannten Kosten der gewählten Zutaten auch ohne Bestandsabzug. Im Premixmodus ist dieser Schalter gesperrt.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Mix von Bestand**

Ohne Bestandsautomatik bietet dieser Schalter den ausdrücklichen Bestandsverbrauch. Auch dann prüft die App die verfügbaren Mengen und zieht die verwendeten Zutaten ab. Es handelt sich nicht um eine bloße Kennzeichnung.

<a name="output-location"></a>

## Lagerplatz vorbereiten

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Behälter**

Bei aktiver Rezeptgebindeverwaltung kannst du den Lagerbehälter schon vor der Herstellung wählen. In der Liste stehen Kürzel und Name. Nach der Auswahl zeigt das Feld neben dem Rezeptnamen die Behälterfarbe und das Kürzel.

**Position**

Nach der Behälterwahl kannst du eine kurze Positionsangabe ergänzen. Behälter und Position gehören zur späteren Ausgabe. Reines Rezept-Speichern übernimmt sie nicht in die Formel und erzeugt dadurch kein Gebinde.

<a name="notes"></a>

## Rezeptnotiz & Formatierung

Die Vorschau zeigt die unterstützte Textformatierung. Eingebettete Programme, externe Bilder und aktive Webinhalte werden nicht ausgeführt oder nachgeladen. Eine vollständige Webseite ist deshalb keine geeignete Rezeptnotiz.

**Rezeptnotiz**

Klicke an eine beliebige freie Stelle im Notizfeld und beginne zu schreiben. Du kannst auch Text einfügen und bearbeiten. Die Notiz wird mit der Rezeptur gespeichert.

**Formatierungsbutton**

Der kleine Button oben rechts im Notizfeld öffnet oder schließt die Werkzeugleiste. Markiere Text, bevor du dessen Format oder Schreibweise änderst. Die Leiste liegt über dem Notizfeld und verschiebt den Text nicht.

**Fett, Kursiv & Unterstrichen**

Diese Buttons formatieren die aktuelle Textauswahl. Mehrere Formatierungen können kombiniert werden. Bei einer normalen Texteingabe kannst du die letzte Bearbeitung mit dem üblichen Rückgängig-Tastenkürzel zurücknehmen.

**Klein, Normal, Groß & Schreibweise**

Die drei Größen verändern die Schriftgröße der Auswahl. Die gesonderten Buttons für Großbuchstaben und Kleinbuchstaben verändern dagegen die Buchstaben selbst. Normal setzt die Schriftgröße zurück, ohne den Text zu löschen.

**Liste & Formatierung entfernen**

Liste ordnet den betreffenden Text als Aufzählung. Formatierung entfernen entfernt Zeichenformatierungen der Auswahl. Der Text bleibt erhalten.

**HTML-Editor**

HTML öffnet die rechte Seitenleiste mit dem HTML-Code oben und einer gleich großen Vorschau darunter. Änderungen am Code erscheinen direkt in der Vorschau und gehören sofort zum aktuellen Notizentwurf. Das Schließen der Seitenleiste verwirft sie nicht. Speichere anschließend die Rezeptur, um sie dauerhaft zu behalten.

<a name="rounding"></a>

## g, mg & gerundete Anzeige

Unter Einstellungen, Standardwerte, Berechnungsgenauigkeit wählst du g oder mg sowie Exakte Kalkulation, Aufrunden oder Abrunden. Exakte Kalkulation zeigt Gewichte mit höchstens drei Nachkommastellen in g beziehungsweise als ganze mg. Milliliter erscheinen mit bis zu zwei Nachkommastellen.

Auf- und Abrunden verwendet Schritte von 0,1 g beziehungsweise 100 mg sowie 0,1 ml. Beispiel: 43,888 g erscheint aufgerundet als 43,90 g und abgerundet als 43,80 g. In mg sind das 43.900 mg und 43.800 mg.

Die Rundung verändert nur die Anzeige. Berechnung, gespeicherte Herstellung und Bestandsabzug verwenden weiterhin die berechneten Mengen. Auch die Summe wird aus den ungerundeten Werten gebildet. Wer gerundete Mengen dosiert, kann dadurch kleine Abweichungen zum gebuchten Bestand erhalten.

<a name="reset-validation"></a>

## Zurücksetzen & unvollständige Eingaben

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Liste zurücksetzen**

Der Resetbutton beginnt nach Bestätigung mit einer leeren Rezeptur und deinen aktuellen Standardwerten. Er löscht keine gespeicherten Rezepte oder Zutaten.

**Fehlender Rezeptname**

Wenn du ohne Namen speicherst, wird das Feld markiert. Beim Weiterarbeiten in einem anderen Feld verschwindet diese vorübergehende Markierung. Vor dem erfolgreichen Speichern musst du trotzdem einen Namen eintragen.

**Nicht erreichbarer Zielmix oder fehlende Zutat**

Prüfe Zielstärke, Trägerverhältnis, Prozentsumme und die ausdrücklich ausgewählten Zutaten. Ein angezeigter Prozentwert ersetzt keine Zutatenwahl. Wenn sich eine verwendete Zutat inzwischen geändert hat, lade die Daten neu und prüfe die Berechnung vor einer Herstellung.

## Passende Kapitel

- [Zutaten verwalten](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Zutaten-verwalten)
- [Basenrechner](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Basenrechner)
- [Oberfläche & Tabellen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Oberflache-Tabellen)
- [Grundlagen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Grundlagen)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador)
