# Plyzeo, client mail pour Windows 11

Plyzeo réunit vos comptes IMAP et SMTP dans une boîte de réception unifiée. Importez les paramètres de plusieurs comptes Outlook classique ou Thunderbird, personnalisez le volet de lecture et accédez à Instagram Direct dans la même fenêtre. Après activation, Plyzeo relève et envoie vos mails même quand Outlook est fermé.

[Fiche AVI DEV sur SecWan](https://secwan.fr/avi-dev/plyzeo/) · [Site de Plyzeo](https://avi974786.github.io/Plyzeo/) · [Guide illustré](https://avi974786.github.io/Plyzeo/guide/Guide-Plyzeo.html) · [Confidentialité](https://avi974786.github.io/Plyzeo/confidentialite.html) · [Versions](https://github.com/AVI974786/Plyzeo/releases)

![Boîte de réception de Plyzeo en mode clair, avec des messages fictifs](./reception.png)

## Télécharger la version 1.0.6

**Windows 11 x64.** Cette version est distribuée sans signature numérique. Windows peut afficher un avertissement.

| Format | Utilisation |
| --- | --- |
| [Installateur Windows](https://github.com/AVI974786/Plyzeo/releases/download/v1.0.6/Plyzeo-Setup-1.0.6-x64.exe) | Fermez Plyzeo puis lancez l’assistant pour ajouter l’application au menu Démarrer. |
| [Archive ZIP](https://github.com/AVI974786/Plyzeo/releases/download/v1.0.6/Plyzeo-1.0.6-Windows-x64.zip) | Extrayez tout le dossier puis ouvrez `Plyzeo.exe`. Le profil reste sur le PC. |

Pour vérifier un fichier, ouvrez PowerShell dans son dossier. Lancez `Get-FileHash .\Plyzeo-Setup-1.0.6-x64.exe -Algorithm SHA256` en adaptant le nom si vous avez choisi le ZIP. Comparez le résultat avec les [empreintes de la version](./SHA256-1.0.6.txt).

## Premiers pas

1. Essayez le mode démo avec des échanges fictifs. Les envois y sont simulés.
2. Choisissez **Importer mes comptes** pour reprendre plusieurs configurations depuis Outlook classique, Thunderbird ou un [fichier CSV](./guide/Modele-comptes.csv). Les mots de passe enregistrés dans Outlook restent dans Outlook.
3. Activez les boîtes auprès de leur fournisseur. Avec IMAP et SMTP, la réception et l’envoi fonctionnent même quand Outlook est fermé.
4. Appuyez sur **Ctrl + Maj + P** pour adapter le thème, les couleurs, la disposition et la densité.

## Compatibilité

- **Gmail** nécessite un mot de passe d’application si votre compte le permet. La connexion Google en un clic et la synchronisation Microsoft Graph sont indisponibles dans cette édition. Outlook.com s’ouvre dans le navigateur.
- **Instagram** s’affiche dans une vue intégrée avec des sessions séparées. Les DM personnels restent sur Instagram.
- **Corbeille, archivage et lecture** se synchronisent sur Gmail avec un mot de passe d’application et les comptes IMAP compatibles. Dans **Comptes et préférences → Synchroniser les anciens messages**, un aperçu permet de reprendre les anciens archivages et états de lecture par compte.
- **Mises à jour** vérifiables dans **Aide → Rechercher des mises à jour**. La vérification quotidienne est facultative. Téléchargez et installez les nouvelles versions depuis [GitHub Releases](https://github.com/AVI974786/Plyzeo/releases/latest).

Ce dépôt héberge le site et la documentation. Pour installer l’application, utilisez les fichiers Windows de la version publiée. Les archives « Source code » générées par GitHub contiennent uniquement les fichiers du dépôt de diffusion.

## Soutenir Plyzeo

Connectez-vous à GitHub et cliquez sur **Star** en haut de la fiche pour ajouter Plyzeo à vos favoris et soutenir le projet. Un retour sur une fonction ou un problème est aussi le bienvenu dans les [tickets GitHub](https://github.com/AVI974786/Plyzeo/issues).

**AVI-DEV** · [contact@secwan.fr](mailto:contact@secwan.fr) · [Licences tierces](./guide/NOTICES.txt)

Pour toute demande d’assistance, indiquez votre version de Windows et de Plyzeo. Gardez vos mots de passe, codes de connexion et messages privés confidentiels.
