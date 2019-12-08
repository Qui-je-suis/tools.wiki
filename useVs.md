# Processus de développement avec Vs code
### Etapes de développement  ( ligne de commandes )  

- Récupération des branches  
```
git fetch -p  
git pull  
```
- Création de la nouvelle branche  
```
git checkout -b 'nomDeLaBranche' origin/master  
```  
- Développement  

```
 ...
```
- Vérification  
```
git status  
git diff 'fichierModifié'  
```
- Ajout des fichiers  
```
git add 'fichierModifié'  
```
- Enregistrement des changements  
```
git commit -m "'nomDeLaBranche' - 'Description breve des modifs' "  
```  
- Envoi (push) des changements du dépot local au dépot distant  
```
git push -u origin 'nomDeLaBranche'  
```

- Puis, sur le site Github faire la merge request vers la branche Develop  