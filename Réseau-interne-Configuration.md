# Fichiers de configuration
Les fichiers de configuration de l'intranet se trouvent dans le répertoire [Sites/Interne/](https://github.com/BrianLuk10/admin2021/tree/main/Sites/Interne).
```
Interne
|-html
|  |-index.php
|-sites-available
|  |-erp.conf
|-Dockerfile
```

Les fichiers de configuration de la base de données se trouvent dans le répertoire [BDD](https://github.com/BrianLuk10/admin2021/tree/main/BDD)
```
BDD
|-Dockerfile
|-woodytoys.sql
```

#Configuration

## L'ERP
Il est basé sur une image php:7.2-apache car il doit pouvoir exécuter du code permettant de se connecter à la base de données.
Afin de l'utiliser convenablement, les fichiers doivent se trouver dans /var/www/html . Nous y avons donc copié notre index.php.
L'image php:7.2-apache est basé sur apache avec l'extension php déjà activée. Comme nous travallons avec PDO_mysql pour nous connecter à la base de données, il faut installer cette extension au moyen de la commande `docker-php-ext-install pdo pdo_mysql`. Une fois cela fait, il faut activer le site via `a2ensite erp.conf`.<br>
Pour éviter l'accès au site intranet depuis internet, nous pouvons par exemple bloquer l'accès au port 80 et 443 du VPS, mais ce n'est pas la meilleur manière.<br>
Nous pouvons également autoriser un range d'IP dans la configuration de notre site : 

![erpconf](https://user-images.githubusercontent.com/50208294/129919942-1f52f0bd-7bbc-4cf9-9b38-8797d6b655eb.PNG)

Pour le bien de la démonstration et n'ayant pas de service interne de configuré, ces options ont été désactivées.


## La base de données
Il n'est pas spécifié dans les consignes d'utiliser une base de données relationnelle car les informations que nous devons utiliser actuellement ne disposent d'aucune relation entre elles. Cependant, nous avons décidé de quand même utiliser une base de données relationnelle car nous pouvons imaginer que les clients vont être liés à des commandes, elles-même liées aux produits. Afin de ne pas devoir réimplementer une nouvelle base de données par la suite, nous avons donc directement choisi la solution.
Nous avons également déjà mis en place les différentes clés primaires et index pour faciliter l'évolution de la base de données.
Notre choix en terme de base de données relationnelle s'est tourné vers du MySQL car c'est une solution que nous connaissons bien et qui est pérenne dans le temps.
La base de données est stockée sur le VPS de Brian, le plus sécurisé, il est accessible depuis le site b2b avec des droits limités en lecture sur la table 'clients' et depuis l'erp avec des droits en écriture et lecture sur toutes les tables.
De plus afin de sécuriser son accès, chaque site accède via un utilisateur propre.

![bddusers](https://user-images.githubusercontent.com/50208294/129920341-41470faf-4cfe-4451-9e79-51feabe5923e.PNG)



#  État de configuration
- [x] Créer un Dockerfile pour la base de données
- [x] Initialiser la base de données avec le fichier woodytoys.sql
- [x] Limiter les accès à la base de données
- [x] Créer un Dockerfile pour l'intranet
- [x] Copier index.php dans le docker de l'intranet
- [ ] Configurer pour que le site ne soit accessible que depuis l'intérieur

