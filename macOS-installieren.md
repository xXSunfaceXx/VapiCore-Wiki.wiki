# VapiCore unter macOS installieren

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

<a name="install"></a>

**VapiCore 0.2.5 Beta** läuft ab macOS 13 auf Macs mit Apple Silicon und auf Intel-Macs. Lade für beide die Datei `VapiCore-0.2.5-beta-darwin-universal.dmg` herunter.

**Update von 0.2.4 Beta** · Verwende die [Updatesuche in VapiCore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Netzwerk-ATF-App-Updates#updates). Die bisherige Intel-Version ruft die Datei `VapiCore-0.2.5-beta-darwin-x64.dmg` ab. Beide Dateien sind bytegleich. Du brauchst nur eine davon.

**Ältere Downloads** · Bei 0.2.4 Beta gibt es zwei verschiedene Pakete. Unter ** → Über diesen Mac** steht dein Prozessortyp. Wähle **arm64** für Apple Silicon oder **x64** für Intel. Beachte die Systemanforderungen der jeweiligen Version. Falls du noch 0.2.2 oder 0.2.3 verwendest, installiere das Update einmal manuell.

> **Experimentell** · Das Einrichten und Entsperren mit [FIDO2 und OpenPGP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz#factor) konnten wir auf Macs bisher nur eingeschränkt testen. Bei [Rückmeldungen](https://github.com/xXSunfaceXx/VapiCore/issues) helfen uns Chip, macOS-Version und Schlüsselmodell. Bitte teile keine PINs, Schlüsseldateien oder persönlichen Daten.

[Aus dem Quellcode bauen](#source)

## Die App aus dem DMG installieren

1. Lade die DMG-Datei von [GitHub](https://github.com/xXSunfaceXx/VapiCore/releases) oder [GitLab](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases) herunter.
2. Vergleiche die Prüfsumme der heruntergeladenen Datei mit dem passenden Eintrag in `SHA256SUMS`. Öffne dazu das Terminal im Downloadordner und setze den tatsächlichen Dateinamen ein. Bei einer Abweichung brich die Installation ab.

   ```sh
   shasum -a 256 "VapiCore-0.2.5-beta-darwin-universal.dmg"
   ```

3. Öffne das DMG im Finder. Ziehe **VapiCore.app** aus dem geöffneten Fenster nach **Programme**. Wirf das Volume anschließend im Finder aus.
4. Öffne **Programme → VapiCore**. Wähle beim ersten Start einen beschreibbaren Datenordner. Auch ein vorhandenes Profil auf einem angeschlossenen Laufwerk lässt sich hier auswählen. [Datenordner öffnen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner#location)

<a name="security"></a>

## Die App öffnet sich nicht

- **„Auf diesem Mac nicht unterstützt“**. Prüfe, ob mindestens macOS 13 installiert ist. Bei älteren VapiCore-Versionen muss das Paket zum Prozessor passen.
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
