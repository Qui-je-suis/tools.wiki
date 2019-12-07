# Processus de développement avec Vs code

- récupération des branches
```
git fetch -p  
git pull  
```
- Création de la nouvelle branche
```
git checkout -b 'nomDeLaBranche' origin/master
```  

- vérification 
```
git status 
git diff 'fichierModifié'
```
- ajout des fichiers  
```
git add 'fichierModifié'
```
- enregistrement des changements
```
git commit -m "'nomDeLaBranche' - 'Description breve des modifs' "
```  
- envoi (push) des changements du dépot local au dépot distant
```
git push -u origin 'nomDeLaBranche'
```