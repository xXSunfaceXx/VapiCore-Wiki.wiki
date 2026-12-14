# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Basenrechner.png" width="28" height="28" alt=""> Calculateur de base

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Ingrédients & mélanges

Le calculateur de base mélange PG, VG, VPG et bases nicotinées pour obtenir un ingrédient de base. Vous pouvez fixer une cible ou saisir des quantités libres. Il ne crée ni recettes, ni prémix, ni liquides finis.

<a name="workflow"></a>

## Calculer & enregistrer une base

1. Saisissez un nom de base et un fabricant. Catégories et tags sont facultatifs. Le calcul est visible avant même de compléter ces champs obligatoires.
2. Décidez si vous utilisez le stock existant. Avec Utiliser le stock, choisissez de vrais ingrédients. Sans cette option, décrivez directement les sources par type, concentration et ratio PG/VG.
3. Laissez Saisie libre désactivée pour calculer les quantités selon un volume et une composition cibles. Activez-la pour définir vous-même les millilitres de chaque source.
4. Vérifiez le résultat et enregistrez avec la disquette. Le résultat apparaît comme ingrédient. Si Utiliser le stock est activé, les quantités sources sont consommées à ce moment.

<a name="target"></a>

## Mélange cible

**Quantité (ml)**

Le volume total souhaité de la base finale. Lorsque la saisie libre est désactivée, il détermine les quantités calculées de chaque source.

**Concentration (mg/ml)**

Pour une cible sans nicotine, choisissez uniquement du PG, de la VG ou une base VPG sans nicotine. Si vous choisissez une source nicotinée, indiquez un taux cible supérieur à 0 mg/ml. En mode quantités libres, le taux dépend des volumes utilisés.

**PG % & VG %**

Le ratio du support souhaité de la base. Modifier une valeur complète l’autre pour atteindre 100 %. Les sources disponibles doivent permettre ce ratio.

<a name="identity"></a>

## Nommer & classer le résultat

**Nom de la base**

Ce nom sera celui de l’ingrédient produit. Le champ est vide au départ et doit être rempli avant l’enregistrement. Un ingrédient existant de même identité doit correspondre à la nouvelle composition.

**Fabricant**

Choisissez un fabricant dans la liste avec recherche ou saisissez votre propre désignation. Avec le nom de la base, il identifie le résultat.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Catégories**

Les catégories choisies sont affectées à l’ingrédient produit. Plusieurs catégories sont possibles. Pour un résultat existant correspondant, elles sont conservées tant que vous ne les modifiez pas explicitement.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags**

Séparez les tags par des virgules. Ils appartiennent à l’ingrédient produit. Un ingrédient existant correspondant conserve ses tags sans modification explicite. Une saisie volontairement vidée les retire.

<a name="switches"></a>

## Combiner stock & saisie libre

Sans Utiliser le stock, aucun ingrédient existant n’est déduit. Définissez vous-même la composition des sources dans le tableau. Le résultat calculé peut néanmoins être enregistré comme ingrédient avec sa quantité.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Utiliser le stock**

Activez cette option pour utiliser des ingrédients de votre stock, même si la gestion automatique du stock est désactivée. Sélectionnez les ingrédients dans le tableau. Le calculateur reprend leur composition et leur densité. Les quantités utilisées sont déduites du stock au moment de l’enregistrement.

**Saisie libre**

Saisissez vous-même les ml de chaque source. Les champs cibles sont désactivés et le résultat calcule volume total, concentration et ratio PG/VG à partir de vos quantités. Ce mode fonctionne avec ou sans Utiliser le stock.

<a name="sources"></a>

## Modifier les lignes sources

**Type & ingrédient**

Sans utilisation du stock, choisissez directement le type Nicotine, PG, VG ou VPG. Avec le stock, le champ d’ingrédient ouvre la recherche avec filtres de type et fabricant. Le calculateur de base n’utilise pas d’arômes.

**mg/ml, PG % & VG %**

Ces valeurs décrivent chaque source, pas le résultat. Les sources décrites librement sont modifiables directement. PG et VG purs ont des proportions fixes. Les ingrédients du stock affichent leurs valeurs enregistrées sans modification libre.

**ml**

Avec Saisie libre, vous indiquez ici la quantité de chaque source. Sinon, la colonne affiche la quantité calculée pour le mélange cible sans modification directe. Au moins une source doit fournir une quantité positive.

**g ou mg**

Le poids est calculé à partir de la quantité et de la densité. Le stock utilise la densité enregistrée du produit, les sources libres un calcul selon vos densités par défaut et la composition. Unité et arrondi suivent les paramètres de précision.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Ajouter une source & croix**

Plus ajoute une ligne source, jusqu’à douze sources. La croix retire une ligne. Au moins une ligne reste présente. Retirer une ligne ne supprime pas d’ingrédient.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/original/overview.png" width="20" height="20" alt=""> **Hauteur des lignes & colonnes**

Ces outils adaptent l’affichage du tableau. Le menu des colonnes règle les colonnes visibles et leur ordre. Ces modifications ne changent pas les quantités sources.

<a name="result"></a>

## Résultat & enregistrement

Pour un mélange depuis le stock, les coûts connus des sources consommées sont pris en compte dans le résultat. Sans prix renseignés, l’application ne peut pas calculer un coût complet. Enregistrer une base n’est pas préparer une recette.

Si le même fabricant possède déjà un ingrédient de ce nom avec une composition différente, choisissez un autre nom de base. Le résultat ne peut pas être également une source consommée. Pour une cible impossible, vérifiez sources, concentration et ratio PG/VG ou passez en saisie libre.

**Résultat & base totale**

Le résultat indique le volume total, la concentration obtenue et le ratio PG/VG. La ligne des totaux ajoute le poids total. Vérifiez ces valeurs indépendamment d’un éventuel arrondi d’affichage.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Enregistrer comme ingrédient**

La disquette enregistre la base finale comme ingrédient ou ajoute du stock à un ingrédient existant correspondant sans ambiguïté. Nom, fabricant et composition doivent correspondre. Avec la gestion des flacons, un flacon de sortie est créé.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Réinitialiser**

Réinitialiser demande confirmation dans la barre inférieure. Après confirmation, toutes les saisies du calculateur de base sont effacées et les valeurs par défaut actuelles sont appliquées. Les ingrédients et mouvements de stock déjà enregistrés restent conservés.

## Chapitres associés

- [Gérer les ingrédients](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Gerer-les-ingredients)
- [Calculateur](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur)
- [Principes de base](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Principes-de-base)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Basenrechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Base-calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur-de-base) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador-de-bases)
