Depuis 2021 Github à mis à jour ses politiques de sécurité.  
L'emploi de token temporaires a ainsi été mis en place afin de remplacer les mots de passes pour certaines opérations.  
(https://github.blog/2020-12-15-token-authentication-requirements-for-git-operations/).   


Il a donc été nécessaire de mettre à jour la méthode d’accès à nos repositories lors des push et pull depuis nos serveurs (dev et prod , Ficus et Koa) . 


 Comme précisé plus haut ces tokens ont une durée de vie limitée et il faut donc renouveler le token lié au compte tmabase tous les 12 mois. 

L'erreur indiquant une expiration du token se présente de la facon suivante: 

```
remote: Invalid username or password.
fatal: Authentication failed for 'https://tmabase:TOKEN@github.com/TheMOOCAgency/edx-ficus-microsite.git/'
```

Pas de panique voici la solution :   

La commande suivante,   retourne le chemin complet vers la branche remote.       
```
Git remote -v
```
Il va falloir copier ce chemin en modifiant le token qui figure entre les characters ‘:’ et ‘@‘




***

Le nouveau token doit être mis à jour dans le fichier _Access.xlsx_, dans les infos concernant le compte **tmabase**     
Si ce n'est pas le cas il faut le mettre à jour en suivant la méthode suivante:

[Creating a personnal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)


Pour mettre à jour le chemin de la branche remote la commande est la suivante :    
Attention la partie path to directory varie lorsqu’il s’agit de microsite ou de platform et également entre Ficus et Koa.
```
git remote set-url origin https://tmabase:<TOKEN>@github.com/<PATH_TO_DIRECTORY>.git
```

La connexion Github doit alors être rétablie ! 


