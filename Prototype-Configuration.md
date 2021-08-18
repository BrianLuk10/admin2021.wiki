# Github

Séparation des différents types de configuration dans l'arborescence des fichiers, chaque commit a des commentaires pour expliquer les changements
![arborescence](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/arborescence%20des%20fichier.png)
Les commits sont séparés entre les différents membres du groupe. Gros problème avec Brian qui a 'commit' ses changements en étant en mode super utilisateur (sudo su), ses commits sont séparés en Brian et root.

![commit](https://github.com/BrianLuk10/admin2021/blob/main/Documents/wiki/probleme%20de%20commit.png)

# Vps 

Nous avons crée des comptes autre que root : 
- le compte root
- un commun pour nous
- un compte pour Madame Van Den Schriek

On s'identifie au SSH via un mot de passe ou un échange de clé public/privé.

# Avancement

### 24 juin 2021

Répartition des différents analyses, configurations, documentations et sécurisation pour chaque membre.

### 26 juillet 2021

Commencement du projet, à 2 (Gaëtan et Brian, pas de nouvelle de Gaël), : 

- Gaëtan a fait les différents schémas des prototypes
- Brian fait ses analyses (VoIP et Web public)

### 27 juillet 2021

Gaëtan a fini les schémas et commence la configuration du Web public et Brian commence la configuration du DNS public

### 2 août 2021

Gaëtan a fini le Web public et commence la VoIP ainsi que la connexion du web à la base de donnée

### 11 août 2021

Brian a fini le DNS public après avoir passé plusieurs jours à trouver le problème; le problème vient d'une mauvaise configuration au niveau du NS dans la zone parente (envoi du problème rencontré à Madame Van Den Schrieck).
Il commence le mail et essaie aussi le Dns interne en parallèle (configuration de Gaël qui est absent)

### 12 août 2021

Gaëtan a fini la liaison entre la base de données et le site web b2b. Ainsi que la liaison entre l'ERP et la base de données.

### 15 août 2021

Gaëtan a fini la VoIP

### 18 août 2021 

Brian fini le mail