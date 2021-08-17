# Besoins techniques
D'après le cachier des charges, l'entreprise à besoin d'un service mail. L'entreprise doit pouvoir envoyer des e-mails au moyen d'un serveur SMTP. Les  employés doivent pouvoir accéder à leur mails depuis depuis un serveur POP ou IMAP.<br>
Chaque employé doit disposer de sa propre adresse e-mail au format `nom.prenom@woodytoys.be`. De plus, deux adresses e-mails générales sont demandées : 
- La première contact@woodytoys.be, qui redirige le mail vers la secrétaire
- La seconde b2b@woodytoys.be, qui redirige le mail vers les commerciaux.
<br>
# Besoins fonctionnels
- Serveur mail sous linux SMTP, POP, IMAP (MTA)
- Adresses mails individuelles
- Adresses mails de référence
- Possibilité d'envoyer et recevoir des mails depuis l'intérieur et l'extérieur

# Solutions possibles

## Postfix
Postfix est un service sous licence libre. Il est le système de mail de base de Mac OS, Linux. Il est relativement répandu et souvent utilisé dans les serveurs de mail publiques. De fait la documentation et les forums autour de cette solution sont nombreux.<br>
Postfix est suffisament robuste pour une utilisation professionnelle, de plus il effectue un tri des spams ce qui le rend plus sur. Cependant il ne peut être utilisé que comme SMTP car les fonctions de POP et IMAP ne sont pas présentes.

## Sendmail
Le principal concurrent et anciennement plus populaire que Posfix. Il est également sous license libre et son code source est ouvert. Il est également fort répandu sur les systèmes unix.<br>
Étant plus lent, difficille à installer et maintenir, il s'est fait détroné par Postfix.


## Exim
Exim est un logiciel libre pouvant jouer le rôle de Mail Transfert Agents. Il est tres configurable et comprend des éléments de configuration non présent dans les autres serveurs de mail. Il utilise des ACL (Acces Control List) pour définir des règles plus précises de sécurité au sein même du réseau.


## Dovecot



# Comparatif



# Choix



# Éléments à configurer



# Sources






