# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-packages.png" width="28" height="28" alt=""> Gebinde & Verbrauchsreihenfolge

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Rezepte & Bestand

Ein Gebinde ist eine einzelne Flasche oder ein einzelner Vorratsbehälter einer Zutat, eines Premixes oder eines Liquids. Mehrere Gebinde ergeben zusammen dessen Bestand.

<a name="details"></a>

## Gebinde in den Details ansehen

Öffne „Details“ im Kontextmenü einer Zutat, eines Premixes oder eines Liquids. Bei aktiver Gebindeverwaltung findest du jede Flasche unter ihrem eigenen Namen. Daneben stehen das farbige Lagerkürzel, die Position und die Restmenge in ml. Zum Ändern öffnest du „Gebindeverwaltung“ im Kontextmenü.

Die Zeilen folgen der Verbrauchsreihenfolge. Ein grüner Punkt in der ersten Spalte zeigt, welches Gebinde als Nächstes verbraucht wird. Leere Gebinde stehen mit 0 ml in der Liste. Bei mehreren Gebinden zeigt der Gesamtbestand die Summe aller Restmengen, auch wenn du weiterblättern kannst.

<a name="fields"></a>

## Gebinde anlegen & bearbeiten

Aktiviere die passende Gebindeverwaltung in Bestand & Statistik. Zutaten und hergestellte Mischungen haben getrennte Schalter. Öffne anschließend Gebindeverwaltung im Kontextmenü des jeweiligen Eintrags.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Plus & Name**

Plus ergänzt ein Gebinde am Ende der Liste. Der Name hilft beim Wiedererkennen, zum Beispiel anhand eines Etiketts. Er legt nicht die Verbrauchsreihenfolge fest.

**Fassungsvermögen & Restmenge**

Das Fassungsvermögen beschreibt die Flaschengröße. Die Restmenge ist der tatsächlich verfügbare Inhalt in ml und darf das Fassungsvermögen nicht überschreiten.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Behälter & Position**

Der Behälter ist die Lagerbox, die Position der Platz darin, etwa A3. Das Behälterfeld zeigt die Farbe der gewählten Box auch bei geschlossener Liste. In der Lagerspalte der Haupttabellen siehst du den ersten zugewiesenen Platz in Verbrauchsreihenfolge. Ein farbiges +2 daneben bedeutet, dass zwei weitere Gebinde in der Box dieser Farbe liegen. Fahre mit der Maus über das Lagerkürzel, um die einzelnen Plätze zu sehen. Für ein neues Zutatengebinde schlägt die App den vorhandenen Lagerplatz samt Position vor. Du kannst beides ändern.

**Automatisch speichern**

VapiCore speichert gültige Änderungen an deinen Gebinden automatisch. Das gilt auch, wenn du mehrere Zutaten, Premixe oder Liquids markiert hast. Mit den Pfeilen wechselst du zwischen den Einträgen.

**Vor, zurück & Aktualisieren**

Die Pfeile wechseln bei einer Mehrfachauswahl zwischen den ausgewählten Zutaten oder Mischungen. Aktualisieren liest den gespeicherten Stand erneut. Beachte Hinweise zu noch ungespeicherten Gebinden.

<a name="order"></a>

## Welches Gebinde wird verbraucht?

Reicht ein Gebinde für eine Herstellung nicht aus, wird der Rest aus den folgenden Gebinden entnommen. Leere Gebinde bleiben sichtbar. Eine neue Liquidherstellung erzeugt immer ein neues Liquidgebinde. Bearbeitete Namen oder Lagerorte ändern die Reihenfolge nicht.

**Nummer & Greifer**

Ziehe Gebinde am Greifer nach oben oder unten. Das oberste nicht leere Gebinde wird zuerst verbraucht. Mit fokussiertem Greifer funktionieren auch Alt plus Pfeil auf oder ab und Alt plus Pos1 oder Ende.

**Grüner Punkt & Offen**

Kennzeichnet automatisch das erste Gebinde mit Restmenge. Offen ist keine manuelle Schalterfunktion. Sobald es leer ist, wird das nächste nicht leere Gebinde aktiv.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Gebinde löschen**

Das X entfernt das gewählte Gebinde nach Bestätigung. Noch enthaltene Menge gehört danach nicht mehr zum Bestand. Prüfe deshalb vor dem Löschen die Restmenge.

## Passende Kapitel

- [Lagermanager](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Lagermanager)
- [Kaufliste & Einkäufe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Kaufliste-Einkaufe)
- [Premixe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Premixe)
- [Liquids](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Liquids)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Gebinde-Verbrauchsreihenfolge) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Bottles-consumption-order) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Flacons-ordre-de-consommation) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Envases-orden-de-consumo)
