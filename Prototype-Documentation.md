# Documentation

## Vps 

### Compte

Création des utilisateurs avec `adduser <nom de l'user>`, ajout d'un mot de passe avec `password`

Création du compte prof : 
 
- `useradd vvandens`
- `password adminEphec2021`
- editer le fichier 'etc/sudoers' et ajouter la ligne `vvandens ALL=(ALL) ALL`
- se connecter au compte et ajouter `/home/vvandens/.ssh` la clé publique sur moodle

### mis à jour package 

- `apt-get update`
- `apt-get upgrade`

## Docker 

### Commande

- Créer une image : `docker build -t [nom de l'image]`

- Créer un container : `docker run -idt -p [port du container]:[port de la machine] --name [nom du container] [nom de l'image]`

- Afficher les containers : `docker ps -a`

- Executer des commande dans un container : `docker exec -it [nom du container] bin/bash`

- Stopper un containers : `docker stop [nom du container]`

- Supprimer un ou plusieur container : `docker rm [nom du container]` ou `docker container prune`

- Voir les logs d'un container : `docker logs [nom du container]`

- Inspecter un container : `docker inspect [nom du container]`