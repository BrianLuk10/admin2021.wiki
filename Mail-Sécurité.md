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

Ajouter ses lignes dans /etc/postfix/main.cf, il s'agit d'un certificat SSL acheté par wistee que nous pouvons utilisé gratuitement

```
# smtpd : SMTP entrant
smtpd_tls_protocols = !SSLv2, !SSLv3, TLSv1.1, TLSv1.2
smtpd_tls_ciphers = high

smtpd_tls_mandatory_protocols = !SSLv2, !SSLv3, TLSv1.1, TLSv1.2
smtpd_tls_mandatory_ciphers = high

smtpd_tls_security_level = may

# smtp : SMTP sortant
smtp_tls_mandatory_protocols = !SSLv2, !SSLv3, TLSv1.1, TLSv1.2
smtp_tls_mandatory_ciphers = high

smtp_tls_mandatory_protocols = !SSLv2, !SSLv3, TLSv1.1, TLSv1.2
smtp_tls_mandatory_ciphers = high

smtp_tls_security_level = may

# Définies les méthodes de cryptographie à utiliser (HIGH)
tls_high_cipherlist = HIGH:!aNULL:!MD5:!ADH:!RC4:!DH 

# Charge le certificat SSL de votre serveur SMTP
smtpd_tls_cert_file = /etc/ssl/mail.wistee.fr/autres-formats/mail.wistee.fr.pem
smtpd_tls_key_file = /etc/ssl/mail.wistee.fr/wildcard-wistee-fr.key
smtpd_tls_CAfile = /etc/ssl/mail.wistee.fr/ThawteRSACA2018.cer

smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache 

```

![](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/preuve%20ssl.png)