# Sécurité

## type d'attaque sur la VoIP

- DoS (deny of service) : attaque qui s'adresse à tous outils informatisés, le but est de rendre le service VoIP hors d'usage, l'attaquant crée un bot qui va appeler puis couper le service VoIP pour qu'elle soit submergé d'appel qui le rendra hors service.

- malware et virus : endommage tout le système si celle-ci est mal sécurisé, elle permet entre autres de voler des données et d'avoir accès à des informations non autorisées.

- les écoutes non autorisées (man in the middle) : attaque où le hacker se trouve entre les 2 machines communicantes et peut écouter les informations qui circulent. 

## contre mesure des types d'attaque identifié

- Pour gérer le DoS, on peut mettre en place des protocoles de sécurité comme SBC (Session Border Controller) qui va gérer le trafic des appels pour éviter tout surcharge.

- Pour gérer les virus, c'est de mettre en place des firewalls, elle permettent de garantir intégrité du système VoIP, elle filtre les informations et détecte les comportement inhabituels.

- Pour gérer les écoutes, on peut crypter les données et les voix des appels VoIP avec TLS qui permet de sécuriser le trafic ou utiliser un VPN qui fournit un tunnel sécurisé et crypté.

## solution mise en place

1. Changer le port 5060 à 5082

2. Installation de fail2ban qui permet de restreindre l'accès, cela limite les risques d'intrusion suite à une limitation de connexion en bannissent les adresses ip qui tentent de se connecter à répétition.

Installer Fail2ban sur Asterix, fail2ban va s'inspirer des logs d'asterix, si elle recoit trop de réponse, celui-ci bloque l'ip de la personne qui essaye de rentrer.


- installer fail2ban `apt-get install fail2ban`

- crée un fichier log Asterix pour fail2ban et ajouter dans /etc/asterisk/logger.conf la ligne `fail2ban => notice,security`

- recharger le serveur `asterisk -rx 'logger reload'`

- crée un "jail", il suffit de crée un fichier .conf dans /etc/fail2ban/jail.d/ et ajouter 

```
[asterisk-provya]
enabled  = true
ignoreip = 127.0.0.1 1.2.3.4
filter   = asterisk
action   = iptables-allports[name=asterisk, protocol=all]
logpath  = /var/log/asterisk/fail2ban
findtime  = 10m
maxretry = 3
bantime  = 360m 
```

- `[asterisk-provya]` est le nom du jail
- `enabled = true` signifie que le jail est activé
- `ignoreip` est la liste des adresses IP sources qui ne doivent pas être prises en compte par fail2ban. Il s'agit généralement des adresses IP légitimes comme l'adresse IP de notre connexion Internet ou d'un serveur VPN, par exemple.
- `filter` est le nom du filtre qu'on va utiliser, asterisk est un filtre qui est déjà préexistant dans fail2ban qui est bien fait de base.
- `action` l'action qu'on va utiliser, `iptables-allports[name=asterisk, protocol=all]` il s'agit d'une action préexistante dans fail2ban, la règle de filtrage iptables comportera le mot clef "asterisk" et bloquera tous les ports de notre serveur pour l'adresse IP source incriminée (protocol=all).
- `logpath` le chemin où se trouveront les tentatives d'intrusion.
- `findtime` la durée sur laquelle le nombre de tentatives de connexion qui va être prise en compte, 10 minutes dans notre cas.
- `maxretry` nombre de tentative de connexion, içi 3.
- `bantime` temps de bannissement, içi 360 minutes donc 6 heures. 

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/commande%20fail2ban.png)

les différentes commandes pour fail2ban : 

- `service fail2ban status` pour voir si fail2ban tourne
- `fail2ban-client status` pour voir les jails actifs
- `fail2ban-client status <nom du jail>` voir les adresses ip bannis par ce jail


# Responsable 
Brian : https://youtu.be/UBAZbOisy6o
