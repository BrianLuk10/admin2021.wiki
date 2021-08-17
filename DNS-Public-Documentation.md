# Arborescence des fichiers 

```
Projet/

    | _ Dns/
	| _ externe/
                | _ db.tm1-5.ephec-ti.be
	        | _ named.conf.default-zones
                | _ named.conf
                | _ named.conf.local
                | _ named.conf.options
                | _ Dockerfile

```
# Maintenance

Mettre à jour les paquets d'installation : 
```apt-get update``` & ```apt-get upgrade```

Installer bind :
```apt-get install bind9```

Relancer le service bind9 après chaque modification :
```service bind9 restart```

Connaitre le status du service bind9 en cours :
```service bind9 status```

Commande pour lancer et arreter le service bind9 : 
```service bind9 start``` & ```service bind9 stop```

Vérifier si les fichiers de zone sont correcte : 
```named-checkzone <nom de la zone> <nom du fichier>```

Vérifier si le fichier de configuration est correcte : 
```named-checkconf <fichier de configuration>```

# Troubleshoot

Vérification si l'hôte est joignable par ping : 
avec les commandes ```ping <adresse ip>```, ```dig <adresse ip>``` ou ```nslookup <adresse ip>```

- ping montre si l'adresse est atteignable
- nslookup et dig sont similaire mais dig montre beaucoup plus d'information (à utiliser de préférence plutôt que le nslookup).