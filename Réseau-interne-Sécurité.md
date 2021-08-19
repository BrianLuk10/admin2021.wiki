Les risques pour le site intranet, sont les mêmes que pour ceux du web public. Cependant, notre site n'étant pas accessible depuis l'extérieur, nous ne pouvions pas générer automatiquement des certificats avec certbot. Il faudra donc générer des certificats  auto-signés.

Les risques pour la base de données sont une utilisation abusive des droits octroyés. Pour l'instant, aucun utilisateur n'a accès à la base de données, si ce n'est en passant par l'ERP. Afin de pallier à ce problème, chaque utilisateur recevra un identifiant et un mot de passe pour se connecter à la base de données en appliquant le principe de moindre privilège.<br>
Pour ajouter un utilisateur dans la base de données, il faut entrer dans le container bdd et exécuter en tant que root les commandes suivantes dans l'interface mysql : 
- `CREATE USER nomUtilisateur IDENTIFIED WITH mysql_native_password BY 'motDePasse';`
- `GRANT actionPossibles ON woodytoys.tables TO 'nomUtilisateur'@'ipPoste';`

La première commande permet d'ajouter un utilisateur à la base de données avec un mot de passe qui lui est propre. La seconde permet de lui octroyer certains droits (SELECT, UPDATE, CREATE, DELETE,...) sur la ou les tables de la base de données. Ces accès ne seront autorisés que depuis l'ip du poste ou depuis n'importe où avec le wildcard %.