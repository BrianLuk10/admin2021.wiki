# Documentation
## Organisation des fichiers
L'ensemble des fichiers de configurations se trouvent avec le Dockerfile, ceux-ci sont copiés lors de l'installation d'Asterisk dans le Docker.


## Lancement du service Asterisk
Dans un premier temps, il faut lancer le docker contenant le service VoIP en utilisant la commande suivante : `docker run -idt -p 5082:5060/udp -p 5082:5060/tcp -p 19990-20000 --name voip2 voip2` .<br>
Une fois le docker lancé, le service doit être lancé depuis le container même. Pour entrer dans le container, on utilise la commande `docker exec -it voip2 /bin/bash`.<br>
Dans le docker, nous éxécutons `service asterisk start` puis `service asterisk status` afin de vérifier que le service soit bien lancé.


## Troubleshooting
Pour une vérification active et en temps réel, une fois dans le docker, nous pouvons vérifier ce qu'il se passe en prenant la console d'Asterisk via `asterisk -rvvvvvv`.<br>
Nous pouvons constater lorsqu'un utilisateur se connecte : <br>
![userlogin](https://user-images.githubusercontent.com/50208294/129720836-4fbdf30c-87fe-47f6-971c-ee7617c760b3.PNG)
Nous pouvons également voir les tentatives d'appels en cours : <br>
![call](https://user-images.githubusercontent.com/50208294/129721663-7afa125b-0b5f-48c7-b8c0-428e07f34785.PNG)
Nous pouvons également voir les utilisateurs connectés avec la commande `sip show peers` : <br>
![shopeers](https://user-images.githubusercontent.com/50208294/129721983-f3e58649-2c47-4740-adf6-d0a1680e7578.PNG)
Nous pouvons également voir les cannaux avec la commande `core show channels` : <br>
![showchannels](https://user-images.githubusercontent.com/50208294/129724634-0e52606f-dc85-47d8-ae7a-9194c34873c3.PNG)

<br>
Pour une vérification passive, nous pouvons consulter l'ensemble des appels qui ont été passé dans les logs. Ceux-ci se trouvent dans le fichier `var/log/asterisk/crd-csv/Master.csv`. Les colonnes sont dans l'ordre suivant : la source - la destination - le contexte - l'id de la source - le channel - le channel de destination - l'application utilisée - les dernières données - l'heure de début - l'heure de réponse - l'heure de fin - la durée en seconde - le temps total en secondes - l'action réalisée - les amaflags - l'id unique de l'appel.<br>
Nous pouvons également consulté le journal complet des logs dans le fichier `/var/log/asterisk/full`.

`docker run -idt -p 5082:5060/udp -p 5082:5060/tcp -p 19990-20000 --name voip2 voip2`



