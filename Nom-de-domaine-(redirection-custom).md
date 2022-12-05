## 1. Si on doit acheter le nom de domaine: 
Passer par OVH  -> Web Cloud -> Commander -> Nom de domaine

## 2. Aligner les DNS : 
La gestion de nos sites passe par tic et le systême round-robin.  Voir le schéma réseau disponible via Teams.  
  Afin de faire pointer le nom de domaine vers nos serveurs les DNS à renseigner sont les suivants;  
Champs de pointage: **A**  
Cibles: **149.202.108.255** et **46.105.51.253**  

A vérifier de notre côté ([dnschecker](https://dnschecker.org/))

## 3. Il faut créer une configuration nGinX associée: 

  Si il y a plus de 3 nom de domaines à prendre en compte on ne peut pas utiliser directement le script mais il faudra lancer manuellement la commande (à récupérer dans le script) afin de mettre à jour le certificat SSL. 

Exemple pour balpt.fr : 
```
sudo certbot --authenticator webroot --webroot-path /var/www/letsencrypt_certs --redirect --hsts --installer nginx -d bienaccueillirlespersonnestrans.fr -d www.bienaccueillirlespersonnestrans.fr -d balpt.fr -d www.balpt.fr
```


## 4. Modification sur l’Admin

Mettre à jour les valeurs définie au déploiement sur les entrées :  	
* Sites
* Site themes
* Site configurations (’SITE_NAME’, 'CROSS_DOMAIN_CSRF_COOKIE_DOMAIN',  ‘SESSION_COOKIE_DOMAIN’, etc.  )
 

## 5. Tester la connexion 

Il est possible que l’opération de propagation des DNS prenne 1 ou 2h.