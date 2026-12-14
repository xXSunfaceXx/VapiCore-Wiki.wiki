# VapiCore unter Windows installieren

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows)

Für einen festen PC empfiehlt sich der EXE-Installer. Für einen USB-Stick oder einen Test in einem eigenen Ordner gibt es das portable ZIP. Unter **Einstellungen → System → Info → Systemtyp** siehst du die Architektur deines PCs. Für einen 64-Bit-PC mit Intel- oder AMD-Prozessor passt **x64**. Wähle das dazu veröffentlichte Paket.

[Aus dem Quellcode bauen](#source)

<a name="installer"></a>

## EXE mit Eintrag im Startmenü

1. Lade die als Windows-Installer angebotene **.exe** herunter und öffne sie.
2. Folge dem Installationsassistenten und starte anschließend **VapiCore** über das Startmenü.
3. Im Einrichtungsmanager wählst du einen leeren beschreibbaren Ordner für eine neue Datenbank oder den bisherigen Datenordner. Bestätige einen angebotenen Wechsel unten im Fenster. [Einrichtung und erster Start](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Einrichten-entsperren)

<a name="portable"></a>

## Portables ZIP ohne Installation

1. Klicke im Explorer mit der rechten Maustaste auf die **.zip** und wähle **Alle extrahieren**. Wähle einen Ordner, in dem du schreiben darfst, oder einen USB-Stick.
2. Öffne den entpackten Ordner und starte bei der x64-Ausgabe `VapiCore\Windows-x64\VapiCore.exe`. Lass den Ordner **resources** und die anderen Dateien daneben liegen.
3. Die portable Einrichtung legt die Daten in `VapiCore\VapiCore_Data` ab. Beim Wechsel auf einen anderen Rechner nimm den gesamten äußeren **VapiCore**-Ordner mit. Beende VapiCore vor dem Auswerfen auch über das Infobereichssymbol, falls das Schließen des Fensters die App dort ablegt.

**Windows meldet eine fehlende Datei?** Entpacke das ZIP erneut in einen frischen Programmordner und starte die EXE aus dem Explorer. Eine einzelne herauskopierte EXE oder das Starten direkt aus der ZIP-Ansicht lässt Bestandteile des Pakets fehlen.

<a name="verify"></a>

## Download oder Herausgeber prüfen

Windows kann bei einem unbekannten Herausgeber einen SmartScreen-Hinweis zeigen. Vergleiche die Herkunft des Downloads und, wenn veröffentlicht, die SHA-256-Prüfsumme der **heruntergeladenen** EXE oder ZIP mit der Angabe bei genau diesem Paket. In PowerShell im Downloadordner funktioniert z. B. `Get-FileHash -LiteralPath '.\VapiCore.zip' -Algorithm SHA256`. Ersetze den Beispielnamen durch deinen Dateinamen. Weicht die Prüfsumme ab, verwerfe diesen Download. Auf einem verwalteten PC hilft die zuständige IT bei einer Richtliniensperre. [Microsoft zu Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

<a name="source"></a>

## VapiCore selbst aus dem Quellcode bauen

Lade den Quellcode der gewünschten Version aus dem [VapiCore-Projekt auf GitHub](https://github.com/xXSunfaceXx/VapiCore) herunter und entpacke ihn. Öffne PowerShell im Ordner mit `BUILDING.md`. Dort findest du auch die genaue Liste der benötigten Werkzeuge.

Der erste Befehl prüft die Voraussetzungen, ohne etwas zu installieren. Der zweite bietet an, fehlende Systempakete nach deiner Bestätigung zu installieren, und erstellt das Paket. Sind alle Systemwerkzeuge vorhanden, kannst du `-Install` weglassen.

```powershell
.\build-windows.cmd portable -Check
.\build-windows.cmd portable -Install
```

Für den EXE-Installer ersetze `portable` in beiden Befehlen durch `nsis`.

Zum Herunterladen der Abhängigkeiten brauchst du eine Internetverbindung. Das fertige Paket liegt in `out/`. Eigene Builds erhalten keine offiziellen App-Updates. Für eine neue Version wiederholst du die Schritte mit dem neuen Quellcode.

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)
