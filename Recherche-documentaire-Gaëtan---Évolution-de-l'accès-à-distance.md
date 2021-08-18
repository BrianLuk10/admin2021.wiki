# Un peu d'histoire
Au début de l'histoire de l'informatique, les machines physiques étaient toujours reliées par câbles aux périphériques permettant de les commander. Petit à petit, les machines sont devenues plus petites et dès 1960, les premières machines sur réseau se sont développées. Afin de ne pas obliger l'utilisateur à se déplacer vers une mahcine, un système d'accès à distance a été mis en place. Telnet fut le premier. Dans les années 70 et 80, les réseaux informatiques se sont développés, rendant les accès à distance plus populaires.<br>
Dans un premier temps, avec l'utilisation de Telnet, une grande confiance entre la machine et le réseau qui la contenait était requise mais cela ne posait pas de problème car chaque réseau était indépendant, nous n'étions pas encore au stade actuel où toutes les machines sont interconnectées via internet.<br>
Dans un second temps, dans les années 90, SSH vient apporter la sécurisation des échanges entre le client et le seveur.


# Telnet
## Les débuts
Telnet, acronyme de TErminaL NETwork, a été créé en 1969 pour permettre de communiquer avec un serveur distant au moyen de lignes de texte. Il se base sur le protocole TCP du réseau et le port 23. Les messages transitants entre le client et le serveur se font en clair : ceci pose des problèmes de sécurité. En 1995, SSH, acronyme de Secure SHell, viendra combler les problèmes.<br>
L'aspect sécurité n'était, dans un premier temps, pas primodridal car Telnet servait à accéder à des serveurs au sein d'un même réseau. Les réseaux n'étant pas encore interconnectés comme actuellement, les échanges de texte en clair n'étaient pas problématiques.<br>

## Utilisation de Telnet actuellement
Actuellement, malgré l'omniprésence de SSH, Telnet n'a pas été abandonné. En effet, il est parfois encore utilisé dans des réseaux internes où la sécurité n'est pas nécessaire car les informations ne sont pas envoyées sur Internet.<br>
Une autre application courante de Telnet actuellement est d'envoyer des requêtes sur des ports différents, ceux de SMTP, HTTP, POP, ... pour tester des serveurs au moyen d'une connexion TCP interactive.

## Dangers
Les données étant échangées en clair, l'utilisation de tcpdump ou wireshark permet d'intercepter l'entierté des communications.<br>
Actuellement, Telnet n'est plus installé par défaut sur les systèmes Linux, il faut donc l'installer manuellement si l'on veut l'utiliser dans un réseau interne ou pour tester des services.


## Principe de fonctionnement
Pour se connecter à un serveur distant sans mot de passe : ```telnet server```. <br>
Pour se connecter à un serveur en utilisant un mot de passe : ```telnet -l username serveur```. Le mot de passe nous est alors demandé.<br>
Dans le cas où l'on veut se connecter sur un autre port : ```telnet server XXXX``` où XXXX représente le numéro de port.<br>

# SSH
## L'évolution de SSH1 à SSH2 et OpenSSH
En 1995, Tatu Ylönen a créé SSH dans sa première version afin de pallier au manque de sécurité de Telnet. Créé dans un premier temps pour son usage personnel, il a rapidement été mis à disposition en Open Source pour d'autres utilisateurs.<br>
SSH se base également sur le protocole TCP mais utilise le port 22. <br>
Dès décembre 1995, la société SSH Communications Security a été fondée afin de développer et commercialiser SSH, rendant alors SSH logiciel propriétaire.<br>
L'évolution du nombre d'utilisateurs de SSH est exponentielle et atteint les 2 millions dès l'an 2000.<br>
En 2006, la seconde version de SSH est mise en place et est adoptée comme standard. SSH2 vient pallier certains manques de sécurité de SSH1 mais surtout ajouter des fonctionnalitéss comme la possibilité d'avoir plusieurs sessions SSH sur le port 22.<br>
Afin de permettre à tout le monde d'utiliser ce protocole, une version open source a également été créée, OpenSSH. Dès 2005, OpenSSH est installé par défaut sur la plupart des systèmes d'exploitation.

## Utilisation de SSH
Les principaux cas d'utilisation de SSH sont : 
- Gestion de serveurs distants
- Transfert sécurisé de fichiers (SCP ou SFTP)
- Connexion sécurisée entre deux ordinateurs
- Télémaintenance d’autres ordinateurs

## Principe de fonctionnement
Il existe deux méthodes pour se connecter à distance avec SSH : 
* La première consiste à se connecter au moyen d'un identifiant et d'un mot de passe
* La seconde au moyen d'un échange de clés

<br>
La première étant similaire à Telnet, ne sera pas décrite. ```ssh user@server``` puis introduire le mot de passe. <br>

<br>
Pour mettre en place la communication par clés, il faut dans un premier temps générer une clé publique et une clé privée sur l'ordinateur client. La commande pour ce faire est ```ssh-keygen -t rsa -b 4096```.<br> Cela va créer une clé avec le protocole de sécurisation RSA2 de 4096 bits. Lors de la création de la clé, il est possible de spécifier un mot de passe pour la clé.<br>
Il faut ensuite copier la clé publique sur le serveur via la commande bash ```ssh-copy-id -i ~/.ssh/id_rsa.pub user@server``` où user représente l'utilisateur  et server l'adresse ip ou le nom du serveur.<br>
Une fois ces deux opérations faites, on peut tester sa connexion via ```ssh user@server```, dans le cas où l'on a indiqué un mot de passe pour la clé, il nous est demandé, ensuite, nous nous trouvons connecté sur le serveur sans avoir à taper de mot de passe.




# Comparatif
|                              |                Telnet                |                  SSH                 |
|------------------------------|:------------------------------------:|:------------------------------------:|
| Acronyme                     | Terminal Network                     | Secure Shell                         |
| Date                         | 1960                                 | 1995 - 2006                          |
| But initial                  | Se connecter à des systèmes distants | Se connecter à des systèmes distants |
| Protocole                    | TCP                                  | TCP                                  |
| Port                         | 23                                   | 22                                   |
| Sécurité                     | Tout en clair                        | Hautement sécurisé                   |
| Mécanisme d'authentification | Mot de passe                         | Mot de passe <br> Clé publique / privée   |
| Environnement d'utilisation  | Réseaux privés non liés à internet   | Tous réseaux                         |



# Sources
* https://www.jeffgeerling.com/blog/brief-history-ssh-and-remote-access , consulté le 17 août 2021
* https://docstore.mik.ua/orelly/networking_2ndEd/ssh/ch01_05.htm , consulté le 17 août 2021
* https://en.wikipedia.org/wiki/Secure_Shell , consulté le 17 août 2021
* https://www.techniques-ingenieur.fr/base-documentaire/technologies-de-l-information-th9/cryptographie-authentification-protocoles-de-securite-vpn-42314210/le-protocole-ssh-h5235/introduction-et-evolution-du-protocole-ssh-h5235niv10001.html , consulté le 17 août 2021
* https://computerz.solutions/le-protocole-ssh/ , consulté le 17 août 2021
* https://fr.wikipedia.org/wiki/Telnet , consulté le 17 août 2021
* https://fr.sawakinome.com/articles/protocols/difference-between-ssh-and-telnet.html , consulté le 17 août 2021
* http://www.ordinateur.cc/r%C3%A9seaux/FTP-et-Telnet/66458.html , consulté le 17 août 2021
* https://www.computerhope.com/unix/utelnet.htm#examples , consulté le 17 août 2021

