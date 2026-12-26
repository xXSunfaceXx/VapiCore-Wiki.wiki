# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Aide technique

Choisis ton système pour installer l’application. Si VapiCore est déjà configuré, tu peux accéder directement au problème rencontré.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| Système | Paquets et rubriques |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS)** | [DMG universel · Apple Silicon et Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS#install) |
| **[Résoudre un problème](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Depannage)** | Dossier de données introuvable · Enregistrement impossible · Clé de sécurité · Rapport de diagnostic |

Sous **Releases → Assets**, choisis le paquet correspondant à ton système.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Questions fréquentes

### Comment choisir un autre dossier de données ?

Choisissez un autre dossier valide ou un dossier vide pour un nouveau profil. Lisez la question en bas et confirmez Changer et redémarrer. Les données actuelles ne sont ni déplacées ni fusionnées.

[Comprendre l’emplacement](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees#location)

### Comment ouvrir une sauvegarde ZIP ?

Pour ouvrir la sauvegarde, extrayez tout le ZIP dans un dossier vide. Dans l’assistant de configuration, cliquez sur « Importer une base de données existante » et choisissez la base extraite. Vos icônes de catégorie et vos fichiers de langue importés sont inclus. L’assistant de configuration peut importer une base de données jusqu’à 1 Gio.

[Créer & choisir des sauvegardes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration#create)

### Ma carte OpenPGP est détectée. Comment ajouter sa clé publique ?

GnuPG a besoin du certificat public de la carte sur chaque ordinateur. Saisissez le code PIN dans la fenêtre de GnuPG ou sur le lecteur de carte. Insérez la carte et lancez la vérification des appareils. Si le certificat manque, choisissez « Choisir le fichier de clé publique » et ouvrez le fichier public de votre sauvegarde de carte (souvent .asc). PureBoot permet aussi de l’exporter depuis le menu de démarrage. VapiCore vérifie qu’il correspond à la carte. Confirmez avec « Importer » pour l’ajouter au trousseau GnuPG de cet ordinateur. Sur un nouvel ordinateur, choisissez « Vérifier la clé » si le certificat accompagne la base. Sous Windows, installez GnuPG, par exemple avec Gpg4win. Vérifiez la carte avec gpg --card-status. Si elle manque, débranchez les autres clés et fermez les applications qui utilisent le lecteur.

[Clé matérielle & fichier clé](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire#factor)

### Comment retirer une seule de mes clés supplémentaires ?

Dans Protection supplémentaire, choisissez le retrait des clés. Si vous avez plusieurs clés, cochez uniquement celles à retirer. Saisissez le mot de passe de la base et confirmez. VapiCore vérifie les clés que vous gardez. Sélectionnez le fichier clé existant ou validez la demande de chaque appareil. La clé retirée n’est pas nécessaire. Votre mot de passe, les réglages TOTP et le fichier clé sur le disque restent inchangés.

[Clé matérielle & fichier clé](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire#factor)

### Comment créer un rapport de diagnostic ?

Cliquez sur Créer un rapport. Il présente notamment version, système, réglages techniques et événements résumés. Relisez-le avant de le partager.

[Partager un diagnostic](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Debug-diagnostic#report)

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel)
