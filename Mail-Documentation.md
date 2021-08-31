# Documentation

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

Configurez le main.cf de Postfix et ajouter `home_mailbox = Maildir/` pour que les mails soient envoyés dans le dossier Maildir de l'utilisateur

Créez des utilisateurs avec adduser.

Envoyez des mails avec la commande 
```
telnet <adresse ip> 25
ehlo <serveur d'où on vient>
mail from:<notre mail>
rcpt to:<mail du destinataire>
data
subject:<sujet>
<corps du mail>
.
quit
```

ou

 `# echo "<Le contenu du mail>" | mail -s "<sujet>" user@monDomaine.com`

Pour changer les comptes utilisateurs, on utilise la commande `su - <nom de l'utilisateur>`

Les mails sont stocké dans le dossier `Maildir/new/` de l'utilisateur, pour les lire, utiliser la commande `sudo cat <chiffre>.<nom de domaine>`

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/preuve%20mail%201.png)

on peut également recevoir les emails des autres domaines : 

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/preuve%20mail%202.png)

# Reponsable 
Brian : https://youtu.be/aUDkOFx03s8