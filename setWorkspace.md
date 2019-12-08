# Guide de mise en place du projet sous Windows

### **PRÉREQUIS:**
- Installer Git.
- Installer Maven et le JDK (https://www.mkyong.com/maven/how-to-install-maven-in-windows/).

### 1. CLONER EN LOCAL LE PROJET GIT:
- Créer un dossier dédié au projet, par exemple dans C:\MesProjets\qui-je-suis.  
**Attention : il ne faut aucun caractère espace dans ce chemin d'accès, donc dans le nommage des dossiers.** [[pictures/Capture.PNG]]
- Double-clic sur le dossier "qui-je-suis" : je suis donc à la racine du projet. [[pictures/Capture2.PNG]]
- Clic-doit n'importe où dans la fenêtre et sélectionner l'option "Git Bash Here". [[pictures/Capture3.PNG]]
- Une fois GitBash ouvert :
  - Tapez la ligne de commande suivante : `git clone https://github.com/Qui-je-suis/tools.git`
  - Le repository "tools" est créé à la racine du projet, dans le dossier "qui-je-suis". [[pictures/Capture4.PNG]]
- Dans le dossier "tools" se trouve un sous-dossier "script" dans lequel sont présents 4 scripts.
Copier les 4 scripts à la racine du projet, dans le dossier "qui-je-suis". [[pictures/Capture5.PNG]]
- Clic-doit n'importe où dans la fenêtre et sélectionner l'option "Git Bash Here" de nouveau.
- Une fois GitBash ouvert :
  - Tapez la ligne de commande suivante : `./cloneQuiJeSuis.sh`
    - Ce script va cloner en local chaque repository du projet Git "Qui-je-suis", à l'exception du repository "tools" que l'on a déjà cloné pour récupérer les scripts. [[pictures/Capture7.PNG]]

### 2. METTRE A JOUR LE PROJET EN LOCAL:
- Tapez la ligne de commande suivante : `./updateQuiJeSuis.sh`
  - Ce script va faire un "git pull" sur chaque repository du projet Git "Qui-je-suis", en prenant en compte la branche locale active. 
  Il va donc mettre à jour le projet local et sur les branches actives. [[pictures/Capture8.PNG]]

### 3. BUILDER LE PROJET EN LOCAL:
- Tapez la ligne de commande suivante : `./buildQuiJeSuis.sh`
  - Ce script va faire un "mvn clean install" sur chaque reposiroty du projet Git "Qui-je-suis", en prenant en compte la branche locale active et en occultant les tests présents dans chaque repository. 
  Il va donc lancer via Maven un "clean" et "install" de chaque repository du projet en local et sur les branches actives. 
  Les repositories "front" et "tools" ne sont pas des projets Maven et apparaitront dans une liste de repositories ayant levé une erreur, c'est normal. [[pictures/Capture9.PNG]]
  - Il est possible également de lancer un "build" complet du projet avec les tests de chaque repository. 
  Pour cela, il faut ajouter un "-t" à la fin de la ligne de commande qui exécute le script : `./buildQuiJeSuis.sh -t`

### 4. INSTALLER L'IDE DE VOTRE CHOIX:
  - [Inteli J](setIntelliJ)  
  - [Vs Code](setVsCode)  
  - [Eclipse](setEclipse)  