# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Aide technique

Choisis ton système pour installer l’application. Si VapiCore est déjà configuré, tu peux accéder directement au problème rencontré.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| Système | Paquets et rubriques |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS)** | [DMG · Apple Silicon / Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS#install) |
| **[Résoudre un problème](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Depannage)** | Dossier de données introuvable · Enregistrement impossible · Clé de sécurité · Rapport de diagnostic |

Les paquets publiés figurent sous **Releases → Assets**. Un dépôt GitHub privé renvoie une erreur 404 sans autorisation. Une liste vide sur GitLab signifie qu’aucun paquet n’y a encore été publié.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Questions fréquentes

### Comment choisir un autre dossier de données ?

Choisissez un autre dossier valide ou un dossier vide pour un nouveau profil. Lisez la question en bas et confirmez Changer et redémarrer. Les données actuelles ne sont ni déplacées ni fusionnées.

[Comprendre l’emplacement](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees#location)

### Comment ouvrir une sauvegarde ZIP ?

Pour ouvrir la sauvegarde, extrayez tout le ZIP dans un dossier vide. Dans l’assistant de configuration, cliquez sur « Importer une base de données existante » et choisissez la base extraite. Vos icônes de catégorie et vos fichiers de langue importés sont inclus. L’assistant de configuration peut importer une base de données jusqu’à 1 Gio.

[Créer & choisir des sauvegardes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration#create)

### Ma carte OpenPGP est détectée. Comment ajouter sa clé publique ?

Insérez la carte et lancez la vérification des appareils. Si VapiCore détecte la carte mais que sa clé publique manque, cliquez sur « Choisir le fichier de clé publique ». Vous trouverez ce fichier (souvent .asc) dans la sauvegarde de la carte. Avec PureBoot, vous pouvez exporter la clé publique actuelle depuis le menu de démarrage. VapiCore compare le fichier à la clé de chiffrement de la carte. Cliquez sur « Importer » pour enregistrer la clé publique correspondante dans le trousseau GnuPG de cet ordinateur. La confirmation du fichier utilise le thème de VapiCore. Poursuivez avec la carte sélectionnée. Si un code PIN est nécessaire, suivez les indications de GnuPG ou de votre lecteur de carte. Sur un nouvel ordinateur, vous pouvez aussi choisir le fichier lors du déverrouillage.

[Clé matérielle & fichier clé](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire#factor)

### Comment créer un rapport de diagnostic ?

Cliquez sur Créer un rapport. Il présente notamment version, système, réglages techniques et événements résumés. Relisez-le avant de le partager.

[Partager un diagnostic](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Debug-diagnostic#report)

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel)
