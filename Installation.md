Ce projet a besoin de **node.js** et **npm** pour s'exécuter en serveur. Les clients auront juste besoin d'un **navigateur internet** pour accéder au jeu.


***


## Installation de node.js et npm

Vous pouvez télécharger la dernière version de node.js [à cette adresse](https://nodejs.org/) (disponible sous Windows, Linux et Mac).

Installez cette application sur votre système, en prenant garde d'installer également npm (automatique par défaut).

- node.js va permettre d'exécuter le code javascript du module
- npm va permettre d'installer les librairies nécessaires

## Installation de Git (optionnel) 

Si vous souhaitez maintenir votre version à jour, vous devriez installer Git sur votre ordinateur.
Git est un gestionnaire de version et est disponible [à cette adresse](http://git-scm.com/downloads).

## Installation de OpenParty

- Téléchargez la dernière version stable d'OpenParty
  - Soit directement [en zip](https://github.com/Lesterpig/openparty/archive/master.zip)
  - Soit via git dans un terminal : `git clone https://github.com/Lesterpig/openparty.git`
- Ouvrez un terminal dans ce dossier et installer les dépendances avec la commande `npm install`
- Allez dans le dossier `config` et copiez le fichier `config_sample.js` dans `config.js` dans le même dossier

## Installation de Mafia

- Dans le dossier d'OpenParty
- Créez un dossier `data`
- Dans ce dossier `data`, placez le code d'OpenParty-Mafia
  - Soit via [le zip](https://github.com/Lesterpig/openparty-mafia/archive/master.zip)
  - Soit via `git clone https://github.com/Lesterpig/openparty-mafia.git`

## Lancement du serveur Mafia

- Dans le dossier d'OpenParty, ouvrez un terminal
- Tapez `npm start`
- Un message en vert doit vous indiquer que tout s'est bien passé
- Visitez `http://localhost:3040` pour jouer !
- Mafia se comporte comme tout autre serveur de jeu. Vous pouvez donc le placer sur votre ordinateur et configurer proprement un NAT (ou Hamachi) pour autoriser d'autres utilisateurs à jouer avec vous.

## Mise à jour (avec Git)

- Dans le dossier d'OpenParty, ouvrez un terminal
- `git pull`
- `cd data/openparty-mafia`
- `git pull`

## Un problème ?

En cas de problème, n'hésitez pas à ouvrir une **issue** sur GitHub afin que nous puissions corriger le problème :)

***

*Note : un installateur automatique verra bientôt le jour pour les utilisateurs débutants.*