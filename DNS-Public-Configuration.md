# Etat de configuration

## Configuration du Dockerfile 
Fichier de configuration du dockerfile pour choisir une image ubuntu et créer un container de notre dns
![Dockerfile](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/Dockerfile%20dns.png)

## Configuration du named.conf
Fichier de configuration principal de Bind9, permet d'ajouter les autres fichiers de configuration comme named.conf.local, named.conf.default-zone, named.conf.options

## Configuration du named.conf.local
Fichier de configuration local de Bind9. Permet de déclarer les zones à mettre en place.

## Configuration du named.conf.options
Fichier de configuration, permet de définir les access-lists, d'activer ou non la récursion, l'ipv4, ipv6, ...etc.
![named.conf.options](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/named%20conf%20option.png)

## Configuration du fichier de zone db.tm1-5.ephec-ti.be
Contient des directives et des ressources records.
![db](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/db%20tm1-5.png)

# Responsable
Brian : https://youtu.be/fBbrxJKzz0U
