# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Mot de passe & protection supplémentaire

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Données & aide

Le mot de passe chiffre la base. TOTP protège l’accès dans l’application. Un fichier clé ou une clé matérielle compatible peut compléter le mot de passe de la base. Vous pouvez modifier la protection et créer des sauvegardes sans fermer les brouillons des deux calculateurs. Seules les données enregistrées figurent dans les sauvegardes.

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

Branchez une clé FIDO2 compatible et lancez la vérification. Saisissez le code PIN utilisateur de la clé dans la fenêtre séparée. Dans la fenêtre de saisie du code PIN de VapiCore, faites un clic droit dans le champ pour afficher « Coller ». Lors de la configuration, la clé peut clignoter deux fois. Le premier contact l’enregistre et le second confirme ce nouvel accès. Lors des déverrouillages suivants, VapiCore demande une seule confirmation à la clé enregistrée. Dans la fenêtre Sécurité Windows, choisissez la clé de sécurité externe. Windows enregistre un identifiant sur la clé lors de la configuration. Si vous annulez, cet identifiant peut rester sur la clé. La protection de la base de données change après votre confirmation dans VapiCore.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & vérifier les appareils**

GnuPG a besoin du certificat public de la carte sur chaque ordinateur. Saisissez le code PIN dans la fenêtre de GnuPG ou sur le lecteur de carte. Insérez la carte et lancez la vérification des appareils. Si le certificat manque, choisissez « Choisir le fichier de clé publique » et ouvrez le fichier public de votre sauvegarde de carte (souvent .asc). PureBoot permet aussi de l’exporter depuis le menu de démarrage. VapiCore vérifie qu’il correspond à la carte. Confirmez avec « Importer » pour l’ajouter au trousseau GnuPG de cet ordinateur. Sur un nouvel ordinateur, choisissez « Vérifier la clé » si le certificat accompagne la base. Sous Windows, installez GnuPG, par exemple avec Gpg4win. Vérifiez la carte avec gpg --card-status. Si elle manque, débranchez les autres clés et fermez les applications qui utilisent le lecteur.

**Conserver la clé publique avec la base de données**

Cette option est cochée lors de la configuration de la carte. VapiCore enregistre le certificat public dans le fichier .access.json à côté de la base. Emportez les deux fichiers ensemble ou créez une sauvegarde ZIP de la base. Le certificat peut contenir un nom et une adresse e-mail. Sur le nouvel ordinateur, insérez la carte, choisissez « Vérifier la clé » et confirmez l’importation si nécessaire. Déverrouillez ensuite la base avec la carte et le mot de passe habituel. Si le certificat manque, vous pouvez choisir son fichier public lors du déverrouillage. Dans la protection supplémentaire, vous pouvez aussi modifier cette option pour une carte déjà configurée. Les sauvegardes existantes conservent leur contenu.

**Confirmer la protection**

Vérifiez la clé et confirmez que vous avez lu le rappel sur sa conservation. VapiCore applique la modification. Les méthodes actives figurent sous Protection supplémentaire.

**Retirer les clés supplémentaires**

Dans Protection supplémentaire, choisissez le retrait des clés. Si vous avez plusieurs clés, cochez uniquement celles à retirer. Saisissez le mot de passe de la base et confirmez. VapiCore vérifie les clés que vous gardez. Sélectionnez le fichier clé existant ou validez la demande de chaque appareil. La clé retirée n’est pas nécessaire. Votre mot de passe, les réglages TOTP et le fichier clé sur le disque restent inchangés.

<a name="lock"></a>

## Verrouiller l’application

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Bouton de verrouillage & menu de notification**

Verrouillez VapiCore depuis les paramètres de la base, le cadenas en bas ou le menu de notification. Le verrouillage efface sans confirmation les saisies non enregistrées dans toutes les fenêtres. Enregistrez d’abord ce que vous souhaitez conserver. Pour déverrouiller, utilisez votre mot de passe et les clés ou codes supplémentaires configurés.

## Chapitres associés

- [Configurer & déverrouiller](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Configurer-deverrouiller)
- [Apparence & utilisation](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Apparence-utilisation)
- [Base & dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees)
- [Sauvegardes & restauration](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
