# Schéma réseau
## Schéma
![Réseau](https://user-images.githubusercontent.com/50208294/127876582-a5dafbaa-452a-4df7-b35b-a8a8704ec25d.png)

## Explications
Pour le schéma réseau, nous avons divisé notre réseau en 3 parties : DMZ, Zone interne et Réseau interne. 
La zone DMZ est la zone qui doit être disponible depuis l'extérieur, on y retrouve donc le site b2b ainsi que le site vitrine. De plus nous avons également ajouté le service mail ainsi que VoIP dans cette zone.
<br>
La zone interne va contenir les différents services dont les employés ont besoins, on y retrouve donc le site erp, la base de données, le SOA interne.
<br>
Le réseau interne est consitué des différents postes et appareils répartis au sein de l'entreprise.

<br>
Le plan d'adressage est le suivant : 
* La zone DMZ est composé d'adresse en 172.16.1.X
Chaque service dispose de sa propre adresse
   > Le site b2b : 172.16.1.1
   > Le site vitrine : 172.16.1.2
   > Le service mail : 172.16.1.3
   > Le SOA externe : 172.16.1.4
   > Le service VoIP : 172.16.1.5

* La zone interne est composé d'adresse en 192.168.0.X
Chaque service dispose de sa propre adresse au sein du VLAN 0
   > La base de données : 192.168.0.1
   > Le SOA interne : 192.168.0.2
   > Le site erp : 192.168.0.3
* Le réseau interne est composé d'adresse en 192.168.X.Y
Cela va permettre de pouvoir ajouter des utilisateurs en cas de fusion avec une autre entreprise. Chaque service dispose de son propre VLAN. Le total d'adresse autorisé par VLAN est de 254, ce qui est largement suffisant pour subvenir à une fusion.
   > Le VLAN 01 est attribué à la direction
   > Le VLAN 02 est attribué au secrétariat
   > Le VLAN 03 est attribué au service commercial
   > Le VLAN 04 est attribué au service comptabilité
   > Le VLAN 05 est attribué à l'atelier
   > Le VLAN 06 est attribué au hangar







# Schéma prototype
## Schéma
![proto](https://user-images.githubusercontent.com/50208294/127876573-79ae8b4f-18e1-4719-af15-fb174c019bd0.png)

## Explications
