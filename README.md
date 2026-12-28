# Import ADCI vers Sage 100 Comptabilité

Programme Windows qui importe les factures d'un fichier texte ADCI dans une base Sage 100 Comptabilité, avec les Objets Métiers Sage.

## Fonctions

- Contrôle des fichiers avant l'import, sans rien écrire dans Sage.
- Une facture est importée entièrement ou pas du tout ; une facture déjà présente dans Sage est refusée.
- Règles de transformation des comptes généraux, des comptes tiers et des sections analytiques.
- Création des sections analytiques manquantes.
- Compte rendu par e-mail, avec un modèle modifiable.
- Lancement automatique par une tâche planifiée Windows (option `/auto`).
- Recherche des mises à jour à l'ouverture du programme.

## Prérequis

- Windows 64 bits ou 32 bits.
- Objets Métiers Sage 100 installés sur le poste.
- Accès à la base SQL Server de Sage et au dossier des fichiers à importer.

## Installation

1. Ouvrez la page [Releases](https://github.com/jean-philippe-omer-kds/scotpa-import-adci/releases/latest).
2. Téléchargez `ImportADCI_SCOTPA.exe` et placez-le dans le dossier de votre choix.
3. Lancez-le. Un administrateur doit compléter le paramétrage à la première utilisation.

Faites une sauvegarde de la base Sage avant le premier import.

## Mise à jour

Quand une nouvelle version est publiée, un bandeau s'affiche à l'ouverture du programme. Cliquez sur « Installer la mise à jour » : le paramétrage est conservé.

Le fichier `version.json` joint à chaque version sert à cette recherche. Il n'est pas à télécharger.
