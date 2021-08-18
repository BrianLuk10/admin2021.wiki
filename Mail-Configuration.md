# Configuration

## Postfix

Modifier le hostname et le myorigin du fichier main.cf pour mettre le nom de domaine

Décommenter smtp ligne 12 dans le fichier master.cf

## Dovecot

Commenter la ligne 30 listen: du fichier dovecot.conf

ajouter les 2 lignes `protocols = imap pop3` `mail_location = maildir:~/Maildir` dans le fichier dovecot.conf

Décommenter `disable_plaintext_auth = yes` et remplacer yes par no

