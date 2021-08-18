# Besoins techniques

L'entreprise Woodytoys a besoin d'une configuration DNS pour son entreprise, le Dns a un SOA interne, un SOA externe et un résolveur.

## Solution possibles

1. Bind9 : serveur DNS le plus utilisé, logiciel libre et disponible sur les plateformes linux
2. PowerDNS : programme en C++ qui offre plusieurs possibilités
3. Dnsmasq : outil léger qui propose plusieurs services comme la mise en cache DNS, le DHCP ou le transfert DNS
4. Unbound : un résolveur DNS validateur, cache, récursif.

## Différences entre les solutions

Bind9 : peut servir en tant que name server autoritaire ou récursif. Possède des features comme l'ipv6, dnssec ou tig transfers. Pensé pour les appareils Unix.

PowerDNS : écrit en C++, similaire et rivalise avec Bind9 mais ne possède pas d'interface comme ce dernier : tout se fait par ligne de commande.

Dnsmasq : logiciel gratuit avec le serveur Dns le plus léger et facilement configurable, peut fonctionner en tant que serveur DHCP, recommandé pour des petits réseaux.

Unbound : écrit en java puis réécrit en C, utilise les dernières technologies mais contrairement à Bind9, il sert uniquement en récursif.

## Choix de la solution

Bind9 car il s'agit du service le plus utilisé, est plutôt simple à configurer et il existe beaucoup de solutions si on a des problèmes. L'installation est rapide et simple car le service peut être distribué dans les plateformes Linux et UNIX.

## Configuration

- [X] Installer Bind9
- [X] Créer un container Docker
- [X] Changer les fichiers pour que cela corresponde (named.conf)
- [X] Créer le fichier de la zone et la configurer
- [X] Vérifier si tout est correcte avec la commande ```named-checkzone```
- [X] Vérifier si le SOA fonctionne avec la commande ```dig``` ou ```nslookup```