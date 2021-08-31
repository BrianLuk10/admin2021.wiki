# Plan d'adressage
| **Qui**                | **Identifiant VoIP** | **Spécification**                                                                      |
| ---------------------- | -------------------- | -------------------------------------------------------------------------------------- |
| **Direction**          | 601                  | Ne reçoit que de la secrétaire<br> Appel intérieur et extérieur                        |
| **Secrétariat**        | 605                  | Transmet vers le directeur<br> Peut recevoir de l’extérieur<br> Appel intérieur et extérieur |
| **Service commercial** | 610                  | Appel intérieur et extérieur                                                           |
| **Commercial 1**       | 611                  | Appel intérieur et extérieur                                                           |
| **Commercial 2**       | 612                  | Appel intérieur et extérieur                                                           |
| **Service comptable**  | 620                  | Reçoit les appels extérieurs et transmet sur le premier poste libre                    |
| **Comptable 1**        | 621                  | Appel intérieur et extérieur                                                           |
| **Comptable 2**        | 622                  | Appel intérieur et extérieur                                                           |
| **Hangar**             | 630                  | Appel intérieur                                                                        |
| **Atelier**            | 640                  | Appel intérieur                                                                        |


# Création du service
## Dockerfile
Afin de créer notre service VoIP, nous sommes partis d'une image Ubuntu 18.04 sur laquelle nous avons installé Asterisk ainsi que les différents éléments nécessaires à son bon fonctionnement.
## Les fichiers de configuration
## sip.conf
C'est dans ce fichier que l'on retrouve les paramêtres généraux mais également les différents téléphones disponibles.<br>
On retrouve également le modèle pour ajouter un utilisateur.

![sipconf](https://user-images.githubusercontent.com/50208294/129593118-eb9155a0-ef1a-410c-862a-cc40488e0dfc.PNG)

## users.conf
C'est dans ce fichier que l'on retrouve l'ensemble des utilisateurs ainsi que leur configuration.

![usersconf](https://user-images.githubusercontent.com/50208294/129597937-be481b36-11fe-4941-aaff-2e80781a7c93.PNG)

## extensions.conf
C'est dans ce fichier que l'on va définir ce qu'il se passe lorsque quelqu'un appelle quelqu'un d'autre.

![extensionsconf](https://user-images.githubusercontent.com/50208294/129708852-558c71c4-0d20-4cd0-b1d2-bf2e043e6f7f.PNG)

La première chose est d'accepter l'appel sur le serveur "Answer", la seconde est d'appeller l'utilisateur que l'on tente de joindre "Dial" avec une option pour le time out en cas de non-réponse. S'il n'y a pas eu de réponse, la troisième chose est d'envoyer vers la boîte vocale de l'utilisateur. La dernière chose est de raccrocher l'appel.<br>
Afin de réaliser ce dial plan, nous nous sommes basés sur les instructions du cahier des charges.<br>
La méthode utilisée n'est pas la meilleure car nous définissons pour chaque personne quelles actions elle peut faire; cependant cela nous permet de bien respecter chaque demande du cachier des charges. Une version simplifiée du dialplan en utilisant les masques pour les numéros serait plus adéquate.

## voicemail.conf
C'est dans ce fichier que l'on va définir les prorpiétés des messageries des utilisateurs.

![voicemailconf](https://user-images.githubusercontent.com/50208294/129719175-b48fd241-96da-455c-b5da-7ec8cb2b90d5.PNG)

## rtp.conf
C'est dans ce fihcier que l'on va définir les ports RTP pouvant être utilisés.

![rtpconf](https://user-images.githubusercontent.com/50208294/129719337-131a406d-24cf-4a5f-9f80-053334ad2a3d.PNG)

## features.conf
C'est dans ce fichier que l'on va définir quelles sont les différentes fonctionnalités.

![featuresconf](https://user-images.githubusercontent.com/50208294/129719567-03234211-7a5f-4591-ba4e-23cfa655f90f.PNG)

Dans notre cas, nous avons autorisé le transfert d'appel.

# Responsable
Gaëtan : https://youtu.be/0UXeHAzav0M ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/EdwzfAficN1Hq7TPEfkXl6EBGZcCJQuhcjr0oX6vsxxcMQ?e=h7beL7) <br>
Suite au changement de port dans sip.conf la voip est de nouveau fonctionnelle : https://youtu.be/QzywgV7dnnA ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/ESMF71fdB5RLh7U6I7v0zLkBHzKH5dy5sLNnk7yXPxlCyw?e=Q7sLt9)<br>
Preuve de redirection des appels vers le directeur ainsi que sonenr sur un service : https://youtu.be/s4oVDWGTKv4


