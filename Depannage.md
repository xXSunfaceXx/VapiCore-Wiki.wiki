# Diagnostiquer et signaler un problème

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Fehlerdiagnose) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Troubleshooting) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Depannage) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Solucion-de-problemas)

<a name="profile"></a>

## La configuration s’affiche à la place de ma base

Reconnecte le support de la base. Vérifie sa lettre de lecteur ou son point de montage, puis sélectionne le **dossier de données existant** dans l’assistant. Confirme le changement en bas de la fenêtre. Une base protégée te demande ensuite de la déverrouiller. Choisis un dossier vide si tu veux créer une nouvelle base. [Configurer et déverrouiller](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Configurer-deverrouiller)

**J’ai une sauvegarde ZIP.** Extrais toute l’archive dans un dossier vide. Dans l’assistant, choisis la reprise d’une base existante et sélectionne la base extraite. Cette opération en crée une copie. Prépare les moyens de déverrouillage associés. [Ouvrir une sauvegarde](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration#create)

<a name="storage"></a>

## L’enregistrement échoue ou le profil est occupé

Vérifie l’espace libre, la protection en écriture et la connexion du support. Quitte les autres sessions VapiCore qui utilisent ce profil, y compris dans la zone de notification. Rouvre le profil une fois. Si une récupération inachevée est signalée, quitte VapiCore et sauvegarde tout le dossier du profil avant de poursuivre. Garde ensemble la base et ses fichiers associés. [Base et dossier de données](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Base-dossier-de-donnees)

<a name="hardware"></a>

## La clé de sécurité branchée reste introuvable

Vérifie la méthode sélectionnée. **FIDO2** et **OpenPGP** ont chacun leur propre commande. Branche la clé directement et lance la recherche des périphériques dans OpenPGP, ou l’interrogation de la clé dans FIDO2.

Pour OpenPGP sous Linux, `gpg --card-status` dans le terminal indique si GnuPG accède à la carte. Si la commande est introuvable, installe GnuPG via la logithèque de ta distribution. Si le certificat public accompagne la base, insère la carte et sélectionne **Vérifier la clé** au déverrouillage. Si le certificat manque sur cet ordinateur, VapiCore affiche son empreinte. Confirme son importation dans ton trousseau GnuPG local. Si la base ne contient pas de copie, sélectionne le fichier de clé publique de ta carte dans VapiCore. Quitte puis relance le Flatpak si l’agent GnuPG a démarré après l’application. [Clé matérielle et fichier de clé](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire#factor)

<a name="update-limit"></a>

## Une seule source de mises à jour fonctionne

GitHub fonctionne, mais GitLab renvoie **HTTP 429** ? GitLab limite temporairement les requêtes. Tous les appareils qui partagent votre adresse IP publique peuvent être concernés. Sélectionnez **GitHub** dans [Source des mises à jour](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reseau-ATF-mises-a-jour#updates) ou attendez l’heure indiquée. Un message d’erreur général du serveur peut aussi avoir d’autres causes.

<a name="report"></a>

## Signaler une erreur

1. Note le système, le type de paquet, l’écran concerné, le message exact et la dernière action effectuée. Indique le résultat attendu.
2. Si l’application s’ouvre, va dans **Paramètres → Debug**, génère un rapport, relis-le, puis copie-le ou enregistre-le. Pour une erreur au démarrage, le texte du message suffit dans un premier temps. [Rapport de diagnostic](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Debug-diagnostic#report)
3. Retire les chemins personnels des sorties du terminal. Garde pour toi ta base, tes fichiers de clés, tes codes PIN et tes codes de récupération. Choisis l’une des deux plateformes pour ouvrir ton ticket. [Tickets GitHub](https://github.com/xXSunfaceXx/VapiCore/issues) · [Tickets GitLab](https://gitlab.com/xXSunfaceXx/VapiCore/-/issues)

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)
