# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Basenrechner.png" width="28" height="28" alt=""> Basenrechner

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Zutaten & Mischen

Der Basenrechner mischt PG, VG, VPG und Nikotinbasen zu einer neuen Basenzutat. Du kannst entweder ein Ziel vorgeben oder freie Mengen eingeben. Hier entstehen keine Rezepte, Premixe oder fertigen Liquids.

<a name="workflow"></a>

## Eine Base berechnen & speichern

1. Gib einen Basennamen und einen Hersteller ein. Kategorien und Tags sind optional. Die Berechnung kannst du bereits vor dem Ausfüllen der Pflichtfelder ansehen.
2. Entscheide, ob du vorhandenen Bestand verwenden möchtest. Mit Bestand nutzen wählst du echte Zutaten. Ohne diesen Schalter beschreibst du die Quellen direkt über Typ, Stärke und PG/VG.
3. Lass Freie Eingabe aus, wenn du eine gewünschte Zielmenge und Zusammensetzung berechnen lassen möchtest. Schalte sie ein, wenn du die Milliliter jeder Quelle selbst vorgeben willst.
4. Prüfe das Ergebnis und speichere mit der Diskette. Die Ausgabe erscheint als Zutat. Bei Bestand nutzen werden die Quellmengen dabei verbraucht.

<a name="target"></a>

## Zielmix

**Menge (ml)**

Das gewünschte Gesamtvolumen der fertigen Base. Bei ausgeschalteter freier Eingabe werden daraus die benötigten Mengen je Quellzeile berechnet.

**Stärke (mg/ml)**

Für eine nikotinfreie Zielmischung wähle nur PG, VG oder VPG ohne Nikotin. Bei ausgewählter Nikotinquelle gib eine Zielstärke über 0 mg/ml ein. Im Modus mit freien Mengen ergibt sich die Stärke aus den eingesetzten Mengen.

**PG % & VG %**

Das gewünschte Trägerverhältnis der Base. Beim Ändern eines Werts ergänzt sich der andere auf 100 %. Die verfügbaren Quellen müssen dieses Verhältnis ermöglichen.

<a name="identity"></a>

## Die Ausgabe benennen & zuordnen

**Basenname**

Dieser Name wird für die erzeugte Zutat verwendet. Das Feld ist beim Start leer und muss vor dem Speichern ausgefüllt werden. Eine bereits vorhandene Zutat mit gleicher Identität muss zur neuen Zusammensetzung passen.

**Hersteller**

Wähle einen Hersteller aus der durchsuchbaren Liste oder gib eine eigene Bezeichnung ein. Zusammen mit dem Basennamen identifiziert er die Ausgabe.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Kategorien**

Die ausgewählten Kategorien werden der erzeugten Zutat zugeordnet. Mehrere Kategorien sind möglich. Bei einer passenden vorhandenen Ausgabe bleiben ihre Kategorien erhalten, solange du sie nicht bewusst änderst.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags**

Trenne mehrere Tags mit Kommas. Sie gehören zur Ausgabezutat. Bei einer vorhandenen passenden Zutat bleiben ihre Tags ohne ausdrückliche Änderung erhalten. Eine bewusst leere Eingabe entfernt sie.

<a name="switches"></a>

## Bestand & freie Eingabe kombinieren

Ohne Bestand nutzen werden keine vorhandenen Zutaten abgezogen. Du legst die Quellzusammensetzung in der Tabelle selbst fest. Die berechnete Ausgabe kannst du trotzdem als Zutat mit ihrer Menge speichern.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Bestand nutzen**

Aktiviere den Schalter, wenn du Zutaten aus deinem Bestand verwenden möchtest. Das geht auch bei ausgeschalteter Bestandsautomatik. Wähle die Zutaten in der Tabelle aus. Der Rechner übernimmt ihre Zusammensetzung und Dichte. Erst beim Speichern zieht er die verwendeten Mengen vom Bestand ab.

**Freie Eingabe**

Du gibst die ml-Menge jeder Quelle selbst ein. Die Zielmixfelder werden gesperrt, während das Ergebnis Gesamtmenge, Nikotinstärke und PG/VG-Verhältnis aus deinen Mengen berechnet. Dieser Modus ist sowohl mit als auch ohne Bestand nutzen möglich.

<a name="sources"></a>

## Quellzeilen bearbeiten

**Typ & Zutat**

Ohne Bestandsnutzung wählst du Nikotin, PG, VG oder VPG direkt als Typ. Mit Bestandsnutzung öffnet das Zutatenfeld die Suche mit Typ- und Herstellerfilter. Aromazutaten werden im Basenrechner nicht verwendet.

**mg/ml, PG % & VG %**

Diese Zeilenwerte beschreiben die jeweilige Quelle, nicht das Ergebnis. Freie Quellen kannst du direkt bearbeiten. Reines PG und VG haben feste Trägeranteile. Gewählte Bestandszutaten zeigen ihre gespeicherten Werte ohne freie Änderung.

**ml**

Mit Freie Eingabe ist dies deine Mengenangabe pro Quelle. Sonst zeigt die Spalte die vom Zielmix berechnete Menge und ist nicht direkt bearbeitbar. Mindestens eine Quelle muss eine positive Menge ergeben.

**g oder mg**

Das Gewicht wird aus Menge und Dichte berechnet. Bei Bestand nutzt die App die gespeicherte Produktdichte, bei freien Quellen die Berechnung aus deinen Standarddichten und der Zusammensetzung. Einheit und Rundung folgen den Einstellungen zur Berechnungsgenauigkeit.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Quelle hinzufügen & X**

Plus fügt eine Quellzeile hinzu, bis zu zwölf Quellen sind möglich. Das X entfernt eine Zeile. Mindestens eine Zeile bleibt stehen. Das Entfernen einer Zeile löscht keine Zutat.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/original/overview.png" width="20" height="20" alt=""> **Zeilenhöhe & Spalten**

Diese Werkzeuge passen die Darstellung der Tabelle an. Das Spaltenmenü steuert sichtbare Spalten und deren Reihenfolge. Die Darstellungsänderung verändert keine Quellmengen.

<a name="result"></a>

## Ergebnis & Speichern

Bei einer Mischung aus Bestand werden die bekannten Kosten der verbrauchten Quellen für die Ausgabe berücksichtigt. Ohne gepflegte Quellpreise kann die App keinen vollständigen Herstellungspreis ableiten. Das Speichern einer Base ist keine Rezeptherstellung.

Ist eine gleichnamige Zutat beim selben Hersteller anders zusammengesetzt, wähle einen anderen Basennamen. Die Ausgabe darf außerdem nicht zugleich eine verbrauchte Quelle sein. Bei einem nicht erreichbaren Ziel prüfe Quellen, Stärke und PG/VG-Verhältnis oder wechsle zur freien Eingabe.

**Ergebnis & Basis gesamt**

Die Ergebnisanzeige nennt das Gesamtvolumen, die erreichte Nikotinstärke und das PG/VG-Verhältnis. Die Summenzeile ergänzt die Gewichtssumme. Prüfe diese Werte unabhängig von einer späteren Anzeige-Rundung.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Als Zutat speichern**

Die Diskette speichert die fertige Base als Zutat oder ergänzt den Bestand einer eindeutig passenden vorhandenen Zutat. Name, Hersteller und Zusammensetzung müssen zusammenpassen. Bei aktiver Gebindeverwaltung entsteht ein Ausgabegebinde.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Zurücksetzen**

Der Resetbutton fragt in der Fußleiste nach. Nach Bestätigung werden alle Eingaben des Basenrechners verworfen und die aktuellen Standardwerte eingesetzt. Bereits gespeicherte Zutaten und Bestandsbuchungen bleiben bestehen.

## Passende Kapitel

- [Zutaten verwalten](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Zutaten-verwalten)
- [Rechner](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rechner)
- [Grundlagen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Grundlagen)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Basenrechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Base-calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur-de-base) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador-de-bases)
