# Analyse

## Besoin

Pour les services internes, nous devons mettre en place:

- Un serveur DNS pour un SOA interne et un résolveur
- Un serveur web pour un site intranet
- Un serveur de base de données qui sera lié à la page php b2b et également à la page intranet.

## Solution 

### Soa interne et résolveur

- Bind : serveur Dns le plus utilisé du monde, conçu spécialement pour les systèmes de type UNIX

- PowerDNS : serveur libre sous licence GNU GPL, permet de gérer des noms de domaine dans une base de donnée PostgreSQL ou MySQL

- Dnsmasq : serveur léger qui apporte des services dns, dhcp ou encore Bootstrap protocol et est facilement configurable

### Web

- Apache : logiciel HTTP libre et multiplateforme très utilisé

- Nginx : logiciel libre open-source de serveur web et de proxy inverse

### Base de donnée

- PostgreSQL  : un système de gestion de base de données relationnelle et objet, logiciel libre disponible sous une licence de type BSD

- MySQL :  un système de gestion de bases de données relationnelles, distribué sous une double licence GLP.

## Choix 

BIND : Nous avons décidé de partir sur Bind car il s'agit d'un serveur DNS gratuit et libre qui possède une documentation complète et qui est également facilement configurable. Elle fournit beaucoup d'outil comme le DNSSEC, l'IPv6. Bind peut également servir de serveur de nom faisant autorité et faisant récursif. Bind est conçu pour les systèmes UNIX mais a subit beaucoup d'évolution et est maintenant compatible sur de nombreux système.

APACHE : Nous avons choisi Apache car celui-ci est plus polyvalent que Nginx, le serveur est également configurable assez facilement, possède une documentation complète. De plus comme nous avons déjà utilisé Apache, nous aurons moins de problème à configurer celui-ci.

MySQL : Nous avons besoin d'un base de donnée facile à implementer, notre choix s'est porté sur Mysql que nous connaissons très bien.
