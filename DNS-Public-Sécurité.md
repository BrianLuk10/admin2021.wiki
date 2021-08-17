# Sécurité

## DNS ID spoofing:
Le but est de rediriger les utilisateurs vers des sites pirates.

## Cache Poisoning:
Technique pour leurrer les serveurs Dns pour leur faire croire qu'il reçoivent des réponses valide d'une requête, permet de rediriger vers des faux sites qui sont des copies du vrai site.

## DDoS:
Envoie beaucoup d'information au serveur pour qu'elle se surcharge et donc réduit ses performances ou met en panne le serveur

# Solution

- Mettre à jour bind et les différents outils : 

```apt-get update && apt-get upgrade```

```apt-get install bind9 bind9-doc dnsutils net-tools```

Limiter le transfert de zone : 

- Ajouter dans ```named.conf.options``` pour éviter le transfert de zone : 

```allow-transfer {none;};```

- Mettre en place DNSSEC

- Ajouter des restrictions et des autorisations dans les fichiers de configuration 
