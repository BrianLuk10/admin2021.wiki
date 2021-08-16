# Configuration
## Fichiers
La configuration du service de VoIP est répartie en plusieurs fichiers.
- extensions.conf : Il décrit ce qui se passe lorsqu'on appelle un numéro, basé sur les spécifications du plan d'adressage
- features.conf : Il contient des fonctionnalités suppllémentaires, dans notre cas, le transfer d'appel
- logger.conf : Il définit le format pour les logs
- queues.conf : Il contient les options lorsqu'un utilisateur est en attente
- rtp.conf : Il contrôle quels ports Asterisk utilise
- users.conf : Il contient la configuration des utilisateurs basée sur le plan d'adressage ci-joint
- voicemail.con : Il contient la configuration des messageries vocales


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
Afin de créer notre service VoIP, nous sommes partis d'une image Ubuntu 18.04 sur laquelle nous avons installé Asterisk ainsi que les différents éléments nécessaire à son bon fonctionnement.
## Les fichiers de configurations
## sip.conf
C'est dans ce fichier que l'on retrouve les paramêtres généraux mais également les différents téléphonnes disponibles.<br>
On retrouve également le modèle pour ajouter un utilisateur.
![sipconf](https://user-images.githubusercontent.com/50208294/129593118-eb9155a0-ef1a-410c-862a-cc40488e0dfc.PNG)

## users.conf
C'est dans ce fichier que l'on retrouve l'ensemble des utilisateurs ainsi que leur configuration.
![usersconf](https://user-images.githubusercontent.com/50208294/129597937-be481b36-11fe-4941-aaff-2e80781a7c93.PNG)

## extensions.conf
C'est dans ce fichier que l'on va définir ce qu'il se passe lorsque quelqu'un appelle quelqu'un d'autre.
Dans la majorité des cas, la première chose est de faire sonner le téléphonne,  la seconde est de 




