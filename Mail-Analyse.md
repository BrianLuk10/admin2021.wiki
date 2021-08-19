# Besoins techniques
D'après le cachier des charges, l'entreprise a besoin d'un service mail. L'entreprise doit pouvoir envoyer des e-mails au moyen d'un serveur SMTP. Les  employés doivent pouvoir accéder à leur mails depuis un serveur POP ou IMAP.<br>
Chaque employé doit disposer de sa propre adresse e-mail au format `nom.prenom@woodytoys.be`. De plus, deux adresses e-mails générales sont demandées : 
- La première contact@woodytoys.be, qui redirige le mail vers la secrétaire
- La seconde b2b@woodytoys.be, qui redirige le mail vers les commerciaux.
<br>

# Besoins fonctionnels
* Serveur mail sous linux SMTP, POP, IMAP (MTA)
* Adresses mails individuelles
* Adresses mails de référence
* Possibilité d'envoyer et recevoir des mails depuis l'intérieur et l'extérieur

# Solutions possibles

## Postfix
Postfix est un service sous licence libre. Il est le système de mail de base de Mac OS, Linux. Il est relativement répandu et souvent utilisé dans les serveurs de mails publiques. De fait la documentation et les forums autour de cette solution sont nombreux.<br>
Postfix est suffisament robuste pour une utilisation professionnelle, de plus il effectue un tri des spams ce qui le rend plus sûr. Cependant il ne peut être utilisé que comme SMTP car les fonctions de POP et IMAP ne sont pas présentes.

## Sendmail
Le principal concurrent et anciennement plus populaire que Posfix. Il est également sous license libre et son code source est ouvert. Il est également fort répandu sur les systèmes unix.<br>
Étant plus lent, difficille à installer et maintenir, il s'est fait détroner par Postfix.


## Exim
Exim est un logiciel libre pouvant jouer le rôle de Mail Transfert Agents. Il est tres configurable et comprend des éléments de configuration non présents dans les autres serveurs de mail. Il utilise des ACL (Acces Control List) pour définir des règles plus précises de sécurité au sein même du réseau.


## Dovecot
Logiciel libre utilisé comme complément à Postix afin de fournir un support POP3 et IMAP au serveur mail. Il est très axé sur la sécurité et supporte le SSL, plusieurs méthodes d'authentification ainsi que l'IPv6. Il est le service IMAP le plus utilisé.


# Comparatif
|          | Accessibilité |      Licence     |       Support       |    Protocoles    |                   Avantages                  |                  Désavantages                  | Documentation |
|:--------:|:-------------:|:----------------:|:-------------------:|:----------------:|:--------------------------------------------:|:----------------------------------------------:|:-------------:|
| Postfix  | Open source   | Libre IBM        | Unix Mac OS         | SMTP             | - Sécurité des spams <br> - Simple à configurer   | - Peu de personnalisation <br> - Pas de IMAP / POP3 | Complète      |
| Sendmail | Open source   | Sendmail license | Unix                | SMTP             | - Portabilité <br> - Simple à configurer          | - Sécurité <br> - Lent                              | Correcte      |
| Exim     | Open source   | GNU GPL          | Unix Mac OS Windows | SMTP IMAP / POP3 | - Beaucoup de configuration  <br> - Robuste        | - Pas de load balancing                        | Faible        |
| Dovecot  | Open source   | MIT LGPL         | Unix Mac OS         | IMAP / POP3      | - Complément à Postfix <br> - Support IPv6 et SSL |                                                | Correcte      |


# Choix
Nous avons décidé d'utiliser Postfix avec Dovecot. Ce choix se justifie dans un premier temps par la quantité et la qualité de la documentation disponible afin de paramétrer au mieux ce service mail. De plus, ces deux serveurs de mail sont open source et gratuits. Ils présentent nativement des éléments de sécurité.<br>
La combinaison des deux serveurs, Postfix pour le SMTP et l'envoi de mail et Dovecot pour l'IMAP et la consultation des mails depuis l'intérieur ou l'extérieur de la société nous permettra de garantir un service mail fiable et complet pour la société WoodyToys.


# Éléments à configurer
- [x] Ajout d'un RR de type MX dans le DNS
- [x] Installation de Postfix
- [x] Configuration de Postfix
- [x] Test d'envoi de mails
- [x] Installation de Dovecot
- [x] Configuration de Dovecot
- [x] Test de réception de mails
- [ ] Création des adresses mails employés et de référence
- [ ] Chiffrement des mails
- [x] Anti-spam


# Sources
- https://www.linuxlinks.com/best-free-open-source-email-servers/ , consulté le 10 août 2021
- https://www.linuxlinks.com/Exim/ , consulté le 10 août 2021
- https://fr.wikipedia.org/wiki/Exim , consulté le 10 août 2021
- https://www.exim.org/docs.html , consulté le 10 août 2021
- https://www.linuxlinks.com/Postfix/ , consulté le 10 août 2021
- https://fr.wikipedia.org/wiki/Postfix , consulté le 10 août 2021
- http://www.postfix.org/documentation.html , consulté le 10 août 2021
- https://wiki.debian-fr.xyz/Configuration_d%27un_serveur_mail_avec_Postfix , consulté le 10 août 2021
- https://www.linuxlinks.com/Dovecot/ , consulté le 10 août 2021
- https://fr.wikipedia.org/wiki/Dovecot#Fonctionnalit%C3%A9s , consulté le 10 août 2021
- https://doc.dovecot.org/ , consulté le 10 août 2021
- https://antoinepernot.fr/data/Documentation%20mail.pdf , consulté le 10 août 2021
- https://www.linuxlinks.com/Sendmail/  , consulté le 10 août 2021
- https://fr.wikipedia.org/wiki/Sendmail , consulté le 10 août 2021
- https://www.proofpoint.com/us/products/email-protection/open-source-email-solution , consulté le 10 août 2021
- http://www.yolinux.com/TUTORIALS/Sendmail.html , consulté le 10 août 2021


# Responsable
Gaëtan : https://youtu.be/um_Lta7M8eg ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/EchucJ12kQxFvXC9TGWf0AUBcGaBnMVxgUSBtGteKoYUnw?e=0KuYHI)




