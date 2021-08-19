# Organisation
Les deux sites webs (www et b2b) sont regroupés dans un même docker. Celui-ci est basé sur une image Apache 7.2 avec php déjà activé afin de pouvoir éxécuter le code php du site revendeur directement.<br>
Afin de pouvoir utiliser les deux sites, les fichiers de ceux-ci doivent être copiés dans `/var/www/html/` . Le fichier index.html représente notre site vitrine, tandis que le dossier b2b contient le fichier index.php qui représente notre site bussiness.<br>
Le site b2b peut se connecter à la base de données grâce à "PDO_MYSQL" qu'il ne faut pas oublier d'installer dans notre container au moyen de l'instruction suivante : `RUN docker-php-ext-install pdo pdo_mysql` <br>
Afin de limiter les accès du site b2b à la base de données, celui-ci dispose d'un accès avec des droits restreints. Les droits seront expliqués plus longuement lorsque l'on parlera des services internes et de la base de données.

# Etat d'avancement
Le site https://b2b.tm1-5.ephec-ti.be et le site https://www.tm1-5.ephec-ti.be sont tous les deux disponibles. <br>
Le site b2b se connecte à la base de données et communique avec celle-ci. Des identifiants tests sont par exemple : 
- id : jouetsbroze 
- mdp : JBjouetsbroze

# Responsable
Gaëtan : https://youtu.be/ZTqO4SCQaZQ ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/EX623EA9AgRBuk4F6KJhtaIBLHEf8Ah9pyIJ-tXENljJfA?e=dTiwbS)