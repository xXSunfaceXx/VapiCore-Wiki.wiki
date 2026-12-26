# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="28" height="28" alt=""> Sauvegardes & restauration

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Données & aide

Les sauvegardes conservent un état antérieur de la base. La restauration remplace l’état actuel par celui de la sauvegarde choisie.

<a name="create"></a>

## Créer & choisir des sauvegardes

Pour ouvrir la sauvegarde, extrayez tout le ZIP dans un dossier vide. Dans l’assistant de configuration, cliquez sur « Importer une base de données existante » et choisissez la base extraite. Vos icônes de catégorie et vos fichiers de langue importés sont inclus. L’assistant de configuration peut importer une base de données jusqu’à 1 Gio.

L’application conserve les sept sauvegardes gérées les plus récentes. De nouvelles sauvegardes peuvent remplacer les anciennes. Copiez aussi les états importants dans un autre lieu sûr. Si le changement de protection a été interrompu, VapiCore vérifie vos sauvegardes à la prochaine ouverture. Si vous avez désactivé le chiffrement et qu’un avertissement persiste, choisissez « Déchiffrer les sauvegardes avec l’ancien mot de passe » dans la section du mot de passe de la base. Saisissez votre ancien mot de passe.

**Créer un ZIP**

Choisissez un nom de fichier et un emplacement, par exemple sur une clé USB. Le ZIP contient la base dans son état actuel et les instructions dans README.txt. Après extraction, gardez la base et son éventuel fichier .access.json dans le même dossier. Une base chiffrée reste chiffrée.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="20" height="20" alt=""> **Sauvegardes automatiques**

Choisissez Désactivé, horaire, quotidien, hebdomadaire ou mensuel. Les nouvelles bases utilisent mensuel. Les sauvegardes automatiques nécessitent l’application ouverte et déverrouillée. Cela ne remplace pas une copie sur un autre support.

**Sauvegarder maintenant & actualiser**

Sauvegarder maintenant conserve l’état actuel même sans sauvegardes automatiques. Actualiser relit la liste. Sauvegarde disponible indique date, taille et chiffrement.

<a name="restore"></a>

## Restaurer ou supprimer

Ouvrez les sauvegardes avec une version compatible de VapiCore. Une ancienne version peut ne pas lire un format récent. Lors d’un changement de mot de passe ou clé, gardez les accès nécessaires aux anciennes copies externes. Si le message de récupération persiste après le redémarrage, fermez l’application et copiez tout le dossier de données. Travaillez sur des copies. Pour une sauvegarde SQLCipher ou SQLite, copiez un seul fichier candidat dans un dossier vide sous le nom Secours.db, avec le fichier associé à son facteur nommé Secours.db.access.json. Dans l’assistant d’un nouveau profil, sélectionnez ce fichier de base de données et ouvrez-le avec les identifiants de cette sauvegarde. Vérifiez le contenu avant de déplacer d’autres fichiers. En cas de doute sur le fichier associé ou pour un ancien conteneur chiffré, conservez tout et contactez l’assistance.

1. Choisissez la sauvegarde par sa date. Sauvegardez d’abord l’état actuel si nécessaire, car la restauration remplace les changements postérieurs.
2. Cliquez sur « Restaurer » et confirmez dans la barre du bas pour charger la sauvegarde. La restauration efface les saisies non enregistrées dans toutes les fenêtres. Si vous annulez, elles sont conservées. Après la restauration, déverrouillez à nouveau la base si elle est protégée. Si tu utilises une protection supplémentaire et que le fichier .access.json manque ou a changé, VapiCore s’arrête avant de remplacer la base. Garde l’application ouverte, remets le fichier .access.json de ta base actuelle à côté de celle-ci et réessaie.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Supprimer la sauvegarde choisie**

Supprimer concerne uniquement la sauvegarde choisie. Confirmez ou annulez la question en bas. Ce bouton ne peut pas supprimer la base active.

## Chapitres associés

- [Base & dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees)
- [Mot de passe & protection supplémentaire](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire)
- [Réinitialiser certaines données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reinitialiser-certaines-donnees)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion)
