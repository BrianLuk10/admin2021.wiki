# Sécurité

## DNS ID spoofing:
Le but est de rediriger les utilisateurs vers des sites pirates.

## Cache Poisoning:
Technique pour leurrer les serveurs DNS et pour leur faire croire qu'ils reçoivent des réponses valides d'une requête. Cette technique permet de rediriger vers des faux sites qui sont des copies de vrais sites.

## DDoS:
Envoie beaucoup d'informations au serveur pour qu'il soit surchargé et donc que ses performances soient réduites ou qu'il se mette en panne.

# Solution

- Mettre à jour Bind9 et ses différents outils : 

```apt-get update && apt-get upgrade```

```apt-get install bind9 bind9-doc dnsutils net-tools```

- Limiter le transfert de zone : 

Ajouter dans ```named.conf.options``` l'option 
```allow-transfer {none;};``` 
pour éviter le transfert de zone.

- Mettre en place DNSSEC

1. activer dnssec dans `named.conf.option` : 
```
 dnssec-enable yes;
 dnssec-validation yes;
 dnssec-lookaside auto;
```
2. créer zone de clé ZSK et KSK

`dnssec-keygen -a NSEC3RSASHA1 -b 2048 -n ZONE example.com`
`dnssec-keygen -f KSK -a NSEC3RSASHA1 -b 4096 -n ZONE example.com`

3. ajouter les fichiers .key dans le fichier de zone

`$INCLUDE K"nom de domaine"."chiffre".key //zsk`

`$INCLUDE K"nom de domaine"."chiffre".key //ksk`

4. signer la zone avec la commande 

`dnssec-signzone -t -g -A -3 $(head -c 1000 /dev/urandom | sha1sum | cut -b 1-16) -N INCREMENT -k K"nom de domaine"."chiffre".key -o "nom de domaine" -t "fichier de zone" K"nom de domaine"."chiffre".key`

cela va créer un fichier de zone .signed

5. remplacer dans named.conf.local le fichier de zone par le fichier de zone signé

6. vérifier avec la commande `dig @localhost tm1-5.ephec-ti.be +dnssec +multiline`

![dnssec](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/dnssec.png)

Autre moyen pour verifier le DNSSEC avec mxtoolbox : 

![dnssec](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/dnssec%202.png)

- Ajouter des restrictions et des autorisations dans les fichiers de configuration 

# Responsable 
Brian : https://youtu.be/S5AelAnjJp8