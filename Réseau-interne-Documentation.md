# Documentation


Pour mettre en place la communication par clés, il faut dans un premier temps générer une clé publique et une clé privée sur l'ordinateur client. La commande pour ce faire est ```ssh-keygen -t rsa -b 4096```.<br> Cela va créer une clé avec le protocole de sécurisation RSA2 de 4096 bits. Lors de la création de la clé, il est possible de spécifier un mot de passe pour la clé.<br>
Il faut ensuite copier la clé publique sur le serveur via la commande bash ```ssh-copy-id -i ~/.ssh/id_rsa.pub user@server``` où user représente l'utilisateur  et server l'adresse ip ou le nom du serveur.<br>
Une fois ces deux opérations faites, on peut tester sa connexion via ```ssh user@server```, dans le cas où l'on a indiqué un mot de passe pour la clé, il nous est demandé, ensuite, nous nous trouvons connecté sur le serveur sans avoir à taper de mot de passe.