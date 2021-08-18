# Fichiers de configuration
Les fichiers de configuration de l'intranet se trouvent dans le répertoire [Sites/Interne/](https://github.com/BrianLuk10/admin2021/tree/main/Sites/Interne).
```
Interne
|-html
|  |-index.php
|-Dockerfile
```

Les fichiers de configuration de la base de données se trouvent dans le répertoire [BDD](https://github.com/BrianLuk10/admin2021/tree/main/BDD)
```
BDD
|-Dockerfile
|-woodytoys.sql
```

## L'ERP
Il est basé sur une image php:7.0-apache car il doit pouvoir exécuter du code permettant de se connecter à la base de données.
Afin de l'utiliser convenablement, les fichiers doivent se trouver dans /var/www/html . Nous y avons donc copié notre index.php ainsi que config.php qui permet à notre index de se connecter à la base de données.
L'image php:7.0-apache est basé sur apache avec l'extension php déjà activée.


## La base de données
Il n'est pas spécifié dans les consignes d'utiliser une base de données relationnelle car les informations que nous devons utiliser actuellement ne disposent d'aucune relation entre elles. Cependant, nous avons décidé de quand même utiliser une base de données relationnelle car nous pouvons imaginer que les clients vont être liés à des commandes, elles-même liées aux produits. Afin de ne pas devoir réimplementer une nouvelle base de données par la suite, nous avons donc directement choisi la solution.
Nous avons également déjà mis en place les différentes clés primaires et index pour faciliter l'évolution de la base de données.
Notre choix en terme de base de données relationnelle s'est tourné vers du MySQL car c'est une solution que nous connaissons bien et qui est pérenne dans le temps.
La base de données est stockée sur le VPS de Brian, le plus sécurisé, il est accessible depuis le site b2b avec des droits limités en lecture sur la table client et depuis l'erp avec des droits en écriture et lecture sur toutes les tables.
De plus afin de sécuriser son accès, chaque site accède via un utilisateur propre.

