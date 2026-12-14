# VapiCore unter Linux installieren

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux)

Du brauchst einen Linux-Desktop, ein Paket für deinen Rechner und einen Ordner, in dem du Dateien speichern darfst. Die fertigen Pakete bringen die App-Laufzeit mit. Ein eigenes Node.js ist für die Installation entbehrlich. Mit `uname -m` im Terminal erkennst du die Architektur. `x86_64` entspricht **x64**, `aarch64` entspricht **arm64**. Wähle eine dafür angebotene Datei.

| Ich möchte … | Paket |
| --- | --- |
| VapiCore über die Softwareverwaltung installieren | [Flatpak](#flatpak) |
| die App als einzelne Datei starten | [AppImage](#appimage) |
| das Programm in einem festen Ordner entpacken | [TAR.GZ](#tar) |
| Programm und Daten gemeinsam mitnehmen | [Portables ZIP](#portable) |
| VapiCore selbst erstellen | [Aus dem Quellcode bauen](#source) |

<a name="flatpak"></a>

## Flatpak installieren

1. Lade die Datei mit der Endung **.flatpak** herunter. Öffne sie mit deiner Softwareverwaltung, etwa Discover, und wähle **Installieren**. Für diesen Weg muss Flatpak auf deinem System eingerichtet sein. [Flatpak für deine Distribution](https://flatpak.org/setup/)
2. Alternativ öffne im Ordner der heruntergeladenen Datei ein Terminal. Benenne die Datei für dieses Beispiel in `VapiCore.flatpak` um und führe aus:

   ```sh
   flatpak install --user ./VapiCore.flatpak
   flatpak run xyz.vapicore.VapiCore
   ```

3. Nach der Installation findest du VapiCore im Anwendungsmenü. Meldet Flatpak eine fehlende **Freedesktop Platform**, richte die auf der Flatpak-Seite für deine Distribution empfohlene Paketquelle ein. Wiederhole die Installation. Das Einrichten der Laufzeit kann Internet erfordern. [Flatpak-Bundles](https://docs.flatpak.org/en/latest/single-file-bundles.html)

**Nach einem Updatehinweis** kannst du das neue Bundle über den angebotenen Download öffnen und mit der Softwareverwaltung aktualisieren. Beim manuellen Austausch im Terminal genügen nach dem vollständigen Beenden der App `flatpak install --user --reinstall ./VapiCore.flatpak` und der erneute Start. Behalte dabei deinen Datenordner bei.

**Ist das Paket installiert?** Mit `flatpak info xyz.vapicore.VapiCore` siehst du die lokale Installation. Wenn sich der Menüeintrag nicht öffnet, starte `flatpak run xyz.vapicore.VapiCore` im Terminal und notiere die erste Meldung, die den Start verhindert.

<a name="appimage"></a>

## AppImage starten

1. Verschiebe die **.AppImage** an den Ort, an dem sie bleiben soll, etwa in einen Ordner „Programme“ in deinem persönlichen Ordner.
2. Aktiviere in den Dateieigenschaften das Ausführen als Programm. Öffne die Datei per Doppelklick. Im Terminal kannst du die Datei in `VapiCore.AppImage` umbenennen und im selben Ordner starten:

   ```sh
   chmod u+x ./VapiCore.AppImage
   ./VapiCore.AppImage
   ```

3. Für einen Starter öffne in VapiCore **Einstellungen → Erscheinungsbild → Anwendungsmenü → Menüeintrag anlegen**. Nach einem Umzug starte die Datei am neuen Ort und wähle **Menüeintrag neu schreiben**.

**Es öffnet sich kein Fenster?** Starte die Datei im Terminal. Bei „Permission denied“ prüfe das Ausführungsrecht und probiere einen Ordner auf der internen Platte. Bei einer Meldung zu `libfuse.so.2` oder FUSE folge dem Abschnitt für deine Distribution. Das Flatpak ist ebenfalls eine Möglichkeit. [AppImage-Hilfe zu FUSE](https://docs.appimage.org/user-guide/troubleshooting/fuse.html)

<a name="tar"></a>

## TAR.GZ entpacken

Entpacke das gesamte **.tar.gz** in einen beschreibbaren Ordner. Öffne den entpackten Programmordner und starte dort **VapiCore**. Im Terminal lautet der Befehl in diesem Ordner `./VapiCore`. Die Datei braucht die mitgelieferten Ressourcen neben sich. Den Menüeintrag kannst du wie beim AppImage anlegen.

<a name="portable"></a>

## Portables ZIP auf einem USB-Stick

Entpacke das ganze ZIP auf ein beschreibbares Laufwerk. Bei x64 liegt der Starter unter `VapiCore/Linux-x64/VapiCore.AppImage`. Bei der Einrichtung entsteht daneben im äußeren VapiCore-Ordner **VapiCore_Data**. So nimmst du Programm, Datenbank und Einstellungen gemeinsam mit. Beende die App vollständig, bevor du den Stick auswirfst. Verhindert der Datenträger das Ausführen, starte die passende App von der internen Platte und wähle den Datenordner auf dem Stick. [Datenordner auswählen](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Datenbank-Datenordner#location)

<a name="source"></a>

## VapiCore selbst aus dem Quellcode bauen

Lade den Quellcode der gewünschten Version aus dem [VapiCore-Projekt auf GitHub](https://github.com/xXSunfaceXx/VapiCore) herunter und entpacke ihn. Öffne ein Terminal im Ordner mit `BUILDING.md`. Dort findest du auch die genaue Liste der benötigten Werkzeuge.

Der erste Befehl prüft die Voraussetzungen, ohne etwas zu installieren. Der zweite bietet an, fehlende Systempakete nach deiner Bestätigung zu installieren, und erstellt das Paket. Sind alle Systemwerkzeuge vorhanden, kannst du `--install` weglassen.

```sh
bash build-linux.sh appimage --check
bash build-linux.sh appimage --install
```

Für ein anderes Format ersetze `appimage` in beiden Befehlen durch `flatpak`, `tar` für TAR.GZ oder `portable` für das portable ZIP.

Zum Herunterladen der Abhängigkeiten brauchst du eine Internetverbindung. Das fertige Paket liegt in `out/`. Eigene Builds erhalten keine offiziellen App-Updates. Für eine neue Version wiederholst du die Schritte mit dem neuen Quellcode.

[Technische Hilfe](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe)
