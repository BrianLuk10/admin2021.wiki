# Configuration

## Docker

- Crée l'image docker avec `docker build -t <nom d'image> .`

- Lancer le container avec l'image `docker run -itd --name=<nom du container> -p 53:53 -p 143:143 -p 465:465 -p 993:993 -h=<nom de domaine> <nom de l'image>`

## Postfix et Dovecot

Installation de Postfix avec la commande : 

`apt-get install postfix`

choisir la configuration Internet Site

Installation de Dovecot en IMAP et POP3 : 

`apt-get install dovecot-imapd` & `apt-get install dovecot-pop3d`

Changez le hostname pour qu'il corresponde au nom de domaine.

Configurez le main.cf de Postfix et ajouter `home_mailbox = Maildir/` pour que les mails soient envoyés dans le dossier Maildir de l'utilisateur, décommenter également smtp à la ligne 12 dans le fichier master.cf.

Commenter la ligne 30 listen: du fichier dovecot.conf

ajouter les 2 lignes `protocols = imap pop3` `mail_location = maildir:~/Maildir` dans le fichier dovecot.conf

Décommenter `disable_plaintext_auth = yes` et remplacer yes par no

Créez des utilisateurs avec adduser.

Envoyez des mails avec la commande `# echo "<Le contenu du mail>" | mail -s "<sujet>" user@monDomaine.com`

Les mails sont stocké dans le dossier `Maildir/new/` de l'utilisateur, pour les lire, utiliser la commande `sudo cat <chiffre>.<nom de domaine>`

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/preuve%20mail%201.png)

on peut également recevoir les emails des autres domaines : 

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/preuve%20mail%202.png)

