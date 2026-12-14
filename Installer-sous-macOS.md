# Installer VapiCore sous macOS

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

Ouvre ** → À propos de ce Mac**. Si tu vois **Puce : Apple M…**, choisis **arm64** (Apple Silicon). Si tu vois **Processeur : Intel**, choisis **x64**. Le paquet de l’application indique macOS 13 au minimum. Vérifie également les conditions précisées pour ton téléchargement.

[Compiler à partir du code source](#source)

<a name="install"></a>

## Installer l’application depuis le DMG

1. Télécharge le **.dmg** correspondant au Mac et ouvre-le dans le Finder.
2. Fais glisser **VapiCore.app** dans **Applications**. Éjecte ensuite le volume dans le Finder.
3. Ouvre **Applications → VapiCore**. À la première ouverture, choisis un dossier accessible en écriture. Tu peux aussi reprendre un profil existant sur un support connecté. [Ouvrir un dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees#location)

Si une somme SHA-256 est fournie avec le paquet, compare-la avant d’ouvrir le DMG. Dans le dossier du téléchargement, lance `shasum -a 256 "VapiCore.dmg"` avec le nom réel du fichier.

<a name="security"></a>

## Si l’application ne s’ouvre pas

- **Application incompatible avec ce Mac.** Compare la puce, la version de macOS et l’architecture du DMG. En cas d’erreur, télécharge le paquet correspondant.
- **macOS ne peut pas vérifier le développeur.** Vérifie la provenance du fichier et son éventuelle somme de contrôle. Apple explique comment autoriser une application vérifiée dans **Réglages Système → Confidentialité et sécurité**. En cas d’alerte de logiciel malveillant ou de fichier endommagé, arrête l’installation et vérifie le téléchargement. [Conseils de sécurité Apple](https://support.apple.com/fr-fr/102445)
- **Impossible d’enregistrer les données.** Lance VapiCore depuis **Applications** et choisis un dossier de données accessible en écriture dans ton dossier personnel ou sur un autre disque. L’image d’installation montée ne convient pas.

<a name="source"></a>

## Compiler VapiCore à partir du code source

Télécharge le code source de la version souhaitée depuis le [projet VapiCore sur GitHub](https://github.com/xXSunfaceXx/VapiCore) et décompresse-le. Ouvre Terminal dans le dossier contenant `BUILDING.md`. Ce fichier indique les outils nécessaires.

La première commande vérifie les prérequis sans rien installer. La deuxième propose d’installer les paquets système manquants après confirmation, puis crée le paquet. Si les outils système sont déjà installés, tu peux omettre `--install`.

```sh
bash build-macos.sh dmg --check
bash build-macos.sh dmg --install
```

La compilation nécessite une connexion Internet pour télécharger les dépendances. Tu trouveras le paquet dans `out/`. Les versions compilées localement ne reçoivent pas les mises à jour officielles de l’application. Pour changer de version, répète ces étapes avec le nouveau code source.

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)
