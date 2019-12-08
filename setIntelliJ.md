# 1. Installation d'IntelliJ:

La version community est gratuite est contient nativement Maven et d'autres outils. 
   
### IntelliJ
- Aller sur le site (https://www.jetbrains.com/fr-fr/idea/features/editions_comparison_matrix.html)  

### Jetbrains Tollbox
- Aller sur le site de Jetbrains (https://www.jetbrains.com/toolbox-app/)
- Télécharger la toolBox  
- Choisir les applications Jetbrains souhaitées
- Mettre à jour les applications d'un clic quand souhaitées

# 2. Ouvrir un seul microservice sous IntelliJ:
### Prérequis:
- Avoir [cloné le projet Git](setWorkspace) en local et installé IntelliJ.

### Créer le projet:
- Lancer IntelliJ depuis votre raccourci pour arriver sur l'écran de bienvenue [[pictures/Capture10.PNG]]
- Cliquer sur "Open", puis sélectionner le fichier "pom.xml" dans le répertoire du microservice visé, puis cliquer sur "OK". [[pictures/Capture23.PNG]]
- Cliquer sur "Open as a project". [[pictures/Capture24.PNG]]

### Configurer le projet:
- Configurer le projet en allant dans le menu "File/Project Structure":
  - Dans le menu "Project", sélectionner le SDK (IntelliJ propose un SDK par défaut, et on peut aussi cliquer sur "New..." pour aller chercher un SDK déjà installé en local).
  - Configurer le niveau de langage du projet, ici 8 pour du Java 8.
  - Vider le champ "Project compiler output", aucune utilité pour le moment.
  - Cliquer sur "Apply" en bas à droite de la fenêtre pour valider la configuration. [[pictures/Capture14.PNG]]

- Le projet est ouvert, comportant seulement le microservice visé pour travailler.

# 3. Mise en place du projet complet sous IntelliJ:
### Prérequis:
- Avoir [cloné le projet Git](setWorkspace) en local et installé IntelliJ.

### Créer le projet:
- Lancer IntelliJ depuis votre raccourci pour arriver sur l'écran de bienvenue [[pictures/Capture10.PNG]]
- Sélectionner "+ Create New Project". 
- Une nouvelle fenêtre s'ouvre, sélectionner "Empty Project" puis "Next". [[pictures/Capture11.PNG]]
- Une nouvelle fenêtre s'ouvre, renseigner le champ "Project location" en cliquant sur le bouton "..." à droite du champ.
Le champ "Project name" se remplira automatiquement, en reprenant le nom du dossier racine du projet en local.
Ici, "qui-je-suis" est un exemple. Pour finir on clique sur "Finish". [[pictures/Capture12.PNG]]

### Configurer le projet:
- IntelliJ se lance, avec en premier plan la fenêtre "Project structure". [[pictures/Capture13.PNG]]
- Configurer le projet dans le menu "Project":
  - Sélectionner le SDK (IntelliJ propose un SDK par défaut, et on peut aussi cliquer sur "New..." pour aller chercher un SDK déjà installé en local).
  - Configurer le niveau de langage du projet, ici 8 pour du Java 8.
  - Vider le champ "Project compiler output", aucune utilité pour le moment.
  - Cliquer sur "Apply" en bas à droite de la fenêtre pour valider la configuration. [[pictures/Capture14.PNG]]

### Importer les modules:
- Importer les modules, qui correspondent à nos microservices. Pour cela on se rend dans le menu "Modules":
  - Cliquer sur le "+" en haut de la fenêtre puis sur "Import module". Une nouvelle fenêtre s'ouvre avec l'arborescence du projet en local.
  Chaque dossier correspond à un module, à l'exception des dossiers "logs" et ".idea" qu'il faut ignorer pour le moment. [[pictures/Capture15.PNG]]
  - Pour les modules "tools" et "front":
    - Sélectionner le module "tools", puis cliquer sur "OK".
    - Une fenêtre "Import module" s'ouvre, cocher "Create module from existing sources", puis cliquer sur "Next". [[pictures/Capture22.PNG]]
    - Laisser coché par défaut la sélection des fichiers source, puis cliquer sur "Next". [[pictures/Capture16.PNG]]
    - Cliquer sur "Finish". [[pictures/Capture17.PNG]]
    - Répéter l'opération pour le module "front".
  - Pour les modules "microservice-xxxxxxx":
    - Cliquer sur le "+" en haut de la fenêtre puis sur "Import module".
    - Sélectionner le fichier "pom.xml" puis cliquer sur "OK". [[pictures/Capture18.PNG]]
    - Répéter l'opération pour tous les autres modules restants.
  - Une fois tous les modules impotés, cliquer sur "Apply", puis "OK". [[pictures/Capture20.PNG]] 
  - Attendre que Maven finisse de télécharger toutes les dépendances.
  - Lancer un build du projet pour s'assurer que tout fonctionne. [[pictures/Capture21.PNG]]