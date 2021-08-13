# Etat de configuration

## Configuration du Dockerfile 
fichier de configuration du dockerfile pour choisir une image ubuntu et crée un container de notre dns

## Configuration du named.conf
fichier de configuration principal de bind9, permet d'ajouter les autres fichiers de configuration comme named.conf.local, named.conf.default-zone, named.conf.options

## Configuration du named.conf.local
Fichier de configuration local de bind9. Permet de déclarer les zones à mettre en place.

## Configuration du named.conf.options
Fichier de configuration, permet de définir les access-lists, d'activé ou non la récursion, l'ipv4, ipv6, ...etc.

## Configuration du fichier de zone db.tm1-5.ephec-ti.be
Contient des directives et des ressources records.

# Problème

Le Dns fonctionne mais pas sur son container avec Docker, l'image a été build sans erreur, le container tourne sans problème, les configurations semblent correctes, mais le dns ne fonctionne pas. Il n'y a aucun message d'erreur.