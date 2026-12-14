# VapiCore unter macOS installieren

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

Öffne ** → Über diesen Mac**. Steht dort **Chip: Apple M…**, wähle **arm64** (Apple Silicon). Steht dort **Prozessor: Intel**, wähle **x64**. Das App-Paket gibt macOS 13 als Mindestversion an. Beachte auch die Systemangaben beim jeweiligen Download.

[Aus dem Quellcode bauen](#source)

<a name="install"></a>

## Die App aus dem DMG installieren

1. Lade das **.dmg** für deinen Mac und öffne es im Finder.
2. Ziehe **VapiCore.app** aus dem geöffneten Fenster nach **Programme**. Wirf das Volume anschließend im Finder aus.
3. Öffne **Programme → VapiCore**. Wähle beim ersten Start einen beschreibbaren Datenordner. Auch ein vorhandenes Profil auf einem angeschlossenen Laufwerk lässt sich hier auswählen. [Datenordner öffnen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner#location)

Wenn neben dem Paket eine SHA-256-Prüfsumme veröffentlicht ist, vergleiche sie vor dem Öffnen mit `shasum -a 256 "VapiCore.dmg"` im Downloadordner. Setze den tatsächlichen Dateinamen ein.

<a name="security"></a>

## Die App öffnet sich nicht

- **„Auf diesem Mac nicht unterstützt“**. Vergleiche Chip, macOS-Version und DMG. Lade bei einer Verwechslung die zum Mac passende Ausgabe.
- **macOS kann den Entwickler nicht verifizieren**. Prüfe Quelle und gegebenenfalls die veröffentlichte Prüfsumme. Apple erklärt, wie du unter **Systemeinstellungen → Datenschutz & Sicherheit** eine geprüfte App einzeln freigeben kannst. Bei einer Warnung vor Schadsoftware oder einer beschädigten Datei brich ab und prüfe den Download. [Apple zur sicheren Installation](https://support.apple.com/de-de/102445)
- **Daten können nicht geschrieben werden**. Öffne VapiCore aus **Programme**. Wähle für deine Daten einen beschreibbaren Ordner im Benutzerverzeichnis oder auf einem beschreibbaren Datenträger. Ein geöffnetes DMG eignet sich dafür nicht.

<a name="source"></a>

## VapiCore selbst aus dem Quellcode bauen

Lade den Quellcode der gewünschten Version aus dem [VapiCore-Projekt auf GitHub](https://github.com/xXSunfaceXx/VapiCore) herunter und entpacke ihn. Öffne das Terminal im Ordner mit `BUILDING.md`. Dort findest du auch die genaue Liste der benötigten Werkzeuge.

Der erste Befehl prüft die Voraussetzungen, ohne etwas zu installieren. Der zweite bietet an, fehlende Systempakete nach deiner Bestätigung zu installieren, und erstellt das Paket. Sind alle Systemwerkzeuge vorhanden, kannst du `--install` weglassen.

```sh
bash build-macos.sh dmg --check
bash build-macos.sh dmg --install
```

Zum Herunterladen der Abhängigkeiten brauchst du eine Internetverbindung. Das fertige Paket liegt in `out/`. Eigene Builds erhalten keine offiziellen App-Updates. Für eine neue Version wiederholst du die Schritte mit dem neuen Quellcode.

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)
