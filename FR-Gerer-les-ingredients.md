# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Zutaten.png" width="28" height="28" alt=""> Gérer les ingrédients

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Ingrédients & mélanges

La liste des ingrédients est votre réserve personnelle. Elle contient les données des produits utilisées pour calculer volumes, poids, coûts et consommation du stock. Par défaut, seules les colonnes PG/VG, densité et URL ATF sont masquées. Le menu des colonnes permet de choisir les colonnes visibles et leur ordre. Vos réglages sont conservés.

<a name="add"></a>

## Ajouter ou importer un ingrédient

1. Le bouton plus ouvre un nouvel ingrédient. Vous pouvez aussi utiliser Importer pour charger un fichier pris en charge. Les arômes du catalogue peuvent rejoindre vos ingrédients depuis la liste d’achats.
2. Saisissez le nom et le fabricant, puis choisissez le bon type. Vérifiez la composition et complétez le prix, le stock ou les commentaires souhaités.
3. Enregistrez l’ingrédient. Détails affiche ses informations sans les modifier. Utilisez Modifier dans le menu contextuel pour les changer ensuite. Après l’ajout, le formulaire se vide pour la saisie de l’ingrédient suivant.

<a name="identity"></a>

## Nom, fabricant & classement

**Nom & fabricant**

Les deux champs identifient l’ingrédient. Choisissez un fabricant dans la liste avec recherche ou saisissez le vôtre. Une correspondance ATF unique nécessite un fabricant et un nom d’arôme conformes au catalogue.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Note**

Attribuez des étoiles entières ou des demi-étoiles. Aucune étoile signifie non noté. Cette note appartient à l’ingrédient et ne modifie pas celle des recettes qui le contiennent.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Catégories d’arômes**

Choisissez une ou plusieurs catégories avec les interrupteurs. Leurs symboles et noms facilitent le classement et le filtrage des ingrédients. Gérez vos catégories personnelles dans l’espace des catégories.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags**

Séparez les mots-clés libres par des virgules. Les tags complètent les catégories, par exemple avec une gamme de produits ou un terme de classement personnel.

<a name="types"></a>

## Choisir le bon type

**Arôme**

Pour les produits aromatiques. Ce type propose vos dosages et durées de maturation et peut disposer de statistiques ATF. Les nouveaux arômes utilisent initialement le PG comme support, modifiable si nécessaire.

**Nicotine**

Pour une base nicotinée avec sa concentration réelle en mg/ml et son ratio PG/VG. Le nom du type ne signifie pas que l’ingrédient contient de la nicotine pure.

**PG, VG & VPG**

PG désigne le propylène glycol pur et VG la glycérine végétale pure. VPG est une base prémélangée sans nicotine dont vous saisissez le ratio PG/VG. Ces types ne comptent pas comme arômes.

<a name="composition"></a>

## Composition & poids

**PG % & VG %**

Saisissez le ratio du support du produit. La modification d’un pourcentage complète l’autre pour atteindre 100 %. Ce ratio est fixe pour les types PG et VG purs.

**Nicotine (mg/ml)**

Ce champ apparaît pour le type Nicotine. Il décrit la concentration de la base achetée ou créée, pas celle souhaitée pour le liquide final.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/density-rho.png" width="20" height="20" alt=""> **Densité (g/ml)**

La densité indique combien pèse un millilitre de cet ingrédient. VapiCore renseigne la valeur par défaut à la création et recalcule la densité si vous changez le type, le rapport PG/VG ou la concentration en nicotine. Si vous connaissez la densité de votre produit, vous pouvez la saisir ici.

<a name="dosage"></a>

## Valeurs personnelles & statistiques ATF

Les courbes indiquent la fréquence d’utilisation de chaque dosage. Les données proviennent de vos recettes enregistrées dans « Mes courbes » et des recettes d’ATF dans « Courbes ATF ». Vos dosages personnels restent indépendants de ces données.

**Single %**

Votre pourcentage personnel pour l’arôme utilisé seul. C’est une référence personnelle, pas automatiquement la proportion de cet arôme dans chaque recette.

**Recommandé % & Max %**

Indiquez ici votre recommandation et votre maximum personnels. Les modifications de recettes et les mises à jour ATF ne remplacent pas ces valeurs par des pourcentages de recette.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Maturation en jours, de & à**

Le premier champ indique une durée de maturation. Le second ajoute une limite supérieure pour une plage. Cette donnée ne démarre aucun compte à rebours et reste distincte de la maturation d’un liquide préparé.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-atf.png" width="20" height="20" alt=""> **Valeurs ATF & statistiques de l’ingrédient**

Une correspondance unique dans le catalogue peut déjà renseigner les colonnes ATF. Faites un clic droit sur l’ingrédient et choisissez « Statistiques de l’ingrédient ». Consultez vos dosages dans « Mes courbes », même hors ligne. Si l’ingrédient est associé à ATF, vous pouvez actualiser les statistiques dans « Courbes ATF ».

<a name="stock"></a>

## Stock, alerte & rangement

**Stock (ml)**

À la création d’un ingrédient, saisissez la quantité dont vous disposez en ml. Si la gestion des flacons est activée et que la quantité est supérieure à zéro, l’enregistrement crée un premier flacon contenant cette quantité. Ajoutez les flacons suivants dans la gestion des flacons. Si elle est désactivée, vous pouvez modifier le stock total dans la fiche de l’ingrédient.

**Alerte de stock (ml)**

Ce seuil signale un stock bas. La mise en couleur du tableau dépend aussi de l’activation de la couleur d’alerte dans les paramètres. L’alerte ne commande aucun ingrédient automatiquement.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Rangement & position**

À la création de l’ingrédient, choisissez une boîte du gestionnaire de rangement. Vous pouvez ensuite saisir une position, par exemple A3. Si la gestion des flacons est activée, le premier flacon reprend cet emplacement. Si vous indiquez 0 ml, VapiCore le mémorise pour votre premier flacon.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-packages.png" width="20" height="20" alt=""> **Gestion des flacons**

Ouvrez-la depuis le menu contextuel pour ajouter, modifier ou ordonner les quantités individuelles. La consommation suit l’ordre de haut en bas. Le premier flacon non vide affiche automatiquement un point vert et Ouvert. Aucun interrupteur d’ouverture distinct n’est nécessaire.

<a name="prices"></a>

## Achats & calcul du prix

Les coûts du calculateur utilisent les millilitres nécessaires et le prix enregistré par ml. Un prix manquant peut rendre le coût affiché incomplet. La présence de stock ne fournit pas à elle seule un prix d’achat.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Coût & volume**

Saisissez le coût d’achat et le volume acheté en ml. Le prix/ml est calculé et actualisé pendant la saisie. Par exemple, 6 pour 30 ml donne 0,20 par ml.

**Date d’achat & vendeur**

Ces données facultatives décrivent votre achat. Le vendeur est distinct du fabricant de l’ingrédient. Elles ne modifient pas sa composition.

<a name="notes-links"></a>

## Commentaires & liens

**Commentaire**

Enregistrez ici du texte libre sur le produit, par exemple vos impressions ou sa provenance. Les commentaires d’ingrédients sont en texte simple. L’éditeur de mise en forme des notes de recette est un autre champ.

**URL ATF**

Ce lien identifie la page de l’arôme sur ATF pour récupérer ses statistiques. Il peut aussi relier un ingrédient ajouté manuellement. Utilisez le lien du bon arôme, pas celui d’une recette.

**URL de boutique**

Le lien de boutique indique une source d’achat. Il ne sert pas à la correspondance ATF et est enregistré séparément de l’URL ATF.

<a name="actions"></a>

## Filtres & actions contextuelles

La recherche et les filtres de type, fabricant, note, catégorie et rangement limitent votre liste. Combinez-les pour trouver, par exemple, les arômes d’un fabricant dans une boîte donnée. Les filtres ne changent ni stock ni affectations.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-edit.png" width="20" height="20" alt=""> **Modification groupée**

Sélectionnez plusieurs ingrédients et choisissez leur emplacement dans le menu contextuel. Si la gestion des flacons est activée, tous leurs flacons sont déplacés dans la boîte choisie et gardent leur position. Si un ingrédient n’a pas encore de flacon, cette boîte sera proposée à l’ajout du premier. Retirer la boîte efface aussi les positions. Vous pouvez également modifier les notes, les catégories et les prix en groupe. Sans gestion des flacons, vous pouvez ajuster directement le stock.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-shopping.png" width="20" height="20" alt=""> **Ajouter à la liste d’achats**

Ajoutez les ingrédients sélectionnés comme rappels d’achat. Cette action ne crée aucun stock. La liste d’achats sert ensuite à planifier ou enregistrer l’achat.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-aroma-map.png" width="20" height="20" alt=""> **Ouvrir dans la carte des arômes**

Lorsque la carte des arômes est activée, examinez directement un arôme et ses liens dans les recettes. La carte analyse vos recettes enregistrées.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="20" height="20" alt=""> **Importer & exporter**

Les outils du tableau ouvrent la fenêtre d’échange correspondante. Une sélection limite l’export à ces entrées. Vérifiez le format et la portée dans la fenêtre d’export. Les fichiers d’import pris en charge affichent d’abord un aperçu.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Supprimer & désélectionner**

Supprimer retire les entrées concernées après confirmation. Désélectionner retire uniquement les marques de sélection. Les préparations déjà enregistrées restent des enregistrements distincts.

## Chapitres associés

- [Principes de base](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Principes-de-base)
- [Interface & tableaux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Interface-tableaux)
- [Calculateur](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur)
- [Calculateur de base](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur-de-base)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Zutaten-verwalten) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Managing-ingredients) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Gerer-les-ingredients) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestionar-ingredientes)
