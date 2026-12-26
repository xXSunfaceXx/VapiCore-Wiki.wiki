# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="28" height="28" alt=""> Réseau, ATF & mises à jour

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Personnaliser

Les données locales restent utilisables hors ligne. Autorisez Internet pour ATF, les liens externes et la recherche de mises à jour.

<a name="permission"></a>

## Autoriser Internet

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="20" height="20" alt=""> **Autoriser les connexions & bouton du bas**

L’interrupteur et l’icône Internet en bas à droite commandent la même autorisation. Elle concerne VapiCore, pas toute la connexion de l’ordinateur. Hors ligne, vos recettes, ingrédients et statistiques enregistrés restent utilisables.

<a name="atf"></a>

## Actualiser le catalogue ATF

Le nombre d’entrées et les dates indiquent votre état local. Catalogue et statistiques peuvent avoir été actualisés à des moments différents. Les données incluses sont disponibles avant toute actualisation personnelle. La date des statistiques change uniquement si VapiCore importe au moins une statistique et met à jour toutes les statistiques demandées.

Pour actualiser les données ATF d’un arôme, ouvrez « Statistiques de l’ingrédient » dans son menu contextuel. Dans l’onglet « Courbes ATF », cliquez sur « Actualiser les statistiques ». L’arôme doit être associé à ATF et l’accès à Internet autorisé. Certaines fiches ATF ne contiennent pas de statistiques exploitables.

**Arômes & fabricants**

Actualise le catalogue public et ajoute de nouveaux arômes et fabricants. Cela n’ajoute pas automatiquement d’arômes à votre stock personnel. Vous pouvez ensuite les choisir dans le catalogue.

**Statistiques : mes ingrédients**

Charge les statistiques ATF des arômes associés de votre liste. Cela réduit les requêtes par rapport au catalogue complet. Les arômes sans correspondance ATF unique sont signalés.

**Statistiques : catalogue complet**

Charge les statistiques de tous les arômes du catalogue local. Ce choix remplace Mes ingrédients comme périmètre. Il peut prendre environ 20 à 30 minutes car les requêtes sont espacées. Les statistiques enregistrées sont consultables hors ligne.

**Actualiser & annuler**

Choisissez au moins un périmètre puis Actualiser. Tous les choix sont désactivés au départ. Catalogue et un périmètre statistique peuvent être actualisés ensemble. Le bas affiche progression et résultat. Annuler arrête le chargement en conservant les entrées déjà enregistrées.

<a name="updates"></a>

## Mettre VapiCore à jour

La méthode dépend de l’édition installée. Sans service de mise à jour, cette vue ne peut pas lancer une installation. Après une erreur, lisez le message et rechargez l’état avant de répéter une installation au résultat incertain.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="20" height="20" alt=""> **Rechercher des mises à jour**

Choisissez Désactivé, quotidien, hebdomadaire ou mensuel. Rechercher maintenant lance une vérification ponctuelle. L’accès Internet et un service de mise à jour pour cette édition sont nécessaires.

**Source des mises à jour**

Le mode automatique consulte d’abord GitHub. Si GitHub est temporairement indisponible, VapiCore essaie le miroir GitLab configuré. Sélectionnez un fournisseur pour limiter la recherche à cette source. Si un fournisseur signale trop de requêtes, celles des autres appareils qui partagent votre adresse IP publique peuvent aussi compter. Choisissez l’autre source ou réessayez plus tard. Si un délai s’affiche en bas de la fenêtre, il s’applique au fournisseur concerné.

**Avis, téléchargement & installation**

Ouvrez l’avis de mise à jour dans la barre du bas. Le téléchargement conserve vos saisies. Si l’option « Redémarrer et installer » est proposée, enregistrez ce que vous souhaitez conserver avant de la sélectionner. Au redémarrage, les saisies non enregistrées seront perdues dans toutes les fenêtres.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Flatpak avec service de mise à jour**

Cliquez sur la cloche en bas de la fenêtre et choisissez « Télécharger dans le navigateur ». VapiCore vérifie uniquement les informations de mise à jour. Une fois le téléchargement terminé, enregistrez votre travail et quittez VapiCore. Ouvrez le fichier .flatpak téléchargé et confirmez la mise à jour dans le programme d’installation du système.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Archive Linux (.tar.gz)**

Cliquez sur la cloche en bas de la fenêtre et choisissez « Enregistrer l’archive sous… ». VapiCore télécharge et vérifie l’archive. Choisissez un dossier et confirmez le nom du fichier. Enregistrez votre travail et quittez VapiCore. Extrayez le fichier .tar.gz dans un nouveau dossier et lancez VapiCore depuis ce dossier. Si vous utilisez une entrée de menu, recréez-la depuis la nouvelle copie. Conservez votre dossier de base de données.

**Annuler**

Pendant que VapiCore recherche, télécharge ou vérifie une mise à jour, cliquez sur « Annuler » dans les paramètres ou en bas de la fenêtre pour arrêter l’opération. Annulez le téléchargement du fichier Flatpak dans le navigateur. Le bouton « Annuler » ne peut pas interrompre une installation en cours.

## Chapitres associés

- [Stock, statistiques & carte des arômes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Stock-statistiques-carte-des-aromes)
- [Gérer les fabricants](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Gerer-les-fabricants)
- [Debug & diagnostic](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Debug-diagnostic)
- [Sauvegardes & restauration](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Netzwerk-ATF-App-Updates) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Network-ATF-app-updates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reseau-ATF-mises-a-jour) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Red-ATF-actualizaciones)
