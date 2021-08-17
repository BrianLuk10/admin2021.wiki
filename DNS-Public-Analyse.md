# Besoins techniques

L'entreprise Woodytoys a besoin d'une configuration DNS pour son entreprise, le Dns a un SOA interne, un SOA externe et in résolveur.

## solution possible

1. Bind9 : serveur DNS le plus utilisé, logiciel libre et est disponible sur les plateformes linux
2. PowerDNS : programme en C++ qui offre plusieurs possibilités
3. Dnsmasq : outil léger qui propose plusieurs services comme la mise en cache DNS le DHCP ou le transfert DNS
4. Unbound : un résolveur DNS validateur, cache, récursif.

## différence entre les solutions

Bind : peut servir en tant que name server autoritaire ou récursif. Possède des features comme l'ipv6, dnssec ou tig transfère. Pensé pour les appareils Unix.

Dnsmasq : logiciel gratuit avec le serveur Dns le plus léger et facilement configurable, peut fonctionner en tant que serveur DHCP, recommandé pour des petits réseaux.

PowerDNS : écrit en C++, similaire et rivalise avec Bind mais ne possède pas d'interface comme ce dernier, tout se fait par ligne de commande.

Unbound : écrit en java puis réécrit en C, utilise les dernières technologie mais contrairement à Bind, il sert uniquement en récursif.

## choix de la solution

Bind9 car il s'agit du service le plus utilisé, elle est plutôt simple à configurer, il existe beaucoup de solution si on a des problèmes, l'installation est rapide et simple car le service peut être distribuer dans les plateformes linux et UNIX.

## configuration

Installer bind9

Créer un container Docker

Changer les fichiers pour que cela corresponde (named.conf)

Créer le fichier de la zone et la configurer

vérifier si tout est correcte avec la commande ```named-checkzone```

vérifier si le SOA fonctionne avec la commande ```dig``` ou ```nslookup```