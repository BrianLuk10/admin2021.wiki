# Organisation
Chaque site web dispose de son propre conteneur docker.
## Le site vitrine
Il est basé sur une image docker httpd qui permet d'afficher un site statique avec de simples pages HTML.
Afin de l'utiliser convenablement, les fichiers doivent se trouver dans  /usr/local/apahce2/htdocs/. Nous y avons donc copié notre index.html qui nous annonce que nous sommes sur le site vitrine.

L'image httpd est basé sur apache.

## Le site b2b
Il est basé sur une image php:7.0-apache car il doit pouvoir exécuter du code permettant de se connecter à la base de données.
Afin de l'utiliser convenablement, les fichiers doivent se trouver dans /var/www/html . Nous y avons donc copié notre index.php ainsi que config.php qui permet à notre index de se connecter à la base de données.
L'image php:7.0-apache est basé sur apache avec l'extension php déjà activée.

## L'erp
Il est, comme le site b2b, basé sur une image php:7.0-apache car il doit également pouvoir se connecter à la base de données.


## La base de données
Il n'est pas spécifié dans les consignes d'utiliser une base de données relationnelles car les informations que nous devons utiliser actuellement ne disposent d'aucunes relations entre elles. Cependant, nous avons décidé de quand même utiliser une base de données relationnelles car nous pouvons imaginer que les clients vont être liés à des commandes, elles-même liées aux produits. Afin de ne pas devoir réimplementer une nouvelle base de données par la suite, nous avons donc directement choisit la solution.
Nous avons également déjà mis en place les différentes clés primaires et index pour faciliter l'évolution de la base de données.
Notre choix en terme de base de données relationnelle s'est tourné vers du MySQL car c'est une solution que nous connaissons bien et qui est péreine dans le temps.
La base de données est stockées sur le VPS de Brian, le plus sécurisé, il est accessible depuis le site b2b avec des droits limités en lecture sur la table client et depuis l'erp avec des droits en écriture et lecture sur toutes les tables.
De plus afin de sécurisé son accès, chaque site accède via un utilisateur propre.