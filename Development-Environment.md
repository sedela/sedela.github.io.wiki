# If you are a Windows User
You will have to install a Linux Virtual Machine, beacause it is the [Cozy's hosting and development environment](https://docs.cozy.io/en/install/debian/). 

The recommended environment is Ubuntu (or Debian) on a Virtualbox Virtual Machine.
* In order to install VM, you will have [to desactivate Hyper-V mode/flag in Windows](http://www.fixedbyvonnie.com/2014/11/virtualbox-showing-32-bit-guest-versions-64-bit-host-os/#.VtnzL9CyF3s)
   * Hyper-V is a virtualisation mode specific to Windows conflictng with Virtualbox virtualisation mode
   * This also means that Virtualbox and Docker are incompatible on Windows
* Install Virtualbox and Ubuntu (or Debian) following one of those tutos: 
   * [Install linux in virtualbox](https://itsfoss.com/install-linux-in-virtualbox/)
   * [Installez Linux dans une machine virtuelle](https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux/installez-linux-dans-une-machine-virtuelle)
* Don't forget:
   * To install Virtualbox Guest Additions to run the Ubuntu virtual machine in full-screen mode
   * To define a shared folder between Windows and Ubuntu Virtual Machine to get access to your own files even if your VM is down.
        * déclarer a partage folder
        * mount -t vboxsf partage hote
        * ou dans /etc/fstab : partage /home/jgilliot/hote vboxsf defaults 0 0
   * After installation is done, don't forget to update your installation ``sudo apt-get update``




# Mettre en place un environnement de développement Cozy
Nous reprenons ici l'environnement proposé par Cozy : 
* NodeJS 8+ 
* Un gestionnaire de paquetages JS : [Yarn](https://yarnpkg.com/) ou [npm](https://www.npmjs.com/) qui est naturel pour Angular (Yarn et Angular sont néanmoins [compatibles](https://medium.com/@beeman/using-yarn-with-angular-cli-v6-7f53a7678b93))

* Un serveur pour tester les services développés installé sur Docker.

Le serveur cozy de test s'installe sur docker en une simple commande : 
```
docker pull cozy/cozy-app-dev
```
Penser à lancer cette commande réguliérement pour avoir les derniéres mise à jour de cozy. Cette commande nécessite des droits particuliers. Utiliser sudo ou gérer les droits ([voir documentation](https://docs.docker.com/engine/installation/linux/linux-postinstall/))

# Mettre en place un environnement de développement Angular

Some convenient IDE exist:
* un bon éditeur atom [installation Ubuntu](https://doc.ubuntu-fr.org/atom#installation)
* Un environnement de développement Angular : [Visual Studio Code] (https://code.visualstudio.com/) par exemple 


* il faut installer [npm](https://www.npmjs.com/get-npm) pour gérer la configuration de javascript (choisir la verssion LTS)
* installation de Angular : ``npm -g install @angular/cli``

Save and share your development
* Thanks a shared folder, you can access your project from both sides : guest and virtual machines
* From one of those point, use a version control system. In Sedela project, we use github

on le lance par la commande décrite ici https://docs.cozy.io/en/dev/app/ avec répertoire dist et pas build

[Bonne pratiques Angular](https://angular.io/guide/styleguide)

# Few tricks
Here are some tricks about Linux or Javascript environment
## Ubuntu
* don't forget to update your installation from time to time: ``sudo apt-get update``  ``sudo apt-get upgrade``
* If you ever forget your password, you can [reset it](https://itsfoss.com/how-to-hack-ubuntu-password/)
## Javascript 
* ne pas pleurer les yarn install et compléter par npm install
* ``npm -i`` will reinitialize npm
