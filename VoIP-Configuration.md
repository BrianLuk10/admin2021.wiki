# Configuration
## Fichiers
La configuration du service de VoIP est répartie en plusieurs fichiers.
- extensions.conf : Il décrit ce qui se passe lorsqu'on appelle un numéro, basé sur les spécifications du plan d'adressage
- features.conf : Il contient des fonctionnalités suppllémentaires, dans notre cas, le transfer d'appel
- logger.conf : Il définit le format pour les logs
- queues.conf : Il contient les options lorsqu'un utilisateur est en attente
- rtp.conf : Il contrôle quels ports Asterisk utilise
- sip.conf : Il contient les options générales de la configuration ainsi que les différents téléphonnes disponibles (repris également dans users.conf)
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




