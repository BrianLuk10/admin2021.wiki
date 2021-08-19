# Vulnérabilités les plus courantes
## 1.Déni de service
Le principe est de submerger les ressources du système pour qu'il ne puisse plus répondre aux demandes légitimes.

## 2.Injection SQL
Le principe est d'injecter du code SQL dans les différents champs d'un formulaire afin de détruire la base de données ou d'en récupérer des informations.

## 3.Man in the middle
Le principe est de faire transiter le trafic par un ordinateur autre pour écouter / intercepter / modifier le traffic entre le client et le serveur.

## 4.Hameconnage
Le principe est d'envoyer des e-mails ressemblant à ceux d'une société reconnue pour récupérer les informations des clients.

## 5.Cross site scripting
Le principe est de demander au navigateur d'éxcécuter un script malveillant afin de modifier les formulaires ou d'éxcécuter un malware en arrière-plan.

## 6.Mauvaise configuration de la base de données
Le principe est d'utiliser une base de données mal sécurisée soit par l'utilisation d'un compte root ou le port 3306 non changé

 

# Sécurités mises en place

## HTTPS
Les deux sites ont été sécurisés via certbot afin d'obtenir des certificats HTTPS et ainsi crypter les informations qui sont échangées entre le client et le serveur. Cela permet d'éviter les attaques de type Man in the middle.<br>
De plus, afin d'éviter des échanges en HTTP, les sites redirigent le traffic en HTTPS.

## Utilisation de PDO_mysql
Ce pilote va créer une couche d'abstraction entre le formulaire et la base de données, ce qui va permettre d'éviter les injections SQL.

## Mise en place de Fail2ban
Cela fait également partie de la sécurisation du prototype.<br>
Fail2ban va permettre, quand il est activé pour Apache, de blacklister une adresse ip pendant un temps donné. Dans notre cas, la configuration pour les attaques sur Apache est configurée pour qu'en cas de trop nombreuses requêtes sur une courte période, l'adresse ip soit bannie.

## Base de données
La base de données est protégée de trois manières différentes.<br>
Dans un premier temps, le site b2b se connecte avec un utilisateur propre qui n'a comme permission que la seule lecture sur la table 'clients'.<br>
Dans un second temps, la base de données n'est pas accessible depuis le port 3306 mais le 3316, afin d'éviter des attaques par brute force.<br>
Dans un troisième temps, l'utilisateur root ne peut se connecter que depuis un terminal sur la machine hôte et non depuis l'extérieur.

# Responsable
Gaëtan : https://youtu.be/P37jY4widyg ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/EcqpWD-VqdhHswxt_UA4Bg0Bi2PH6P5RXC5x8kybYzAjKQ?e=K1l12h)