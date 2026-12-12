# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Mot de passe & protection supplémentaire

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Données & aide

Le mot de passe chiffre la base. TOTP protège l’accès dans l’application. Un fichier clé ou une clé matérielle compatible peut compléter le mot de passe de la base.

<a name="password"></a>

## Mot de passe de la base

Une modification confirmée reste appliquée même si vous annulez une étape suivante. Les anciennes copies hors de l’application conservent leur protection précédente. Consultez les avis sur les sauvegardes après un changement de mot de passe.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Activer le chiffrement & changer le mot de passe**

L’activation demande un nouveau mot de passe et sa confirmation. Le changement exige aussi le mot de passe actuel. Suivant applique la modification validée. Annuler abandonne la saisie. Utilisez un mot de passe long, unique et conservé en lieu sûr.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-decrypt.png" width="20" height="20" alt=""> **Retirer le chiffrement**

Ce choix rend la base non chiffrée. Il faut d’abord retirer TOTP et les clés supplémentaires actives. L’application guide les étapes nécessaires. Le mot de passe et une confirmation explicite sont requis.

<a name="totp"></a>

## Authentification & codes de récupération

TOTP n’est pas une clé de chiffrement supplémentaire pour une copie de la base. Un code de récupération ne remplace pas non plus un fichier clé ou une clé matérielle perdus.

1. Choisissez Configurer TOTP et confirmez votre mot de passe actuel. Remplacer un TOTP existant exige aussi son code actuel ou un code de récupération valide.
2. Scannez le QR code ou saisissez la clé de configuration dans votre application d’authentification. Dans VapiCore, saisissez le code actuel à six chiffres et cliquez sur Suivant.
3. Conservez les codes de récupération séparément et en lieu sûr. Confirmez leur sauvegarde et cliquez sur Activer TOTP. Le nouvel authentificateur prend alors effet. Chaque code de récupération ne sert qu’une fois.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/totp-authenticator.png" width="20" height="20" alt=""> **Modifier & désactiver TOTP**

Lors d’un changement, ouvrez la rubrique Explication pour savoir jusqu’à quand l’ancien authentificateur reste valide. Pour désactiver le TOTP, saisissez votre mot de passe et un code actuel ou de récupération.

<a name="factor"></a>

## Clé matérielle & fichier clé

La création du ZIP inclut automatiquement le fichier associé au déverrouillage. Conservez votre fichier clé personnel ou votre clé matérielle à part.

**Méthode & mot de passe actuel**

Ouvrez Clé matérielle et fichier clé dans la base déverrouillée. Saisissez le mot de passe actuel et choisissez la méthode à ajouter. Si vous ajoutez une clé FIDO2 ou une carte OpenPGP en plus du fichier clé, vous pourrez choisir entre ces méthodes au déverrouillage.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/keyfile.png" width="20" height="20" alt=""> **Créer ou choisir un fichier clé**

Activez Créer un fichier clé pour en générer un, ou choisissez-en un avec Vérifier la clé. Gardez une copie sûre séparée de la base. Modifier ensuite son contenu le rend inutilisable comme cette clé.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/fido.png" width="20" height="20" alt=""> **Interroger la clé FIDO2**

Branchez une clé FIDO2 compatible et lancez la vérification. Saisissez le code PIN utilisateur de la clé dans la fenêtre séparée. Lors de la configuration, la clé peut clignoter deux fois. Le premier contact l’enregistre et le second confirme ce nouvel accès. Lors des déverrouillages suivants, VapiCore demande une seule confirmation à la clé enregistrée.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & vérifier les appareils**

Insérez la carte et lancez la vérification des appareils. Si VapiCore détecte la carte mais que sa clé publique manque, cliquez sur « Choisir le fichier de clé publique ». Vous trouverez ce fichier (souvent .asc) dans la sauvegarde de la carte. Avec PureBoot, vous pouvez exporter la clé publique actuelle depuis le menu de démarrage. VapiCore compare le fichier à la clé de chiffrement de la carte. Cliquez sur « Importer » pour enregistrer la clé publique correspondante dans le trousseau GnuPG de cet ordinateur. La confirmation du fichier utilise le thème de VapiCore. Poursuivez avec la carte sélectionnée. Si un code PIN est nécessaire, suivez les indications de GnuPG ou de votre lecteur de carte. Sur un nouvel ordinateur, vous pouvez aussi choisir le fichier lors du déverrouillage.

**Confirmer la protection**

Vérifiez la clé et confirmez que vous avez lu le rappel sur sa conservation. VapiCore applique la modification. Les méthodes actives figurent sous Protection supplémentaire.

**Retirer les clés supplémentaires**

Saisissez le mot de passe actuel de la base et confirmez pour retirer toutes les clés supplémentaires enregistrées. La base reste protégée par mot de passe. Votre fichier clé est conservé.

<a name="lock"></a>

## Verrouiller l’application

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Bouton de verrouillage & menu de notification**

Verrouiller dans Base de données, le cadenas en bas et le menu de notification utilisent le même verrouillage. Enregistrez ou abandonnez les saisies signalées. Le déverrouillage exige les protections configurées.

## Chapitres associés

- [Configurer & déverrouiller](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Configurer-deverrouiller)
- [Apparence & utilisation](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Apparence-utilisation)
- [Base & dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees)
- [Sauvegardes & restauration](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
