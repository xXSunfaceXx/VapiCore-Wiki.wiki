# Installer VapiCore sous Windows

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows)

Choisis le programme d’installation EXE pour un PC fixe, ou le ZIP portable pour une clé USB ou un dossier de test séparé. **Paramètres → Système → Informations système → Type du système** indique l’architecture. Pour un PC Intel ou AMD 64 bits, choisis le paquet **x64**.

<a name="installer"></a>

## Installer l’EXE et lancer VapiCore depuis le menu Démarrer

1. Télécharge le fichier **.exe** proposé comme programme d’installation pour Windows et ouvre-le.
2. Suis l’assistant, puis lance **VapiCore** depuis le menu Démarrer.
3. À la première ouverture, sélectionne un dossier vide accessible en écriture pour une nouvelle base, ou le dossier de données de ta base existante. Confirme le changement proposé en bas de la fenêtre. [Première configuration](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Configurer-deverrouiller)

<a name="portable"></a>

## Lancer le ZIP portable

1. Dans l’Explorateur, fais un clic droit sur le fichier **.zip**, puis choisis **Extraire tout**. Choisis un dossier accessible en écriture sur le PC ou sur la clé USB.
2. Ouvre le dossier extrait. Pour x64, lance `VapiCore\Windows-x64\VapiCore.exe`. Laisse le dossier **resources** et les autres fichiers à côté de l’exécutable.
3. Les données portables se trouvent dans `VapiCore\VapiCore_Data` après la configuration. Emporte le dossier principal **VapiCore** entier sur le prochain ordinateur. Avant d’éjecter la clé, quitte aussi l’application depuis la zone de notification si elle y reste après la fermeture de la fenêtre.

**Windows signale un fichier manquant ?** Extrais de nouveau tout le ZIP dans un nouveau dossier et lance le programme depuis ce dossier. Ouvrir l’EXE dans le ZIP ou la copier seule laisse des fichiers nécessaires dans l’archive.

<a name="verify"></a>

## Vérifier un téléchargement ou un avertissement sur l’éditeur

SmartScreen peut afficher un avertissement pour un éditeur inconnu. Vérifie la provenance du fichier et, si elle est publiée, compare sa somme SHA-256 avec celle indiquée pour ce même paquet. Dans PowerShell ouvert dans le dossier du téléchargement, utilise par exemple `Get-FileHash -LiteralPath '.\VapiCore.zip' -Algorithm SHA256` en remplaçant le nom du fichier. Si les valeurs diffèrent, écarte ce téléchargement. Sur un PC administré, contacte le service informatique en cas de blocage. [Guide Microsoft de Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

[Aide technique](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique)
