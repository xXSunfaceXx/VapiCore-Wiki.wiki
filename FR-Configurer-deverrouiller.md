# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/user-database.png" width="28" height="28" alt=""> Configurer & déverrouiller

[Manuel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manuel) › Premiers pas

La configuration définit votre dossier de données et la protection de votre base. Vous choisissez ensuite les fonctions à utiliser.

<a name="start"></a>

## Langue, apparence & emplacement

Si vous avez déplacé le profil complet, sélectionnez le dossier de données à son nouvel emplacement ou cliquez sur « Choisir une base de données » et ouvrez le fichier de base dans le sous-dossier profile. Confirmez le changement en bas de la fenêtre. Si l’ancien dossier est vide ou a été supprimé, choisissez un dossier de données vide. Après le redémarrage, vous pouvez y créer une base ou importer une copie d’un fichier de base sauvegardé séparément.

**Langue & palette**

Lors de la première configuration, la palette Bleu nuit est sélectionnée. Choisissez votre langue et votre palette en haut. Si vous choisissez un autre dossier pour une nouvelle base, votre palette est conservée au redémarrage. Ctrl et la molette permettent de régler la taille de l’interface.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-folder.png" width="20" height="20" alt=""> **Choisir le dossier de données**

Choisissez un dossier vide pour une nouvelle base ou le dossier de données d’une base existante. Même après avoir saisi un mot de passe, vous pouvez changer de dossier ou importer un fichier de base de données. Si vous avez commencé à configurer le TOTP, désactivez d’abord cette option. Confirmez le changement de dossier dans la barre du bas.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/user-database.png" width="20" height="20" alt=""> **Reprendre une base existante**

Sélectionnez une base existante pour en créer une copie dans le nouveau dossier. Si elle est protégée, utilisez ses propres identifiants. Le mot de passe saisi pour une nouvelle base ne s’applique pas à la copie.

<a name="create"></a>

## Nouvelle base de données

Si la configuration TOTP expire, relancez-la avec le bouton proposé et utilisez le nouveau secret. Suivant reste désactivé jusqu’à confirmation de la sauvegarde des nouveaux codes de récupération.

**Nom de la base**

Donnez un nom reconnaissable à la nouvelle base. Son nom et son emplacement se gèrent ensuite dans Base de données.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Chiffrement, mot de passe & confirmation**

Le chiffrement est désactivé par défaut pour une nouvelle base. Pour la protéger, activez le chiffrement et saisissez deux fois votre mot de passe. Choisissez un mot de passe long et unique ou une longue suite de mots aléatoires et conservez-le en lieu sûr.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/totp-authenticator.png" width="20" height="20" alt=""> **Configurer TOTP**

Une fois le chiffrement activé, vous pouvez aussi configurer un code temporaire. Scannez le QR avec votre application d’authentification ou saisissez le secret affiché. Entrez le code actuel à six chiffres et conservez les codes de récupération affichés ensuite.

**Suivant, Retour & Démarrer VapiCore**

Suivant ouvre le choix des fonctions. La flèche gauche revient à l’étape précédente. Choisissez vos fonctions puis Démarrer VapiCore. Vous pouvez démarrer sans fonctions facultatives et les activer plus tard.

<a name="unlock"></a>

## Ouvrir une base protégée

1. Saisissez le mot de passe de la base. Si vous avez configuré plusieurs clés, choisissez celle que vous avez sous la main. Le mot de passe et un seul fichier clé ou une seule clé matérielle enregistrée suffisent pour cette étape.
2. Cliquez sur Déverrouiller la base. Si TOTP est activé, un champ demande ensuite le code actuel ou un code de récupération inutilisé.
3. Confirmez de nouveau. La flèche gauche revient au mot de passe. Après plusieurs codes incorrects, attendez la fin du délai indiqué.

## Chapitres associés

- [Base & dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees)
- [Mot de passe & protection supplémentaire](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire)
- [Stock, statistiques & carte des arômes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Stock-statistiques-carte-des-aromes)
- [Apparence & utilisation](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Apparence-utilisation)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Einrichten-entsperren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Setup-unlock) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Configurer-deverrouiller) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Configurar-desbloquear)
