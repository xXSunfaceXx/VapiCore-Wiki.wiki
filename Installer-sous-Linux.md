# Installer VapiCore sous Linux

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux)

Il te faut un bureau Linux, un paquet adapté à ton ordinateur et un dossier dans lequel tu peux écrire. Les paquets contiennent les composants nécessaires pour lancer l’application, y compris sans installation de Node.js. Dans un terminal, `uname -m` indique l’architecture. Choisis **x64** pour `x86_64` ou **arm64** pour `aarch64`, selon les fichiers proposés.

| Je souhaite… | Paquet |
| --- | --- |
| passer par ma logithèque | [Flatpak](#flatpak) |
| lancer un seul fichier | [AppImage](#appimage) |
| garder le programme dans un dossier fixe | [TAR.GZ](#tar) |
| emporter le programme et mes données | [ZIP portable](#portable) |
| créer mon propre paquet | [Compiler à partir du code source](#source) |

<a name="flatpak"></a>

## Installer le Flatpak

1. Télécharge le fichier **.flatpak**, ouvre-le dans ta logithèque, par exemple Discover, puis choisis **Installer**. Flatpak doit être configuré sur ta distribution. [Configurer Flatpak](https://flatpak.org/setup/)
2. Tu peux aussi ouvrir un terminal dans le dossier du téléchargement. Pour cet exemple, renomme le fichier en `VapiCore.flatpak`, puis exécute :

   ```sh
   flatpak install --user ./VapiCore.flatpak
   flatpak run xyz.vapicore.VapiCore
   ```

3. VapiCore apparaît ensuite dans le menu des applications. Si Flatpak signale que **Freedesktop Platform** est introuvable, configure le dépôt recommandé pour ta distribution sur le site de Flatpak et réessaie. L’installation de cet environnement peut nécessiter un accès Internet. [Paquets Flatpak](https://docs.flatpak.org/en/latest/single-file-bundles.html)

**Mettre à jour un paquet téléchargé.** La notification de mise à jour permet d’ouvrir le téléchargement du nouveau paquet. Ouvre-le dans ta logithèque. Pour le remplacer depuis le terminal, quitte complètement VapiCore, puis lance `flatpak install --user --reinstall ./VapiCore.flatpak` avec le nouveau fichier. Rouvre ton dossier de données habituel.

**Le paquet est-il installé ?** Vérifie l’installation avec `flatpak info xyz.vapicore.VapiCore`. Si l’entrée du menu ne fonctionne pas, lance `flatpak run xyz.vapicore.VapiCore` dans un terminal et relève le premier message qui empêche le démarrage.

<a name="appimage"></a>

## Lancer l’AppImage

1. Place le fichier **.AppImage** à son emplacement définitif, par exemple dans un dossier « Applications » de ton dossier personnel.
2. Dans les propriétés du fichier, autorise son exécution comme programme, puis double-clique dessus. Pour le lancer depuis le terminal, renomme-le en `VapiCore.AppImage`, puis saisis ces commandes dans son dossier :

   ```sh
   chmod u+x ./VapiCore.AppImage
   ./VapiCore.AppImage
   ```

3. Pour ajouter un raccourci, ouvre **Paramètres → Apparence → Menu des applications** dans VapiCore et choisis **Créer l’entrée du menu**. Si tu déplaces le fichier, lance-le depuis son nouvel emplacement et choisis **Réécrire l’entrée du menu**.

**Aucune fenêtre ne s’ouvre ?** Lance l’AppImage dans le terminal pour lire l’erreur. En cas de refus de permission, vérifie le droit d’exécution et essaie un dossier du disque interne. Si le message mentionne `libfuse.so.2` ou FUSE, suis les instructions propres à ta distribution. Tu peux également utiliser le Flatpak. [Aide AppImage pour FUSE](https://docs.appimage.org/user-guide/troubleshooting/fuse.html)

<a name="tar"></a>

## Extraire l’archive TAR.GZ

Extrais tout le contenu du **.tar.gz** dans un dossier accessible en écriture. Ouvre le dossier du programme extrait et lance **VapiCore**. Depuis un terminal ouvert dans ce dossier, saisis `./VapiCore`. Laisse les fichiers fournis à côté de l’exécutable. Tu peux ajouter l’entrée au menu comme pour l’AppImage.

<a name="portable"></a>

## Utiliser le ZIP portable sur une clé USB

Extrais l’archive entière sur un support accessible en écriture. Pour x64, lance `VapiCore/Linux-x64/VapiCore.AppImage`. La configuration crée **VapiCore_Data** dans le dossier VapiCore principal, à côté du dossier du programme. Emporte le dossier principal entier et quitte complètement l’application avant d’éjecter la clé. Si le support interdit l’exécution, lance VapiCore depuis le disque interne et sélectionne le dossier de données de la clé. [Choisir le dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees#location)

<a name="source"></a>

## Compiler VapiCore à partir du code source

Télécharge le code source de la version souhaitée depuis le [projet VapiCore sur GitHub](https://github.com/xXSunfaceXx/VapiCore) et décompresse-le. Ouvre un terminal dans le dossier contenant `BUILDING.md`. Ce fichier indique les outils nécessaires.

La première commande vérifie les prérequis sans rien installer. La deuxième propose d’installer les paquets système manquants après confirmation, puis crée le paquet. Si les outils système sont déjà installés, tu peux omettre `--install`.

```sh
bash build-linux.sh appimage --check
bash build-linux.sh appimage --install
```

Pour un autre format, remplace `appimage` dans les deux commandes par `flatpak`, `tar` pour une archive TAR.GZ ou `portable` pour un ZIP portable.

La compilation nécessite une connexion Internet pour télécharger les dépendances. Tu trouveras le paquet dans `out/`. Les versions compilées localement ne reçoivent pas les mises à jour officielles de l’application. Pour changer de version, répète ces étapes avec le nouveau code source.

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)
