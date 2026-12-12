# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="28" height="28" alt=""> Import, export & modèles

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Données & aide

Transférez les listes d’arômes et recettes reconnues, ou utilisez un CSV conforme au modèle. Vérifiez toujours l’aperçu avant validation.

<a name="sources"></a>

## Choisir la source d’import

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="20" height="20" alt=""> **Importer**

Utilisez le bouton d’import dans Ingrédients ou Recettes. Choisissez la source dans le panneau. L’import crée des entrées, pas du liquide fabriqué.

**Fichier / modèle & Choisir un fichier**

Pour listes d’arômes et recettes ATF JSON/CSV, fichiers ELR/VCC reconnus, recettes VapiCore et modèles CSV remplis. Le format est détecté. Si plusieurs conviennent, choisissez le bon.

**Dossier de fichiers de recettes**

Choisissez un dossier de recettes reconnues pour l’import groupé. Vérifiez le résumé puis lancez l’import. Le pied de page affiche la progression. Ce mode ne remplace pas l’import individuel d’un modèle CSV personnel.

**Liens de recettes ATF**

Collez un lien de recette ATF publique par ligne numérotée. Faites défiler le champ horizontalement pour lire les liens longs, puis cliquez sur Importer. Internet doit être autorisé. Vérifiez ensuite les arômes et leur ajout aux ingrédients ou aux achats.

**Texte ELR & Coller**

Collez le texte de recette fourni par ELR, par exemple Markdown, BBCode, HTML ou texte simple. Coller lit le presse-papiers au clic. Chargez l’aperçu et vérifiez arômes et pourcentages.

**Image QR**

Dans Importer, choisissez Image QR et sélectionnez la carte enregistrée. Une carte d’ingrédient ouvre un aperçu de l’ingrédient. Une carte de recette ouvre un aperçu de la recette. Vérifiez les données et confirmez l’import.

<a name="preview"></a>

## Comprendre & valider l’aperçu

**Lus, Nouveaux, Existants, Doublons & Invalides**

Ces nombres distinguent les données lues des nouvelles entrées. Les ingrédients déjà possédés ne sont pas recréés et leur stock n’est pas ajouté une seconde fois. Des filtres peuvent néanmoins les masquer.

**Noms de recettes & homonymes**

Les recettes qui ont le même nom, les mêmes arômes et les mêmes pourcentages sont ignorées. Vos notes et votre durée de maturation sont conservées. Si une recette différente porte le même nom, renommez-la dans la ligne signalée ou désélectionnez-la. Lors de l’import d’un dossier, ces variantes sont renommées automatiquement.

**Sélectionner les arômes manquants**

La liste présente les arômes des recettes sélectionnées qui manquent à vos ingrédients. Un arôme qui y figure déjà, même à 0 ml, reste dans la recette importée.

**Importer aux ingrédients & ajouter aux achats**

Par défaut, les arômes manquants sélectionnés sont ajoutés à vos ingrédients lors de l’import d’une recette. Désactivez cette option pour enregistrer uniquement la recette. Vous pouvez aussi ajouter ces arômes à la liste de courses avec le second interrupteur.

**Exclure le stock**

Si un import fournisseur demande confirmation du stock avec la gestion des flacons active, importez les arômes sans leurs quantités externes. Le modèle CSV personnel dispose d’un parcours distinct pour les flacons initiaux.

**Valider, annuler & réessayer**

Valider enregistre la sélection vérifiée. L’aperçu seul ne change rien. Si l’import groupé est annulé, les fichiers déjà validés restent importés. Lisez le résultat et vérifiez les fichiers restants avant de recommencer.

<a name="templates"></a>

## Préparer ses propres tableaux

Enregistrez la feuille souhaitée en CSV UTF-8. Choisissez le bon séparateur dans le tableur, pas les espaces. Un en-tête comme Prix/ml doit rester dans une seule cellule. ODS, XLSX, listes libres et blocs calculés ne sont pas importés directement comme modèles.

1. Utilisez une ligne par ingrédient. Fabricant et nom sont obligatoires. Laissez vides les valeurs facultatives inconnues et retirez totaux ou titres intercalés.
2. Enregistrez en CSV. Ouvrez Ingrédients ou Recettes, puis Importer, Fichier / modèle et Choisir un fichier.
3. Vérifiez les nombres, colonnes ignorées, boîtes et éventuels flacons initiaux. Corrigez le fichier avant de valider l’import.

**Modèle & langue du modèle**

Ouvrez Modèles d’import dans les paramètres. Choisissez Ingrédients ou Recettes et la langue. L’explication montre exactement les en-têtes du CSV téléchargé. Les quatre langues fonctionnent indépendamment de celle de l’application.

**Télécharger le modèle CSV & Explication**

Téléchargez le modèle vide et remplissez-le, ou renommez exactement les colonnes existantes. Chaque en-tête occupe une cellule. Ouvrez Explication pour le parcours complet.

<a name="ingredient-columns"></a>

## Toutes les colonnes du modèle d’ingrédients

Single%, Recommandation% et Max% sont vos dosages personnels. Ne renommez une colonne de pourcentage que si elle a réellement ce sens. Densité, catégories aromatiques et statistiques ATF ne font pas partie du modèle actuel.

**Fabricant**

Abréviation ou nom complet du fabricant.

**Nom de l’arôme**

Nom de l’arôme ou de la base. Utilise le nom officiel de l’arôme pour la correspondance ATF.

**Type**

Arôme, PG, VG, VPG ou Nicotine. Vide signifie Arôme.

**Stock/ml**

Ton stock total disponible en ml, par exemple 10 ou 10 ml. Laisse vide si inconnu.

**Contenant**

Nom du contenant, 24 caractères maximum. Les affectations et nouveaux contenants sont affichés avant l’importation.

**Position**

Position dans le contenant, jusqu’à 6 lettres, chiffres ou traits d’union. Sans position, seul le contenant est attribué.

**Alerte-stock/ml**

Quantité en ml à partir de laquelle l’application signale un stock faible.

**Note**

Ta note personnelle sur l’ingrédient.

**Solo%**

Ton dosage en % lorsque cet arôme est utilisé seul.

**Max%**

Ton dosage maximal personnel pour cet arôme en %.

**Conseillé%**

Ton dosage conseillé pour cet arôme dans les mélanges, en %.

**Étoiles**

Ta note de 0 à 5. Les demi-étoiles sont possibles, par exemple 4,5.

**Jours de maturation**

Ta durée de maturation en jours entiers, par exemple 7.

**Prix/ml**

Prix pour 1 ml. Exemple : 3,50 pour 10 ml donne 0,35. Saisis le montant sans symbole monétaire.

**Date d’achat**

Date d’achat au format JJ.MM.AAAA, par exemple 23.11.2026.

**Vendeur**

Nom du vendeur chez qui tu as acheté l’ingrédient.

**URL de la boutique**

Adresse web du produit chez le vendeur.

**Étiquettes**

Sépare les étiquettes par des virgules.

**PG**

Part de PG de l’ingrédient en %. Pour le VPG et la nicotine, indique au moins PG ou VG.

**VG**

Part de VG de l’ingrédient en %. PG et VG totalisent 100. Une part manquante est complétée.

**Nicotine**

Teneur en nicotine en mg/ml, par exemple 20. À remplir uniquement pour le type Nicotine.

<a name="template-storage"></a>

## Rangement & correspondance ATF à l’import

**Affectation des boîtes dans l’aperçu**

Les noms de boîtes existants et uniques sont associés. Les inconnus apparaissent comme nouveaux et ne sont créés qu’à la validation. Vérifiez l’orthographe. Une position nécessite une boîte, mais l’inverse n’est pas obligatoire.

**Flacon initial**

Avec la gestion des flacons active, un stock positif crée un flacon par nouvel ingrédient, avec le volume total et son rangement. Aucune taille réelle de flacon n’est déduite. Un rangement nécessite ici un stock positif.

**Correspondances ATF uniques**

L’abréviation du fabricant et le nom ATF exact permettent la comparaison. Une correspondance unique ajoute le lien ATF. Sans correspondance, l’ingrédient conserve votre fabricant. Des noms proches ne sont pas automatiquement considérés identiques.

<a name="recipe-template"></a>

## Remplir le modèle de recettes

Chaque ligne décrit un arôme. Placez le nom et les informations communes au début du groupe. L’identifiant facultatif distingue les recettes homonymes. Les pourcentages concernent le liquide fini et ne sont pas ramenés à 100 % d’arômes. Excluez grammes calculés, millilitres, PG, VG et nicotine de ce modèle.

**Nom de la recette**

Nom de la recette.

**Fabricant**

Abréviation ou nom complet du fabricant.

**Nom de l’arôme**

Nom de l’arôme. Utilisez son nom officiel pour la correspondance ATF.

**Proportion**

Pourcentage d’arôme dans le liquide final.

**Jours de maturation**

Ta durée de maturation en jours entiers, par exemple 7.

**Note**

Votre note de recette. Les informations communes peuvent figurer dans la première ligne du groupe.

**Identifiant de recette**

Pour les recettes de même nom. Utilisez le même identifiant pour toutes les lignes d’une recette.

<a name="export"></a>

## Exporter arômes & recettes

Exporter ne publie rien sur ATF et ne vous y connecte pas. Pour une sauvegarde complète avec ingrédients, prix, rangements, stocks et paramètres, sauvegardez la base. Prémix et liquides finis ne sont pas des formules de recette interchangeables.

Pour copier directement une image QR, ouvrez le menu contextuel sur une seule ligne sélectionnée ou sur une ligne non sélectionnée. Pour copier une ligne parmi plusieurs lignes sélectionnées, annulez d’abord la sélection multiple. Si vous collez la carte en tant que fichier, elle porte le même nom que le PNG exporté.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/export.png" width="20" height="20" alt=""> **Tous ou sélection**

Pour les fichiers ATF, vous pouvez exporter toutes les entrées ou seulement les lignes sélectionnées.

**ATF JSON, CSV ou JSON + CSV**

Choisissez le format. JSON + CSV écrit les deux fichiers. Les listes ATF ne peuvent contenir que les arômes correctement associés. Consultez le nombre d’entrées omises.

**Stock, coûts & notes dans l’export d’arômes**

Ces trois informations facultatives sont désactivées au départ. Activez seulement les données personnelles à partager. L’export d’arômes n’est pas une sauvegarde complète.

**VapiCore JSON pour une recette**

Partage la formule aromatique avec les informations et notes de recette. Volume cible personnel, nicotine, PG/VG, stocks et flacons ne sont pas transmis comme fabrication.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **Générer, copier & enregistrer le QR**

Choisissez le format QR dans la fenêtre d’export et sélectionnez une seule ligne du tableau des recettes. Pour partager directement la recette, utilisez la commande de copie du QR dans son menu contextuel, puis collez la carte sous forme d’image. Sous le code figurent le nom de la recette et la liste numérotée des arômes avec leur fabricant et leur pourcentage. Le pourcentage total des arômes figure sous la liste. Cliquez sur la carte pour la copier. Une coche verte et le mot « Copié » apparaissent à côté du pointeur. Vous pouvez aussi enregistrer la carte au format PNG pour la partager. L’export QR omet les notes. Si la recette dépasse la capacité d’un code, utilisez l’export de fichier.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **Partager un ingrédient sous forme d’image QR**

La commande de copie du QR dans le menu contextuel de l’ingrédient copie sa carte avec son nom, son fabricant, son type et sa composition. Pour inclure le stock ou l’URL ATF, ouvrez le panneau d’export, choisissez le format QR et activez les champs voulus. Cliquez sur l’aperçu pour copier la carte ou enregistrez-la au format PNG.

## Chapitres associés

- [Recettes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Recettes)
- [Liste d’achats & achats](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Liste-dachats-achats)
- [Gestionnaire de rangement](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Gestionnaire-de-rangement)
- [Flacons & ordre de consommation](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Flacons-ordre-de-consommation)
- [Catalogue ATF & statistiques d’arômes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Catalogue-ATF-statistiques-daromes)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Import-Export-Vorlagen) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Import-export-templates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Import-export-modeles) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Importacion-exportacion-plantillas)
