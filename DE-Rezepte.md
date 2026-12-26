# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Rezepte.png" width="28" height="28" alt=""> Rezepte

[Handbuch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Handbuch) › Rezepte & Bestand

Rezepte sind gespeicherte Mischformeln. Eine Formel hat keinen eigenen Bestand. Erst eine Herstellung erzeugt Liquid oder Premix.

<a name="find"></a>

## Rezepte finden & ordnen

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/search.png" width="20" height="20" alt=""> **Suche**

Grenzt die Liste während der Eingabe ein. Beim Wechsel auf eine andere Seite wird der Suchtext geleert. Prüfe aktive Filter, wenn ein importiertes Rezept fehlt.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Sterne**

Eine gewählte Bewertung zeigt Rezepte ab dieser Sternezahl. Ohne Einschränkung bleiben auch unbewertete Rezepte sichtbar. Die Option ohne Sterne findet gezielt unbewertete Rezepte.

**Tags & Aromakategorie**

Tags filtern die Rezeptkennzeichnungen. Im Kategoriemenü lassen sich mehrere Kategorien einschalten. Gemeint sind die Kategorien des Rezepts, nicht automatisch die seiner einzelnen Aromen.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/original/overview.png" width="20" height="20" alt=""> **Spalten, Zeilenhöhe & Seiten**

Passe sichtbare Spalten und Reihenfolge im Spaltenmenü an. Ziehe Spaltenränder für die Breite. Ein Klick auf einen sortierbaren Titel sortiert die Liste. Unten wechselst du Seite und Eintragszahl.

<a name="actions"></a>

## Rezept bearbeiten & verwenden

**Name & Sterne in der Tabelle**

Bearbeite den Namen direkt in seiner Zelle. Das benennt dieselbe Formel um. Die Sterne speichern deine Bewertung in halben Schritten. Bei markierten Rezepten kann die Sterneänderung gemeinsam gelten.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-info.png" width="20" height="20" alt=""> **Details**

Öffnet die Aromaliste mit Hersteller, Anteil und Gesamtdosierung sowie die gespeicherten Rezeptnotizen. Die Ansicht zeigt die Formel, nicht eine neue Herstellung.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-calculator.png" width="20" height="20" alt=""> **Im Rechner öffnen**

„Im Rechner öffnen“ schließt die Rezeptdetails und lädt die gewählte Formel in den Rechner. Prüfe Zutaten und Zielwerte, bevor du mischst. Bei ungespeicherten Änderungen kannst du entscheiden, ob du die aktuelle Eingabe behältst. Speichern unter einem anderen Namen legt eine neue Formel an.

**Erneut herstellen**

Wähle im Kontextmenü „Neu mischen“ oder „Liquid herstellen“. Im Drawer kannst du die Basen für diese Herstellung wechseln. Mit „Nur aus Nikotin“ füllt die gewählte Nikotinbasis die Restmenge nach den Aromen. Auch eine schwächere Basis ist möglich. Das Liquid erhält die daraus berechnete Stärke und das PG/VG-Verhältnis. Die gespeicherte Rezeptformel änderst du im Rechner.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-shopping.png" width="20" height="20" alt=""> **Aromen auf die Kaufliste setzen**

Übernimmt die Rezeptaromen in den Einkaufsablauf. Die Kaufliste und der eigene Zutatenbestand sind getrennt. Ein Kauflisteneintrag allein erhöht den Bestand nicht.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Mehrfachauswahl & Löschen**

Markiere Zeilen für gemeinsame Bewertungen, Kategorien oder Löschaktionen. Rechtsklick verändert die Markierung nicht. Löschen benötigt die Bestätigung in der Fußleiste. Auswahl aufheben entfernt nur die Markierungen.

<a name="production"></a>

## Liquid erneut herstellen

**Mischmenge und Zutaten**

Trage die fertige Menge in ml ein und wähle bei Bedarf anderes PG, VG, VPG oder eine andere Nikotinbasis. Die Tabelle zeigt, wie viel du von jeder Zutat brauchst, sowie die Gesamtmenge und die Kosten. Du kannst sie auch verwenden, wenn Bestandsautomatik und Gebindeverwaltung ausgeschaltet sind. In der aufgeklappten Liste steht bei jeder Nikotinbasis ihre hinterlegte Stärke in mg/ml. Passt die Nikotinbasis nicht zum Zielmix, wähle eine andere. Fehlt bei einem älteren Rezept die Dichte einer gelöschten Zutat, zeigt die Tabelle für ihr Gewicht und das Gesamtgewicht einen Strich. Du kannst weiterhin nach ml mischen.

**Liquid herstellen & Mix von Bestand**

Ohne Bestandsautomatik entscheidest du über Herstellung mit Reifezeit und freiwilligen Bestandsabzug. Mix von Bestand startet auch die Reifezeit. Mit eingeschalteter Automatik wird der Zutatenverbrauch geprüft und gebucht.

**Ausgabegebinde & Bestätigen**

Bei aktiver Gebindeverwaltung trägst du in der Gebindezeile den Namen und die Größe der Flasche in ml ein. Optional wählst du einen Lagerbehälter und gibst die Position darin an. Beim Bestätigen wird das Gebinde für das neue Liquid angelegt. Nach erfolgreicher Herstellung schließt sich die Seitenleiste. Die Fußleiste zeigt die hergestellte Menge. Bei einem Fehler vor der Herstellung bleibt die Seitenleiste mit deinen Eingaben geöffnet.

<a name="separate"></a>

## Formel, Konzentrat & fertiges Liquid

Ein später geändertes Rezept verändert keine bereits hergestellten Liquids oder Premixe. Deren Zusammensetzung und Herstellungskosten gehören zur jeweiligen Herstellung. Export teilt die Formel, ein Datenbankbackup sichert dagegen deine gesamte Sammlung.

## Passende Kapitel

- [Premixe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Premixe)
- [Liquids](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Liquids)
- [Kaufliste & Einkäufe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Kaufliste-Einkaufe)
- [Import, Export & Vorlagen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Import-Export-Vorlagen)
- [Aromakarte](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Aromakarte)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rezepte) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Recipes) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Recettes) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Recetas)
