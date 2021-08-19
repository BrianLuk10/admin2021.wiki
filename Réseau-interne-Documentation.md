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
# Docker
Pour voir quels sont les dockers lancés : `docker ps -a`<br>
Pour lancer le docker contenant la base de données : `docker run -idt --name bdd -e MYSQL_ROOT_PASSWORD=qqch -p 3316:3306 bdd`<br>
Pour lancer le docker contenant l'ERP : `docker run -idt --name intranet -p 80:80 -p 443:443 intranet`<br>
Pour voir les logs des containers : `docker logs nomDuContainer`<br>

# ERP
## Mise à jour
L'intranet étant basé sur le site B2B, les mêmes méthodes s'appliquent pour le mettre à jour.<br>
Pour mettre Apache à jour, il faut entrer dans le container de l'intranet `docker exec -it intranet /bin/bash`.<br>
Il faut ensuite stopper Apache `service apache2 stop`, récupérer la liste des packages `apt-get update`, puis `apt-get install apache2` pour mettre Apache à jour.<br>
À la fin, il ne faut pas oublier de relancer notre intranet avec `service apache2 start`.
<br>
## Ajout d'un site ou d'une page dans l'ERP
On peut soit directement ajouter la nouvelle page dans le docker, dans le répertoire /var/www/html/ ; mais cela n'est pas la manière la plus sûre car si le container est supprimé, on a aucune copie de la nouvelle page.<br>
La solution est d'ajouter la page dans le répertoire Sites/Interne/html, d'ajouter sa configuration sur base de celle de l'ERP en changeant le nom.<br>
Il faut ensuite ajouter dans le Dockerfile la copie de nos 2 nouveaux fichiers ainsi qu'activer le site avec `a2ensite nouvelle.conf`.<br>
Il faut ensuite reconstruire une nouvelle version de notre image Docker avec la commande `docker built -t intranet:latest .`, stopper l'ancien container `docker stop intranet` et le supprimer `docker rm intranet` et pour finir lancer le nouveau `docker run -idt --name intranet -p 80:80 -p 443:443 intranet`.

# Base de données
## Mise à jour
Pour mettre mysql à jour, il faut entrer dans le container de la base de données `docker exec -it bdd /bin/bash`.<br>
Il faut arréter la base de données `service mysql-server stop`, récupérer la liste des packages `apt-get update`, puis `apt-get install mysql-server` pour mettre mysql à jour.<br>
À la fin, il ne faut pas oublier de relancer notre base de données avec `service mysql-server start`.
## Récupérer la base de données
Afin d'avoir une copie de la base de données, il faut entrer dans le container et faire un dump de la base de données vers un fichier `mysqldump -u root -p woodytoys > woodytoys.sql`.<br>
Pour importer une sauvegarde : `mysql -u root -p woodytoys < woodytoys.sql`

# Troubleshooting
## ERP
Affichage des logs soit en dehors du docker avec `docker logs intranet`, soit depuis l'intérieur du docker dans les fichiers :
- /var/log/apache2/access.log
- /var/log/apach2/error.log

Pour déterminer si le site est toujours en ligne, on peut d'abord vérifier qu'il soit atteignable avec la commande `ping erp.tm1-5.ephec-ti.be`, si l'adresse IP n'est pas résolue vers 192.168.0.3, c'est qu'il y a un problème de DNS interne. Si l'IP est correcte, on peut regarder ce que nous renvoie le site via la commande `curl erp.tm1-5.ephec-ti.be`. Si cela nous retourne une erreur ou rien du tout, c'est que notre container contenant notre intranet a un problème.


# Responsable
Gaëtan : https://youtu.be/gtDEJ0oWKmw ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/Ed1pQRDIzsVOihOwQBXVy7YBTjhlju0ghjJaaqeJ2USMnQ?e=zOTkqQ)
