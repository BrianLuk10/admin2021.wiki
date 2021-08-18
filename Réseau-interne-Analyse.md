# Analyse

## Besoin

Pour les services internes, nous devons mettre en place:

- Un serveur DNS pour un SOA interne et un résolveur
- Un serveur web pour un site intranet
- Un serveur de base de données qui sera lié à la page php b2b et également à la page intranet.

## Solution 

### Soa interne et résolveur

- Bind : serveur Dns le plus utilisé du monde, conçu spécialement pour les systèmes de type UNIX. Ce sont les utilisateurs qui contribuent à le mettre à jour. Les serveurs BIND9 peuvent être récursifs et peut faire autorité, contient de nombreux outils comme le DNSSEC, l'IPv6. L'avantage de Bind est qu'il est multiplateforme.

- PowerDNS : serveur libre sous licence GNU GPL, permet de gérer des noms de domaine dans une base de donnée PostgreSQL ou MySQL, PowerDNS fournit un DNS faisant autorité, une résolution DNS, une API de gestion de zone et d'enregistrement et un outil de débogage.

- Dnsmasq : serveur léger qui apporte des services dns, dhcp ou encore Bootstrap protocol et est facilement configurable. Il prend également en charge l'IPv6, le TFTP, le DNSSEC et d'autres outils, il est recommandé sur des petits réseaux.

### Web

- Apache : logiciel HTTP libre et multiplateforme très utilisé

- Nginx : logiciel libre open-source de serveur web et de proxy inverse, il est plus rapide qu'apache.

### Base de donnée

- PostgreSQL  : un système de gestion de base de données relationnelle et objet, logiciel libre disponible sous une licence de type BSD

- MySQL :  un système de gestion de bases de données relationnelles, distribué sous une double licence GLP.

## Choix 

BIND : Nous avons décidé de partir sur Bind car il s'agit d'un serveur DNS gratuit et libre qui possède une documentation complète et qui est également facilement configurable. Elle fournit beaucoup d'outil comme le DNSSEC, l'IPv6. Bind peut également servir de serveur de nom faisant autorité et faisant récursif. Bind est conçu pour les systèmes UNIX mais a subit beaucoup d'évolution et est maintenant compatible sur de nombreux système.

APACHE : Nous avons choisi Apache car celui-ci est plus polyvalent que Nginx, le serveur est également configurable assez facilement, possède une documentation complète. De plus comme nous avons déjà utilisé Apache, nous aurons moins de problème à configurer celui-ci. De plus l'avantage de celui-ci comparé à Nginx est qu'elle supporté sur tout les OS. Nginx est "trop" performant pour ce dont on a besoin.
 
MySQL : Nous avons besoin d'un base de donnée facile à implémenter, notre choix s'est porté sur Mysql que nous connaissons très bien. De plus, celui-ci est performant et possède une documentation très complète.

# Responsable
Brian : https://youtu.be/120NV463r-I