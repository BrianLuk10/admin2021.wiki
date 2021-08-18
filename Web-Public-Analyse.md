## Besoins

Le client a besoin d'un service Web qui héberge 3 sites : 

- le site vitrine public static (HTML/CSS) qui présente les différents articles (www.woodytoys.be)
- le site dynamique (PHP/MySQL) réservé aux revendeurs (b2b.woodytoys.be)
- le site de l'ERP réservé pour les employés de l'entreprise

## Identification des besoins 

- serveur de base de données (MySQL)
- serveur web compatible avec PHP
- serveur http
- 2 sites (b2b et www)
- mise en place d'un site vitrine
- mise en place d'un site dynamique avec une connexion à la base de données pour les revendeurs

## Identification des solutions possibles

Pour les solutions des serveurs http, les 2 plus connus sont Apache et NGINX :

| Apache                                              |  NGINX                                                                             |
|-----------------------------------------------------|------------------------------------------------------------------------------------|
| fonctionne sur tous les OS                          | Fonctionne moins bien sur Windows que sur Unix                                     |
| capable de faire tourner des contenus statiques     | plus efficace que Apache pour les contenus statiques et consomme moins de mémoire  |
| capable de faire tourner des contenus dynamiques    | capable de faire tourner des contenus dynamiques mais via des processeurs externes |
| beaucoup de documentation et est très populaire     | beaucoup de documentation (uniquement en anglais) et est très populaire            |
| approche multithread, un thread pour chaque requête | architecture plus légère, tout tourne sur un seul thread                           |

### Choix de la solution

Nous avons décidé de choisir Apache car il nous semble être une meilleure solution pour des petits sites contrairement à NGINX qui est plus destiné aux grands projets web, de plus; Apache est capable de faire tourner des sites statiques et surtout dynamiques à lui seul. Enfin, Apache est connu pour sa polyvalence et sa facilité d'utilisation ainsi que pour posséder une grande documentation. 
Pour la base de donnée, nous avions besoin d'un base de donnée facile à implementer, notre choix s'est porté sur Mysql que nous connaissons très bien. De plus, celui-ci est performant et possède une documentation très complète.

## Éléments de configuration



***
## sources 

- [https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/](https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/)
- [https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:~:text=La%20principale%20différence%20entre%20Apache,requêtes%20pour%20un%20seul%20thread.](https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:~:text=La%20principale%20différence%20entre%20Apache,requêtes%20pour%20un%20seul%20thread.)

# Responsable 
Brian : https://youtu.be/tUJRkA5LXS8