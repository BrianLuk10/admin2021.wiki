# Schéma réseau
## Schéma
![Réseau](https://user-images.githubusercontent.com/50208294/129967405-e7571fd0-3595-4a07-a31f-258c805ee29f.png)


## Explications
Pour le schéma réseau, nous avons divisé notre réseau en 3 parties : DMZ, Zone interne et Réseau interne. 
La zone DMZ est la zone qui doit être disponible depuis l'extérieur, on y retrouve donc le site b2b ainsi que le site vitrine. De plus, nous avons également ajouté le service mail ainsi que VoIP dans cette zone.
<br>
La zone interne va contenir les différents services dont les employés ont besoin; on y retrouve donc le site ERP, la base de données, le SOA interne.
Cette zone doit être la plus sécurisée.
Afin de protéger la base de données et d'en limiter les accès venant de l'extérieur, un utilisateur spécifique est utilisé par le site b2b. Cet utilisateur n'aura que des autorisations de lecture sur la table client ainsi que la table produit.
<br>
Le réseau interne est consitué des différents postes et appareils répartis au sein de l'entreprise, en suivant l'implémentation physique du site.
<br>
Le plan d'adressage est le suivant

* La zone DMZ est composé d'adresses en 172.16.1.X
Chaque service dispose de sa propre adresse : 
   > - Le site b2b : 172.16.1.2
   > - Le site vitrine : 172.16.1.3
   > - Le service mail : 172.16.1.4
   > - Le SOA externe : 172.16.1.5
   > - Le service VoIP : 172.16.1.6

* La zone interne est composée d'adresses en 192.168.0.X
Chaque service dispose de sa propre adresse au sein du VLAN 0 : 
   > - Le SOA interne : 192.168.0.2
   > - Le site ERP : 192.168.0.3
   > - La e réspmveur : 192.168.0.4
   > - La base de données : 192.168.0.5
* Le réseau interne est composé d'adresses en 192.168.X.Y
Cela va permettre de pouvoir ajouter des utilisateurs en cas de fusion avec une autre entreprise. Chaque service dispose de son propre VLAN. Le nombre total d'adresses autorisé par VLAN est de 254, ce qui est largement suffisant pour subvenir à une fusion.
   > - Le VLAN 01 est attribué à la direction
   > - Le VLAN 02 est attribué au secrétariat
   > - Le VLAN 03 est attribué au service commercial
   > - Le VLAN 04 est attribué au service comptabilité
   > - Le VLAN 05 est attribué à l'atelier
   > - Le VLAN 06 est attribué au hangar







# Schéma prototype
## Schéma
![proto](https://user-images.githubusercontent.com/50208294/129967401-1fc2fd0d-a5d5-4fe9-a42d-9ff2259fbff1.png)

## Explications
Afin de pouvoir bien dissocier les éléments accessibles depuis l'extérieur et l'intérieur, nous avons décidé de mettre toute la DMZ dans un seul et même VPS (celui de Gaëtan) qui sera sécurisé le plus possible.
Un deuxième VPS (celui de Brian) sera utilisé pour les services internes mais également le réseau interne. Ce VPS sera celui qui autorisera le moins d'accès depuis l'extérieur.
Le troisième VPS (celui de Gaël) est utilisé à des fins de tests si besoin.
<br>
Les ports ouverts sur les différents VPS sont : 
* VPS de Gaëtan
   > - 22 SSH
   > - 53 SOA
   > - 80 HTTP
   > - 443 HTTPS
   > - 465 SMTP (25, 587, 465, 2525)
   > - 993 IMAP
   > - 5082 VoIP

* VPS de Brian
   > - 22 SSH
   > - 3316 Base de données

# Déploiement en production
Afin de faciliter le déploiement en usine, un maximum de services sera dockerisé pour pouvoir les déployer en une ligne de commande.

# Responsable
Gaëtan : https://youtu.be/C5K_CMHEx6w ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/ERQYOmjoQsNIir7dzyRzGMYBEgFRpOxxQjA5BJYt_Y_xBg?e=AUNfp2)

