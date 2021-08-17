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

Installer Bind9 :
```apt-get install bind9```

Relancer le service Bind9 après chaque modification :
```service bind9 restart```

Connaître le status du service Bind9 en cours :
```service bind9 status```

Commande pour lancer et arrêter le service Bind9 : 
```service bind9 start``` & ```service bind9 stop```

Vérifier si les fichiers de zone sont correctes : 
```named-checkzone <nom de la zone> <nom du fichier>```

Vérifier si le fichier de configuration est correct : 
```named-checkconf <fichier de configuration>```

# Troubleshoot

Vérification si l'hôte est joignable par ping : 
avec les commandes ```ping <adresse ip>```, ```dig <adresse ip>``` ou ```nslookup <adresse ip>```

- ping montre si l'adresse est atteignable
- nslookup et dig sont similaires mais dig montre beaucoup plus d'informations (à utiliser de préférence plutôt que le nslookup).