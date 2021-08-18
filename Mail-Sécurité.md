# Sécurité

Il existe plusieurs types d'attaque sur les serveurs mail : 

- Email bombing : envoie de plusieurs mail pour saturer la boite mail.

- Spam : envoie de nombreux mail publicitaire mensongère qui contient souvent des liens qui contient des virus 

- Phishing : attaque qui consiste à tromper le destinataire pour que celui-ci envoie des informations personnelles comme ses coordonnées bancaire ou voler des informations de compte.

Comment s'en protéger ? 

Contre le spam, on peut installer spamassassin qui installe un filtre sur postfix qui bloque les adresses mail douteux.

`apt-get install spamassassin spamc`

remplacer la ligne smtp dans le fichier /etc/postfix/master.cf par cette ligne 

`smtp inet n - - - - smtpd -o content_filter=spamassassin`

puis rajouter à la fin du fichier cette ligne 

```
spamassassin unix - n n - - pipe
user=spamassassin argv=/usr/bin/spamc -f -e /usr/sbin/sendmail -oi -f ${sender} ${recipient}
```

pour finir redémarrer postfix et spamassassin avec les commandes 

```
service spamassassin restart
service postfix restart
```

tester avec la ligne de commande 

`cat /tmp/mail.txt|spamassassin -t -D`

vous aurez un résultat semblable à l'image ci-dessous : 

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/preuve%20spam%20assassin.png)

Utiliser le protocole SSL/TLS

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/preuve%20ssl.png)