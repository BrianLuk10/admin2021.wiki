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
Pour voir quels sont les dockers lancés : `docker ps -a`
Pour lancer le docker contenant la base de données : `docker run -idt --name bdd -e MYSQL_ROOT_PASSWORD=qqch -p 3316:3306 bdd`
Pour lancer le docker contentant l'erp : `docker run -idt --name intranet -p 80:80 -p 443:443 intranet`
Pour voir les logs des containers : `docker logs nomDuContainer`

# ERP
L'intranet étant basé sur le site B2B, les mêmes méthodes s'appliquent pour le mettre à jour.<br>
Pour mettre Apache à jour, il faut rentrer dans le container de l'intranet `docker exec -it intranet /bin/bash`. Il faut ensuite stopper Apache `service apache2 stop`, récupérer la liste des packages `apt-get update`, 

