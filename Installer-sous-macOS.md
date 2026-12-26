# Installer VapiCore sous macOS

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

<a name="install"></a>

**VapiCore 0.2.5 Beta** fonctionne sous macOS 13 ou version ultérieure. Pour un Mac Apple Silicon ou Intel, télécharge `VapiCore-0.2.5-beta-darwin-universal.dmg`.

**Mise à jour depuis la version 0.2.4 Beta** · [Recherche les mises à jour dans VapiCore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reseau-ATF-mises-a-jour#updates). La version Intel télécharge `VapiCore-0.2.5-beta-darwin-x64.dmg`. C’est une copie exacte du DMG universel. Un seul fichier suffit.

**Anciennes versions** · La version 0.2.4 Beta propose deux fichiers distincts. Ouvre ** → À propos de ce Mac** pour identifier ton processeur. Choisis **arm64** pour Apple Silicon ou **x64** pour Intel. Vérifie la configuration requise pour la version choisie. Si tu utilises encore la version 0.2.2 ou 0.2.3, installe cette mise à jour manuellement.

> **Version expérimentale** · Nos tests de configuration et de déverrouillage avec [FIDO2 et OpenPGP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire#factor) sur Mac restent limités. Si tu [signales un problème](https://github.com/xXSunfaceXx/VapiCore/issues), précise le processeur du Mac, la version de macOS et le modèle de clé. Garde tes codes PIN, fichiers de clé et données personnelles confidentiels.

[Compiler à partir du code source](#source)

## Installer l’application depuis le DMG

1. Télécharge le DMG sur [GitHub](https://github.com/xXSunfaceXx/VapiCore/releases) ou [GitLab](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases).
2. Compare la somme de contrôle du fichier téléchargé à la valeur correspondante dans `SHA256SUMS`. Ouvre Terminal dans le dossier du téléchargement et utilise le nom réel du fichier. Si les valeurs diffèrent, interromps l’installation.

   ```sh
   shasum -a 256 "VapiCore-0.2.5-beta-darwin-universal.dmg"
   ```

3. Ouvre le DMG dans le Finder. Fais glisser **VapiCore.app** dans **Applications**. Éjecte ensuite le volume dans le Finder.
4. Ouvre **Applications → VapiCore**. À la première ouverture, choisis un dossier accessible en écriture. Tu peux aussi reprendre un profil existant sur un support connecté. [Ouvrir un dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees#location)

<a name="security"></a>

## Si l’application ne s’ouvre pas

- **Application incompatible avec ce Mac.** Vérifie que tu disposes de macOS 13 ou d’une version ultérieure. Pour une ancienne version de VapiCore, vérifie aussi que le paquet correspond au processeur de ton Mac.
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
