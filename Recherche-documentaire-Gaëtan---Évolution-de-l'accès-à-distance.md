# Un peu d'histoire
Au début de l'histoire de l'informatique, les machines physiques étaient toujours reliées aux périphériques permettant de les commander. Petit à petit, les machines sont devenues plus petites et dès 1960, les premières machines sur réseaux se sont développées. Afin de ne pas obliger l'utilisateur à se déplacer vers une mahcine, un système d'accès à distance a été mis en place. Telnet fut le premier, dans les années 70 et 80, les réseaux informatiques se sont développés, rendant les accès à distance plus populaire.<br>
Dans un premier temps, avec l'utilisation de Telnet, une grande confiance entre la machine et le réseau qui la contenait était requise mais cela ne posait pas de problème car chaque réseau était indépendant, nous n'étions pas encore au stade actuel où toutes machines est interconnectées via internet.<br>
Dans un second temps, SSH vient apporter la sécurisation des échanges entre le client et le seveur dans les années 90.


# Telnet
## Les débuts
Telnet, accronyme de TErminal NETwork, a été créé en 1969 pour permettre de communiquer avec un serveur distant au moyen de ligne de texte. Il se base sur le protocole TCP du réseau et le port 23. Les messages transitants entre le client et le serveur se font en clair, ce qui pose des problèmes de sécurité, SSH viendra combler ceux-ci par la suite en 1995.<br>
L'aspect sécurité n'était dans un premier temps pas primodridal car Telnet servait à accéder à des serveurs au sein d'un même réseau. Les réseaux n'étant pas encore interconnectés comme actuellement, les échanges de texte en clair n'étaient pas problématiques.<br>

## Utilisation de Telnet actuellement
Actuellement, malgré l'omniprésence de SSH, Telnet n'a pas été abandonné. En effet, il est parfois encore utilisé dans des réseaux internes ou la sécurité n'est pas nécessaire car les informations ne sont pas envoyées sur Internet.<br>
Une autre application courante de Telnet actuellement est d'envoyer sur des ports différents, ceux de SMTP, HTTP, POP, ... pour tester des serveurs au moyen d'une connexion TCP interactive.

## Dangers
Les données étant échangées en clair, l'utilisation de tcpdump ou wireshar permet d'intercépter l'entierté des communications.<br>
Actuellement, telnet n'est plus installé par défaut sur les systèmes Linux, il faut donc l'installer manuellement si l'on veut l'utiliser dans un réseau interne ou pour tester des services.

# Rlogin


# SSH
En 1995, Tatu Ylönen a créé SSH dans sa première version afin de pallier au manque de sécurité de Telnet. SSH a été créé avec 



# Comparatif




# Sources
* https://www.jeffgeerling.com/blog/brief-history-ssh-and-remote-access , consulté le 17 août 2021
* https://docstore.mik.ua/orelly/networking_2ndEd/ssh/ch01_05.htm
* https://en.wikipedia.org/wiki/Secure_Shell
* https://www.techniques-ingenieur.fr/base-documentaire/technologies-de-l-information-th9/cryptographie-authentification-protocoles-de-securite-vpn-42314210/le-protocole-ssh-h5235/introduction-et-evolution-du-protocole-ssh-h5235niv10001.html
* https://computerz.solutions/le-protocole-ssh/
* https://fr.wikipedia.org/wiki/Telnet
* https://fr.sawakinome.com/articles/protocols/difference-between-ssh-and-telnet.html
* http://www.ordinateur.cc/r%C3%A9seaux/FTP-et-Telnet/66458.html

