# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Aromakarte.png" width="28" height="28" alt=""> Carte des arômes

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Analyser

Explorez les arômes associés dans vos recettes enregistrées. La carte analyse ces associations, pas les volumes achetés ni les recettes ATF non importées.

<a name="start"></a>

## Charger une vue

**Activer la carte des arômes**

La fonction est désactivée au départ. Activez-la pendant la configuration ou dans Stock et statistiques. Ouvrez ensuite « Carte » dans le menu principal.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-aroma-map.png" width="20" height="20" alt=""> **Rechercher & ouvrir dans la carte**

Choisissez un arôme par recherche, type et fabricant. L’action contextuelle d’un ingrédient ouvre aussi directement sa carte. La vue montre cet arôme et les partenaires de ses recettes. Les arômes sans lien sont masqués.

**Tous**

Analyse toutes les recettes enregistrées correspondant aux filtres. Aucun nouveau téléchargement ATF n’a lieu. Une très grande vue graphique demande d’abord confirmation en bas.

**Compteurs de recettes & d’arômes**

Les compteurs indiquent les recettes et arômes de la sélection. Filtres et focus peuvent réduire ces nombres. Les lignes d’une page ne représentent pas le total des arômes analysés.

<a name="filters"></a>

## Filtrer les recettes communes

**Recettes à partir de**

Nombre minimal de recettes communes par paire. Avec un arôme choisi, 4 conserve les partenaires partageant au moins quatre recettes. Zéro affiche tout. La valeur est appliquée en quittant le champ ou avec Entrée.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Note de recette**

Choisissez une note minimale. Trois étoiles inclut les recettes notées au moins trois étoiles. Sans restriction, les recettes non notées comptent aussi. La note des arômes eux-mêmes n’est pas filtrée.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Étiquettes**

Filtre les étiquettes des recettes. Avec plusieurs choix, une recette peut posséder l’une de ces étiquettes. Note, catégories et autres filtres restent appliqués ensemble.

**Bases**

Activez séparément PG, VG, VPG et nicotine dans le menu. Tous sont désactivés au départ. Les types activés incluent les bases présentes dans les recettes analysées.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Catégorie & catégorie de recette**

Catégorie ouvre le panneau de filtres. Les catégories de recette choisissent les recettes analysées. Plusieurs catégories sélectionnées dans cette liste sont des alternatives.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Catégorie aromatique**

La seconde liste limite les arômes visibles selon leurs propres catégories. Catégories de recette et d’arôme sont différentes et combinables. Aucun choix signifie aucune restriction de catégorie.

**Partenaires d’autres catégories**

Sous les catégories aromatiques, disponible seulement si l’une est choisie. Inclut les arômes directement liés d’autres catégories. Les autres filtres de recettes restent actifs.

<a name="combine"></a>

## Étudier plusieurs arômes ensemble

Avec une combinaison, le minimum compte les recettes contenant toute la sélection. Exemple : A et B choisis, minimum 3. C apparaît si au moins trois recettes contiennent A, B et C. Des recettes séparées A avec C et B avec C ne suffisent pas.

**Combinaison & recherche**

Ouvre la sélection dans le panneau. Recherchez par arôme ou fabricant et activez les choix souhaités. Le compteur indique la taille de la sélection.

**Afficher & retirer de la sélection**

Afficher ne conserve que les recettes contenant tous les arômes choisis ensemble. Retirez-en un pour élargir la recherche. Ils forment le centre, entouré de leurs partenaires communs.

<a name="exclude"></a>

## Exclure certains arômes

**Exclure des arômes & Exclus**

Ouvrez le filtre d’exclusion, cherchez l’arôme et activez Exclus. Ici, actif signifie masquer. Vous pouvez ainsi retirer les édulcorants fréquents de l’affichage sans supprimer ingrédients ni recettes.

**Tout activer & tout désactiver**

Tout activer retire toutes les exclusions. Tout désactiver exclut les arômes disponibles. Les actions dépassent les seuls résultats visibles. Retirez les arômes exclus d’une combinaison en préparation.

<a name="views"></a>

## 2D, 3D & tableau

**2D**

La vue initiale dispose des points colorés en cercle plat. Noms et abréviations de fabricants distinguent les arômes. Faites glisser pour déplacer, utilisez la molette pour zoomer.

**3D**

Affiche la sphère avec des symboles colorés. Faites glisser pour déplacer et avec le bouton droit pour tourner. Les flèches tournent aussi la carte focalisée. Les grandes vues peuvent demander beaucoup de mémoire et de calcul.

**Tableau**

Analyse tous les arômes correspondants sans graphique spatial. Triez par arôme, fabricant, recettes ou partenaires selon les colonnes. Les pages limitent seulement les lignes visibles. Avec un centre, la colonne compte les recettes communes avec lui.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Agrandir, réduire, ajuster & réinitialiser**

Plus et Moins changent le zoom. Ajuster affiche la carte dans l’espace disponible. Réinitialiser restaure la disposition initiale. Ces commandes ne suppriment pas de recettes et ne remplacent pas les filtres.

**Couleurs, tailles & nombres**

Les niveaux montrent l’usage dans la vue actuelle. Tous met en avant les liens. Avec un centre, l’usage commun avec cet arôme compte, avec une combinaison, celui de toute la sélection. La fréquence n’est pas une note de qualité.

<a name="details"></a>

## Voir les recettes derrière un lien

Pour de très grandes collections, commencez par un arôme ou le tableau. Même la 2D demande de la mémoire avec beaucoup de liens. Une grande carte peut être rechargée à la prochaine ouverture. Recettes et exclusions restent inchangées.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-info.png" width="20" height="20" alt=""> **Cliquer un arôme ou ouvrir les détails**

Ouvre les recettes et notes dans le panneau. Pour un lien ou un partenaire, les recettes concernent la sélection commune. Les longues listes sont paginées.

**Placer au centre & Retour**

Placer au centre reconstruit la vue autour de cet arôme et ses partenaires. Les arômes inutiles de l’ancienne vue ne restent pas affichés. La petite flèche revient à la sélection précédente.

**Ajouter à la combinaison**

Avec une combinaison active, ajoutez un arôme consulté. Tous les arômes devront alors être présents dans les mêmes recettes. S’il ne reste rien, réduisez la sélection ou les filtres.

## Chapitres associés

- [Recettes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Recettes)
- [Statistiques](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Statistiques)
- [Catalogue ATF & statistiques d’arômes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Catalogue-ATF-statistiques-daromes)
- [Import, export & modèles](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Import-export-modeles)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Aromakarte) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Flavor-map) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Carte-des-aromes) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Mapa-de-aromas)
