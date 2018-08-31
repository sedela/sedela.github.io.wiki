### Mettre en place un environnement de développement Cozy
Nous reprenons ici l'environnement proposé par Cozy : 
* NodeJS 8+ 
* Un gestionnaire de paquetages JS : [Yarn](https://yarnpkg.com/) ou [npm](https://www.npmjs.com/) qui est naturel pour Angular (Yarn et Angular sont néanmoins [compatibles](https://medium.com/@beeman/using-yarn-with-angular-cli-v6-7f53a7678b93))
* Un serveur pour tester les services développés installé sur Docker.

Le serveur cozy de test s'installe sur docker en une simple commande : 
```
docker pull cozy/cozy-app-dev
```
Penser à lancer cette commande réguliérement pour avoir les derniéres mise à jour de cozy. Cette commande nécessite des droits particuliers. Utiliser sudo ou gérer les droits ([voir documentation](https://docs.docker.com/engine/installation/linux/linux-postinstall/))

### Mettre en place un environnement de développement Angular

Un environnement de développement Angular : [Visual Studio Code] (https://code.visualstudio.com/) par exemple 
* il faut installer [npm](https://www.npmjs.com/get-npm) pour gérer la configuration de javascript (choisir la verssion LTS)
* installation de Angular : npm -g install @angular/cli

On synchronise les répertoires de la machine de dev et la machine de test : 
ou on passe par github 

on le lance par la commande décrite ici https://docs.cozy.io/en/dev/app/ avec répertoire dist et pas build

[Bonne pratiques Angular](https://angular.io/guide/styleguide)