# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Kaufliste.png" width="28" height="28" alt=""> Kaufliste & Einkäufe

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Rezepte & Bestand

Die Kaufliste sammelt geplante Einkäufe. Ein Eintrag kann bereits zu deiner Zutatenliste gehören und trotzdem erneut benötigt werden. Erst die Bestandsübernahme bucht einen Einkauf.

<a name="list"></a>

## Kaufliste aufbauen

**Suche, Hersteller, Bestand & Lager**

Grenze Einträge nach Name oder Hersteller ein. Der Bestandsfilter unterscheidet leer, niedrig und vorhanden. Der Lagerfilter nutzt die zugeordneten Behälter.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Plus & Aromakatalog**

Öffnet den lokalen Katalog. Suche nach Name und Hersteller und übernimm gewünschte Aromen. Als vorhanden markierte Aromen können trotzdem auf die Kaufliste. Der Katalog selbst ist nicht deine Zutatenliste.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/search.png" width="20" height="20" alt=""> **Fehlende Aromen suchen**

Die Lupe durchsucht gespeicherte Rezepte nach fehlenden Aromen. In der Fußleiste siehst du den Fortschritt. Suche und markiere im Ergebnis die gewünschten Aromen und übernimm sie auf die Kaufliste. Beim Scrollen werden weitere Ergebnisse angezeigt.

**Zu Zutaten hinzufügen**

Die Kontextaktion funktioniert auch für mehrere markierte Aromen und ohne eingegebenen Bestand. Sie übernimmt die Aromen in deine Zutatenliste, ohne einen Kauf oder eine vorhandene Menge zu erfinden.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Löschen & Auswahl aufheben**

Löschen entfernt bestätigte Einkaufswünsche, nicht die zugehörigen Zutaten. Das funktioniert auch bei geöffneter Katalogsuche. Auswahl aufheben entfernt nur die Markierungen.

<a name="details"></a>

## Einkaufsangaben bearbeiten

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-edit.png" width="20" height="20" alt=""> **Bearbeiten, Name & Hersteller**

Öffne Bearbeiten im Kontextmenü. Name und Hersteller beschreiben den Einkaufswunsch. Prüfe die Zuordnung zu einer vorhandenen Zutat, bevor du den Kauf übernimmst.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Kosten, Volumen & Preis/ml**

Gib Gesamtpreis und zugehöriges Kaufvolumen ein. Der Preis pro ml wird sofort berechnet. Er beschreibt die Bezugsmenge des Preises, nicht automatisch die Menge, die später zum Bestand addiert wird.

**Shop-URL & Lager**

Die Shop-URL führt über die Kontextaktion zur Produktseite im Browser. Dafür ist Internetfreigabe nötig. Behälter und Position kannst du für den geplanten Einkauf hinterlegen. Speichern übernimmt die Detailänderungen.

<a name="intake"></a>

## Einkauf & Bestand übernehmen

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-shopping.png" width="20" height="20" alt=""> **Bestand auffüllen**

Markiere einen oder mehrere Kauflisteneinträge und öffne die Bestandsübernahme. Vor und Zurück wechseln den Eintrag, ohne dessen vorbereitete Angaben zu verwerfen.

**Bestand addieren (ml)**

Ohne Gebindeverwaltung gibst du die zusätzlich gekaufte Menge ein. Es ist eine Änderung, nicht der neue Gesamtbestand. Null ist keine Mengenänderung. Eine negative Korrektur ist nur bei bereits vorhandener Zutat möglich.

**Neue Einkaufsgebinde**

Mit Plus legst du eine Flasche für den Einkauf an. Trage Menge, Lager und bei Bedarf den Preis ein. Beim Wechsel zwischen diesen Feldern kannst du weiter bearbeiten. Beim Verlassen des Eingabebereichs, beim Artikelwechsel oder beim Schließen des Drawers wird der fertige Einkauf gebucht. Mit der Eingabetaste in einem Feld kannst du auch eine Flasche mit den vorgeschlagenen Werten übernehmen.

**Kaufpreis aktualisieren**

Trage Kosten und Kaufvolumen ein, wenn du den Preis ändern möchtest. Lässt du die Kosten leer, kannst du den Bestand oder die neuen Gebinde mit ihrem bisherigen Preis übernehmen. Für einen kostenlosen Einkauf gibst du 0 ein. Der Schalter gilt auch für die nächsten Einträge. Einen Preis kannst du auch ohne neuen Bestand übernehmen.

**Bestand übernehmen**

Ohne Gebindeverwaltung übernimmst du alle fertig ausgefüllten Einträge mit einem Klick. Ein gebuchter Einkauf mit positiver Menge entfernt den Wunsch aus der Kaufliste. Bei einer reinen Preisänderung bleibt er dort.

**Abbrechen & bereits übernommene Einträge**

Bereits gebuchte Einkäufe bleiben erhalten. Bei einer unvollständigen Eingabe oder einem Fehler zeigt dir die Fußleiste, was noch zu tun ist.

## Passende Kapitel

- [Rezepte](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rezepte)
- [Gebinde & Verbrauchsreihenfolge](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Gebinde-Verbrauchsreihenfolge)
- [Lagermanager](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Lagermanager)
- [Import, Export & Vorlagen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Import-Export-Vorlagen)
- [Statistik](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Statistik)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Kaufliste-Einkaufe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Shopping-list-purchases) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Liste-dachats-achats) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Lista-de-compra-compras)
