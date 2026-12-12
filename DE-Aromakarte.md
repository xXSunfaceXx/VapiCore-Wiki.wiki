# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Aromakarte.png" width="28" height="28" alt=""> Aromakarte

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Auswerten

Untersuche, welche Aromen in deinen gespeicherten Rezepten gemeinsam vorkommen. Die Karte bewertet Rezeptzusammenhänge, nicht eingekaufte Mengen oder ATF-Rezepte, die noch nicht importiert wurden.

<a name="start"></a>

## Eine Ansicht laden

**Aromakarte aktivieren**

Die Funktion ist anfangs ausgeschaltet. Aktiviere sie bei der Einrichtung oder später in Bestand & Statistik. Danach erscheint ihre eigene Seite im Hauptmenü.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-aroma-map.png" width="20" height="20" alt=""> **Aroma suchen & In Aromakarte öffnen**

Wähle ein Aroma über Suche, Typ und Hersteller. Alternativ öffnet die Kontextaktion einer Zutat direkt ihre Karte. Angezeigt werden das Aroma und passende Partner aus seinen Rezepten. Unverbundene Aromen bleiben ausgeblendet.

**Alle**

Wertet alle passenden gespeicherten Rezepte mit den aktuellen Filtern aus. Das lädt keine neuen Rezepte von ATF. Bei einer sehr großen grafischen Ansicht erscheint vorher eine Bestätigung in der Fußleiste.

**Rezeptzähler & Aromenzähler**

Oben steht, wie viele Rezepte und Aromen die aktuelle Auswahl umfasst. Filter und Fokus können die Zahlen verringern. Die Anzahl auf einer Tabellenseite ist nicht die Gesamtzahl der ausgewerteten Aromen.

<a name="filters"></a>

## Gemeinsame Rezepte gezielt filtern

**Rezepte ab**

Mindestzahl gemeinsamer Rezepte pro Aromapaar. Bei einem gewählten Aroma und Wert 4 bleiben Partner mit mindestens vier gemeinsamen Rezepten. 0 zeigt alle. Mehrstellige Werte werden erst beim Verlassen des Feldes oder mit Enter angewendet.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Rezeptbewertung**

Wähle eine Mindestbewertung. Drei Sterne berücksichtigt Rezepte ab drei Sternen. Ohne Einschränkung zählen auch unbewertete Rezepte. Die Bewertung einzelner Aromen wird dadurch nicht gefiltert.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags**

Sucht in den Tags der Rezepte. Mehrere gewählte Tags erlauben Treffer mit einem dieser Tags. Bewertung, Kategorien und weitere Filter gelten gleichzeitig.

**Basen**

Im Dropdown aktivierst du PG, VG, VPG und Nikotin getrennt. Anfangs sind sie ausgeschaltet. Aktivierte Typen beziehen passende Basiszutaten aus den ausgewerteten Rezepten in die Ansicht ein.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Kategorie & Rezeptkategorie**

Kategorie öffnet den Kategoriefilter im Drawer. Die Rezeptkategorien wählen aus, welche Rezepte ausgewertet werden. Mehrere gewählte Kategorien innerhalb dieser Liste sind Alternativen.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Aromakategorie**

Die zweite Liste im Kategoriefilter begrenzt die sichtbaren Aromen nach deren eigenen Kategorien. Rezeptkategorie und Aromakategorie sind verschieden und können zusammen wirken. Leere Auswahl bedeutet keine Kategorieeinschränkung.

**Partner anderer Kategorien**

Steht unter den Aromakategorien und ist nur mit gewählter Aromakategorie nutzbar. Zeigt auch direkt verbundene Aromen anderer Kategorien. Die übrigen Rezeptfilter bleiben bestehen.

<a name="combine"></a>

## Mehrere Aromen gemeinsam untersuchen

Bei einer Kombination bezieht sich Rezepte ab auf gemeinsame Rezepte mit der gesamten Auswahl. Beispiel: A und B gewählt, Rezepte ab 3. Ein Partner C wird gezeigt, wenn mindestens drei passende Rezepte A, B und C enthalten. Es reicht nicht, dass A mit C und B mit C getrennt vorkommen.

**Kombination & Suche**

Öffnet die Aromaauswahl im Drawer. Suche nach Aromaname oder Hersteller und schalte die gewünschten Aromen hinzu. Die sichtbare Anzahl nennt die Größe deiner Auswahl.

**Anzeigen & Aus Auswahl entfernen**

Anzeigen berücksichtigt nur Rezepte, in denen alle gewählten Aromen zusammen vorkommen. Entferne ein Aroma, um die Bedingung zu lockern. Ausgewählte Aromen stehen im Zentrum, weitere gemeinsame Partner darum herum.

<a name="exclude"></a>

## Aromen bewusst ausblenden

**Aromen ausschließen & Ausgeschlossen**

Öffne den Ausschlussfilter, suche ein Aroma und aktiviere seinen Schalter Ausgeschlossen. Der aktive Schalter bedeutet hier ausblenden. So kannst du etwa häufige Süßstoffe aus der Darstellung nehmen, ohne Zutaten oder Rezepte zu löschen.

**Alle aktivieren & Alle deaktivieren**

Alle aktivieren hebt sämtliche Ausschlüsse auf. Alle deaktivieren schließt die verfügbaren Aromen gemeinsam aus. Die Aktionen gelten auch für Einträge außerhalb des sichtbaren Suchergebnisses. Entferne ausgeschlossene Aromen aus einer geplanten Kombination.

<a name="views"></a>

## 2D, 3D & Tabelle

**2D**

Die anfängliche Ansicht ordnet farbige Punkte flach im Kreis an. Namen und Herstellerkürzel unterscheiden die Aromen. Ziehen verschiebt die Karte, das Mausrad zoomt.

**3D**

Zeigt die sphärische Ansicht mit farbigen Symbolen. Ziehen verschiebt, die rechte Maustaste beim Ziehen dreht die Sphäre. Bei fokussierter Karte drehen auch die Pfeiltasten. Große Ansichten können viel Arbeitsspeicher und Rechenleistung benötigen.

**Tabelle**

Wertet alle passenden Aromen ohne räumliche Grafik aus. Sortiere nach Aroma, Hersteller, Rezepten oder Partnern, soweit die Spalte sichtbar ist. Seitenwechsel begrenzt nur die sichtbaren Zeilen. Bei Fokus zeigt die Rezeptspalte gemeinsame Rezepte mit dem Zentrum.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Vergrößern, Verkleinern, Einpassen & Zurücksetzen**

Plus und Minus ändern den Kartenzoom. Einpassen zeigt die aktuelle Karte im verfügbaren Bereich. Ansicht zurücksetzen stellt die Ausgangsanordnung wieder her. Diese Ansichtstasten löschen keine Rezepte und ersetzen nicht die Filterauswahl.

**Farben, Größen & Zahlen**

Abstufungen zeigen die Nutzung im aktuellen Ausschnitt. In Alle steht die Vernetzung im Vordergrund. Bei einem Zentrum zählt die gemeinsame Nutzung mit diesem Aroma, bei Kombinationen mit der ganzen Auswahl. Häufigkeit ist keine Qualitätsbewertung.

<a name="details"></a>

## Rezepte hinter einer Verbindung ansehen

Bei sehr großen Sammlungen beginne mit einem Aroma oder der Tabellenansicht. Auch 2D braucht bei vielen Verbindungen Arbeitsspeicher. Nach dem Verlassen können große Karten beim nächsten Öffnen neu geladen werden. Das ändert keine gespeicherten Rezepte oder Ausschlüsse.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-info.png" width="20" height="20" alt=""> **Aroma anklicken oder Details öffnen**

Öffnet die zugehörigen Rezepte und Bewertungen im Drawer. Bei einer Verbindung oder einem Partner beziehen sich die Rezepte auf die gemeinsame Auswahl. Längere Rezeptlisten haben Seiten.

**In den Mittelpunkt & Zurück**

In den Mittelpunkt baut die Ansicht um dieses Aroma und seine Partner auf. Nicht benötigte Aromen der vorherigen Gesamtansicht bleiben nicht sichtbar. Der kleine Zurückpfeil im Detaildrawer führt zur vorher betrachteten Auswahl.

**Zur Kombination hinzufügen**

Bei einer bestehenden Kombination kannst du ein zusätzlich betrachtetes Aroma hinzufügen. Danach müssen alle ausgewählten Aromen in denselben Rezepten vorkommen. Sind keine Treffer übrig, lockere Auswahl oder Filter.

## Passende Kapitel

- [Rezepte](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rezepte)
- [Statistik](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Statistik)
- [ATF-Katalog & Aromastatistik](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-ATF-Katalog-Aromastatistik)
- [Import, Export & Vorlagen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Import-Export-Vorlagen)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Aromakarte) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Flavor-map) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Carte-des-aromes) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Mapa-de-aromas)
