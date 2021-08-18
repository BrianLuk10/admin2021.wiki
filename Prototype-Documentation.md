# Documentation

## Vps 

Création des utilisateurs avec `adduser <nom de l'user>`, ajout d'un mot de passe avec `password`

Création du compte prof : 
 
- `useradd vvandens`
- `password adminEphec2021`
- editer le fichier 'etc/sudoers' et ajouter la ligne `vvandens ALL=(ALL) ALL`
- se connecter au compte et ajouter `/home/vvandens/.ssh` la clé publique sur moodle

