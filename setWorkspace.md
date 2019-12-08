# Guide de mise en place du projet sous Windows

### **PRÉREQUIS:**
- Installer Git.
- Installer Maven et le JDK (https://www.mkyong.com/maven/how-to-install-maven-in-windows/).

### 1. CLONER EN LOCAL LE PROJET GIT:
- Créer un dossier dédié au projet, par exemple dans C:\MesProjets\qui-je-suis.  
**Attention : il ne faut aucun caractère espace dans ce chemin d'accès, donc dans le nommage des dossiers (https://photos.app.goo.gl/7CMMZ5qbxCsTAUj69).**
- Double-clic sur le dossier "qui-je-suis" : je suis donc à la racine du projet (https://photos.app.goo.gl/LgtBK1JofuoA5BPo8).
- Clic-doit n'importe où dans la fenêtre et sélectionner l'option "Git Bash Here" (https://photos.app.goo.gl/WUMzSzTQ8JRTpMty9).
- Une fois GitBash ouvert :
  - Tapez la ligne de commande suivante : `git clone https://github.com/Qui-je-suis/tools.git`
  - Le repository "tools" est créé à la racine du projet, dans le dossier "qui-je-suis"(https://photos.app.goo.gl/3TBax3GjrPRidWZ48).
- Dans le dossier "tools" se trouve un sous-dossier "script" dans lequel sont présents 4 scripts. Copier les 4 scripts à la racine du projet, dans le dossier "qui-je-suis" (https://photos.app.goo.gl/HFydjEsm9Nt27jwp9).
- Clic-doit n'importe où dans la fenêtre et sélectionner l'option "Git Bash Here" de nouveau.
- Une fois GitBash ouvert :
  - Tapez la ligne de commande suivante : `./configurationQuiJeSuis.sh`
  - Ce script sert de fichier de configuration pour les 3 scripts qui vont suivre. (https://photos.app.goo.gl/5FBe5MErED3ANMVA8).
  - Tapez la ligne de commande suivante : `./cloneQuiJeSuis.sh`
    - Ce script va cloner en local chaque repository du projet Git "Qui-je-suis", à l'exception du repository "tools" que l'on a déjà cloné pour récupérer les scripts. (https://photos.app.goo.gl/hHvhDwYanvek2mTy7).

### 2. METTRE A JOUR LE PROJET EN LOCAL:
- Tapez la ligne de commande suivante : `./updateQuiJeSuis.sh`
  - Ce script va faire un "git pull" sur chaque repository du projet Git "Qui-je-suis", en prenant en compte la branche locale active. Il va donc mettre à jour le projet local et sur les branches actives (https://photos.app.goo.gl/zgzQ8uK8NY4hrQVX6).

### 3. BUILDER LE PROJET EN LOCAL:
- Tapez la ligne de commande suivante : `./buildQuiJeSuis.sh`
  - Ce script va faire un "mvn clean install" sur chaque reposiroty du projet Git "Qui-je-suis", en prenant en compte la branche locale active et en occultant les tests présents dans chaque repository. Il va donc lancer via Maven un "clean" et "install" de chaque repository du projet en local et sur les branches actives. Les repositories "front" et "tools" ne sont pas des projets Maven et apparaitront dans une liste de repositories ayant levé une erreur, c'est normal (https://photos.app.goo.gl/UPzb41cbQkrE57pK8).
  - Il est possible également de lancer un "build" complet du projet avec les tests de chaque repository. Pour cela, il faut ajouter un "-t" à la fin de la ligne de commande qui exécute le script : `./buildQuiJeSuis.sh -t`

### 4. INSTALLER L'IDE DE VOTRE CHOIX:
  - [Inteli J](setIntelliJ)  
  - [Vs Code](setVsCode)  
  - [Eclipse](setEclipse)  