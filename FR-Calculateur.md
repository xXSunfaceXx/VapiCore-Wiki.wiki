# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Rechner.png" width="28" height="28" alt=""> Calculateur

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Ingrédients & mélanges

Le calculateur permet de créer une recette, de calculer les quantités et de choisir si l’enregistrement conserve seulement la formule ou aussi une préparation.

<a name="start"></a>

## Calculer une recette

1. Saisissez le volume cible en ml et la concentration en nicotine souhaitée. Réglez le ratio PG/VG cible dans les champs de pourcentage des lignes PG et VG.
2. Choisissez les bases nécessaires dans votre liste d’ingrédients. Ajoutez des lignes d’arômes avec plus, sélectionnez chaque arôme et saisissez son pourcentage.
3. Vérifiez la ligne des totaux et les messages éventuels de la barre inférieure. Nommez la recette et ajoutez si nécessaire note, jours de maturation, catégories, tags et commentaires.
4. Laissez les options de préparation désactivées pour enregistrer seulement la formule. Activez l’option appropriée pour enregistrer une préparation, puis cliquez sur la disquette.

<a name="targets"></a>

## Mélange cible & ratio du support

**Quantité (ml)**

Le volume cible est le volume total de liquide fini souhaité. Sa modification adapte les quantités sans changer les pourcentages d’arôme. En mode prémix, il reste le volume du liquide fini à obtenir ensuite.

**Nicotine (mg/ml)**

Indiquez la concentration souhaitée pour le liquide fini. Si la base nicotinée choisie est trop peu concentrée ou si elle apporte trop de PG ou de VG pour le mélange souhaité, le calculateur la signale en rouge et affiche 0 ml pour cette base. Un message en bas de la fenêtre vous invite à choisir une base adaptée. En mode « Base nicotinée seule », le champ est verrouillé et le mélange détermine la concentration finale.

**Champs de pourcentage PG & VG**

Ces champs fixent le ratio cible de tout le liquide. Ils n’indiquent pas les quantités individuelles de PG et de VG purs à ajouter. Le calculateur tient compte du support présent dans les arômes et les bases nicotinées, puis calcule le complément.

<a name="recipe-data"></a>

## Nom & informations de recette

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/recipe-name.png" width="20" height="20" alt=""> **Nom de recette**

Un nom est nécessaire pour enregistrer. Garder le nom d’une recette ouverte modifie cette entrée. Un nouveau nom enregistre une nouvelle recette. Pour seulement renommer une entrée, utilisez l’action correspondante dans la liste.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/search.png" width="20" height="20" alt=""> **Loupe du nom de recette**

La loupe ouvre votre liste de recettes avec recherche. Choisissez une recette pour la charger dans le calculateur. Le remplacement d’un brouillon modifié peut nécessiter une confirmation. Vérifiez ensuite que tous les ingrédients nécessaires sont sélectionnés.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Note**

Les étoiles évaluent la recette, pas ses arômes individuels. Les étoiles entières et les demi-étoiles sont possibles. La note de recette peut aussi filtrer l’analyse dans la carte des arômes.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Jours de maturation**

Cette valeur appartient à la recette et fournit la durée de maturation lors d’une préparation. Saisir des jours ne crée ni liquide ni consommation de stock.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags & catégories d’arômes**

Séparez les tags par des virgules. Le menu des catégories permet plusieurs sélections. Ces affectations appartiennent à la recette et ne sont pas copiées automatiquement dans ses ingrédients.

<a name="ingredient-rows"></a>

## Choisir les ingrédients & leurs proportions

**Champ d’ingrédient**

Cliquez sur le champ d’une ligne. Recherchez un ingrédient et filtrez au besoin par type ou fabricant. La liste contient vos ingrédients personnels. L’entrée choisie affiche fabricant, nom et stock disponible. Pour les bases nicotinées, la liste et le champ affichent aussi la concentration de la base en mg/ml.

**Type**

Le type dépend de l’ingrédient choisi. Les lignes fixes de bases attendent le type correspondant. Dans une ligne ajoutée, choisissez un ingrédient autorisé, par exemple un arôme ou une autre base.

**% d’un ingrédient ajouté**

Saisissez la proportion de cet ingrédient dans le mélange cible. À 100 ml, 2 % correspondent à 2 ml. Effacer le pourcentage le remet à 0. Modifier une proportion de recette ne change pas les valeurs personnelles Single, recommandée ou maximale de l’ingrédient. Le calculateur signale les ingrédients manquants et les exclut de l’aperçu. Le volume total, le poids et les pourcentages reflètent les ingrédients restants. Si la base nicotinée manque, le total indique le taux de nicotine obtenu sans elle. Vérifiez à nouveau les valeurs après votre sélection.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Plus & croix**

Plus ajoute une ligne. La petite croix retire uniquement cette ligne du brouillon, pas l’ingrédient de votre liste. Les lignes fixes restent présentes selon le mode de mélange choisi.

<a name="columns"></a>

## Lire les colonnes calculées

**Arôme**

Cette colonne montre la contribution aromatique de chaque ligne au mélange cible. PG, VG, VPG et base nicotinée n’apportent pas d’arôme dans ce calcul et affichent un emplacement vide.

**mg/ml**

La valeur d’une ligne est sa contribution à la concentration en nicotine du mélange cible. Ce n’est pas la concentration du flacon de base choisi. Le total indique la concentration obtenue.

**PG % & VG %**

Les colonnes calculées montrent la contribution de chaque ingrédient au ratio PG/VG global. Elles incluent le PG ou la VG déjà apportés par les arômes ou les bases nicotinées.

**ml & g ou mg**

ml indique le volume calculé de la ligne. Le poids provient de ce volume et de la densité de l’ingrédient choisi. Choisissez l’unité globale g ou mg et l’arrondi d’affichage dans les valeurs par défaut.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Totaux & coût**

La ligne des totaux réunit volume, poids, arôme, nicotine et proportions du support. Le coût utilise les prix enregistrés. Le signe ≥ indique que seuls les coûts connus sont inclus. Sans informations suffisantes, aucun prix ne peut être affiché.

<a name="special-modes"></a>

## Modes de mélange particuliers

Base nicotinée seule et Uniquement avec base VPG s’excluent mutuellement. Aucun des deux n’est disponible en mode prémix. Vérifiez les lignes supplémentaires incompatibles et retirez-les si nécessaire avant d’enregistrer.

**Base nicotinée seule**

Ce mode utilise des arômes et une base nicotinée sans ajout de PG, VG ou VPG. La base complète le volume cible restant. La concentration et le ratio du support résultent du mélange. Le mode VPG est alors désactivé.

**Uniquement avec base VPG**

La base VPG choisie complète le volume cible restant. Le ratio PG/VG réel résulte de tous les ingrédients. Désactiver ce mode retire sa sélection VPG dédiée. Un ingrédient VPG ajouté volontairement sur une ligne normale reste distinct.

<a name="premix"></a>

## Calculer un prémix

Une formule de prémix et son stock préparé sont deux choses différentes. Préparer un prémix enregistre du stock de concentré. Un prémix ne démarre pas de maturation de liquide. Le liquide fini est créé lors du mélange ultérieur depuis ce prémix.

**Mode prémix**

Le mode prémix calcule le concentré pour le volume final de liquide indiqué. Il ne complète pas ce volume avec du PG et de la VG. Pour 100 ml cibles et 10 % d’arôme au total, les arômes représentent donc 10 ml de concentré.

**Autoriser la nicotine**

Un prémix sans nicotine contient uniquement des arômes. Le champ de nicotine du mélange cible est alors grisé. Activez cette option pour saisir la concentration souhaitée et choisir une base nicotinée. Lors d’un mélange ultérieur à partir du stock de prémix, le calculateur tient compte de la composition du lot préparé.

<a name="production"></a>

## Enregistrer, préparer & utiliser le stock

Avec la gestion des flacons, les quantités sont prises dans les flacons non vides selon leur ordre enregistré. Chaque nouvelle préparation reçoit un nouveau flacon de sortie. Si le stock est insuffisant, corrigez les quantités ou le stock avant la préparation.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Enregistrer la recette**

La disquette enregistre la recette actuelle. Si une option de préparation est active, la préparation correspondante fait partie de cet enregistrement. Vérifiez donc les interrupteurs avant d’enregistrer.

**Préparer un liquide & Préparer un prémix**

En mode prémix, activez « Préparer un prémix » avant d’enregistrer. Les ingrédients utilisés sont déduits et le concentré est ajouté au stock. En mode recette, vous pouvez aussi enregistrer la formule sans préparer de lot.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Démarrer la maturation**

Si la gestion automatique du stock est désactivée, le calculateur permet d’enregistrer un liquide et sa durée de maturation sans déduire les ingrédients du stock. Le prix affiché sert alors uniquement d’estimation. Si vous refaites le liquide depuis la liste des recettes, VapiCore enregistre les coûts connus des ingrédients choisis, même sans les déduire du stock. Cette option est désactivée en mode prémix.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Mélanger depuis le stock**

Sans gestion automatique du stock, cet interrupteur active explicitement sa consommation. L’application vérifie les quantités disponibles et déduit les ingrédients utilisés. Ce n’est pas une simple indication.

<a name="output-location"></a>

## Préparer un emplacement

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Rangement**

Si la gestion des flacons de recettes est activée, vous pouvez choisir un rangement avant de préparer le liquide. La liste indique le code et le nom de chaque rangement. Après votre choix, sa couleur et son code apparaissent à côté du nom de la recette.

**Position**

Après le choix du rangement, ajoutez une position courte si nécessaire. Rangement et position concernent la future préparation. Enregistrer seulement la recette ne les conserve pas dans la formule et ne crée pas de flacon.

<a name="notes"></a>

## Notes de recette & mise en forme

L’aperçu affiche les mises en forme prises en charge. Les programmes intégrés, les images externes et les contenus web actifs ne sont ni exécutés ni chargés. Une page web complète ne convient donc pas comme note de recette.

**Note de recette**

Cliquez dans un espace libre du champ de note pour écrire. Vous pouvez aussi y coller et modifier du texte. La note est enregistrée avec la recette.

**Bouton de mise en forme**

Le petit bouton en haut à droite ouvre ou ferme la barre d’outils. Sélectionnez le texte avant de modifier son format ou sa casse. La barre se superpose à la note sans déplacer le texte.

**Gras, italique & souligné**

Ces boutons mettent en forme le texte sélectionné. Plusieurs formats peuvent se combiner. Lors de la saisie normale, le raccourci habituel d’annulation permet d’annuler la dernière modification.

**Petit, normal, grand & casse**

Les trois tailles modifient la taille du texte sélectionné. Les boutons distincts de majuscules et de minuscules changent les lettres elles-mêmes. Normal rétablit la taille sans supprimer le texte.

**Liste & effacer la mise en forme**

Liste transforme le texte concerné en liste à puces. Effacer la mise en forme retire le format des caractères sélectionnés sans supprimer le texte.

**Éditeur HTML**

HTML ouvre le panneau droit avec le code en haut et un aperçu de même taille en dessous. Les modifications apparaissent immédiatement dans l’aperçu et font partie du brouillon de note. Fermer le panneau ne les annule pas. Enregistrez ensuite la recette pour les conserver.

<a name="rounding"></a>

## g, mg & affichage arrondi

Dans Paramètres, Valeurs par défaut, Précision du calcul, choisissez g ou mg et le calcul exact, l’arrondi supérieur ou inférieur. Le calcul exact affiche jusqu’à trois décimales en g ou des mg entiers. Les millilitres affichent jusqu’à deux décimales.

Les arrondis utilisent des pas de 0,1 g ou 100 mg et de 0,1 ml. Par exemple, 43,888 g s’arrondit à 43,90 g par excès et à 43,80 g par défaut. En mg, cela donne 43 900 mg et 43 800 mg.

L’arrondi modifie seulement l’affichage. Les calculs, préparations enregistrées et déductions du stock utilisent toujours les quantités calculées. Les totaux reposent aussi sur les valeurs non arrondies. Doser des quantités arrondies peut donc créer de petits écarts avec le stock enregistré.

<a name="reset-validation"></a>

## Réinitialisation & saisies incomplètes

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Réinitialiser la liste**

Après confirmation, Réinitialiser démarre une recette vide avec vos valeurs par défaut actuelles. Les recettes et ingrédients enregistrés ne sont pas supprimés.

**Nom de recette manquant**

Enregistrer sans nom met le champ en évidence. Continuer dans un autre champ retire ce signalement temporaire. Un nom reste nécessaire pour réussir l’enregistrement.

**Cible impossible ou ingrédient manquant**

Vérifiez la concentration cible, le ratio du support, la somme des pourcentages et les ingrédients sélectionnés. Un pourcentage affiché ne remplace pas le choix d’un ingrédient. Si un ingrédient a changé entre-temps, rechargez les données et vérifiez le calcul avant la préparation.

## Chapitres associés

- [Gérer les ingrédients](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Gerer-les-ingredients)
- [Calculateur de base](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur-de-base)
- [Interface & tableaux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Interface-tableaux)
- [Principes de base](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Principes-de-base)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador)
