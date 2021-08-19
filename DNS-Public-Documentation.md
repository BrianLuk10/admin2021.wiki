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

Vérifier si les fichiers de zone sont corrects : 
```named-checkzone <nom de la zone> <nom du fichier>```

Vérifier si le fichier de configuration est correct : 
```named-checkconf <fichier de configuration>```


# Ajout d'un Ressource Record

Il faut ajouter dans le fichier de zone correspodant à l'adresse ip. Par exemple pour ajouter un site web erp. Il faut ajouter le record suivant : `erp IN A 51.210.42.17`. Le IN indique qu'il s'agit d'un record lié à internet, le A indique que cela mène à une adresse IPv4 que l'on donne juste après.<br>
Il existe également des records de type : 
- MX pour le mail
- AAAA pour les adresses IPv6
- NS pour les names servers
- CNAME pour faire référence à un nom de domaine



# Troubleshoot

Vérification si l'hôte est joignable par ping : 
avec les commandes ```ping <adresse ip>```, ```dig <adresse ip>``` ou ```nslookup <adresse ip>```

- ping montre si l'adresse est atteignable
- nslookup et dig sont similaires mais dig montre beaucoup plus d'informations (à utiliser de préférence plutôt que le nslookup).

# Responsable
Gaëtan : https://youtu.be/3rYzP_8mFFg ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/Ee2Zf-_FONhFjPxryNIAKsYB2qsXQZ7Y_wGWiVXLxHdzKA?e=tjBvv1)