# Sécurité

Changer le port 5060 à 5082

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


# Responsable 
Brian : https://youtu.be/UBAZbOisy6o
