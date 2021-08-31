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
Les deux sites ont été sécurisés via Certbot afin d'obtenir des certificats HTTPS et ainsi crypter les informations qui sont échangées entre le client et le serveur. Cela permet d'éviter les attaques de type Man in the middle.<br>
De plus, afin d'éviter des échanges en HTTP, les sites redirigent le traffic en HTTPS.<br>


Pour configurer Certbot, celui-ci a été installé directement dans le docker via la commande `apt-get install certbot python3-certbot-apache`.<br>
Ensuite pour configurer Certbot, cela se fait presque automatiquement lorsque l'on lance Certbot `certbot --apache`. Il faut introduire l'email du responsable, dans ce cas-ci 'he201732@students.ephec.be', acceptez les conditions de Certbot. Certbot va trouver les deux sites qu'il doit sécuriser. <br>
![certbot1](https://user-images.githubusercontent.com/50208294/131486964-2d46e4d0-69ae-4f9a-b47c-269a7814c7f0.PNG)
<br>
Une fois cette opération réalisée, on peut voir que nos sites sont désormais avec un certificat SSL.<br>
![certbotsites](https://user-images.githubusercontent.com/50208294/131487311-e0404645-20f7-4440-bf7c-f5966b8a65cc.PNG)
<br>
Il faut cependant tenir compte que ces certificats ne sont valabes que 90 jours et qu'ils doivent être renouvelés passé ce délai. De plus, Certbot modifie les fichiers afin que le traffic HTTP soit redirigé vers HTTPS automatiquement.<br>
![certbotb2l](https://user-images.githubusercontent.com/50208294/131487772-a7982a5c-34ab-4626-b4ac-81ffe5d74a00.PNG)
![certbotb2bssl](https://user-images.githubusercontent.com/50208294/131487775-1e059a24-0ccb-432d-ac2b-e8de59d00ca7.PNG)
<br>


## Utilisation de PDO_mysql
Ce pilote va créer une couche d'abstraction entre le formulaire et la base de données, ce qui va permettre d'éviter les injections SQL. PDO mysql va protéger des injections en ne prenant pas directement en compte ce qui a été introduit par l'utilisateur mais en validant les données, en préparant la requete et puis en liant les 2.<br>
Les résultats de la requête sont ensuite parcourus par le code PHP pour comparer le hash des mots de passes.<br>
![php](https://user-images.githubusercontent.com/50208294/131489352-657d560f-d7ad-4e22-a3af-34351cb25481.PNG)


## Mise en place de Fail2ban
Cela fait également partie de la sécurisation du prototype.<br>
Fail2ban va permettre, quand il est activé pour Apache, de blacklister une adresse ip pendant un temps donné. Dans notre cas, la configuration pour les attaques sur Apache est configurée pour qu'en cas de trop nombreuses requêtes (10) sur une courte période, l'adresse ip soit bannie.<br>
![fail2banpache](https://user-images.githubusercontent.com/50208294/131490858-eda67e0f-481a-45b7-bdb8-693e737b5c68.PNG)


## Base de données
La base de données est protégée de trois manières différentes.<br>
Dans un premier temps, le site b2b se connecte avec un utilisateur propre qui n'a comme permission que la seule lecture sur la table 'clients'.<br>
Dans un second temps, la base de données n'est pas accessible depuis le port 3306 mais le 3316, afin d'éviter des attaques par brute force.<br>
Dans un troisième temps, l'utilisateur root ne peut se connecter que depuis un terminal sur la machine hôte et non depuis l'extérieur.

# Responsable
Gaëtan : https://youtu.be/P37jY4widyg ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/EcqpWD-VqdhHswxt_UA4Bg0Bi2PH6P5RXC5x8kybYzAjKQ?e=K1l12h)