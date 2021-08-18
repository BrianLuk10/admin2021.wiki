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

# Responsable 
Brian : https://youtu.be/UBAZbOisy6o
