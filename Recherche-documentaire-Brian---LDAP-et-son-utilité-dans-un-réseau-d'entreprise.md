Luk Brian17/08/2021

# Recherche documentaire : le protocole LDAP et son utilité dans un réseau d&#39;entreprise.

**LDAP c&#39;est quoi ?**

Développé dans les années 90, le protocole LDAP (Lightweight Directory Access Protocol) est comme son nom l&#39;indique, un protocole qui a accès aux annuaires légers. C&#39;est-à-dire qu&#39;elle a accès à des bases d&#39;information sur les utilisateurs d&#39;un réseau et peut partager l&#39;information avec les autres entités du réseau. Pour avoir accès aux annuaires, le protocole utilise un autre protocole, le TCP/IP. Il fournit à l&#39;utilisateur des méthodes pour :

- Se connecter / se déconnecter
- Rechercher des informations
- Comparer les informations
- Insérer, modifier et supprimer les entrées

Normalisé par l&#39;IETF (Internet Engineering Task Force), un organisme qui élabore des standards internet notamment le TCP-IP qui est un des premiers Standard d&#39;Internet. Le protocole LDAP peut être comparé à un annuaire téléphonique virtuel qui permet à utilisateur de facilement trouver les coordonnées des autres utilisateurs.

À noter que le protocole devait initialement se nommer Lightwight Directory Browsing Protocol (LDBP) car il avait comme unique fonction de rechercher les entrées, les fonctionnalités d&#39;insertion, modification et suppression se sont ajoutés plus tard. Dans sa dernière version (3), LDAP propose des solutions de chiffrement (SSL) et d&#39;authentification (SASL) pour sécuriser les données. Elle est également asynchrone.

**Liste de serveur et client LDAP**

| **Serveur LDAP** | **Client LDAP** |
| --- | --- |
| OpenLDAP : annuaire open-source de référence | LDAP Brower : client Java à license commerciale |
| Active Directory : service annuaire crée par Microsoft pour l&#39;environnement Windows | LDAP Admin : client libre Windows |
| Apache Directory Server : serveur open-source crée par Apache en Java | Apache Directory Studio : client multiplateforme basé sur Eclipse par Apache |

**Modèle et structure**

L&#39;architecture de LDAP se présente sous forme d&#39;arbre appelé DIT (Directory Information Tree) où les informations ou les entrées sont représentées sous forme de branche. Une branche sur la racine est le root. Une entrée est constituée d&#39;un ensemble d&#39;attributs et chaque attribut possède un nom, un type et une ou plusieurs valeurs. Chaque entrée possède un identifiant unique, le DN (Distinguished Name) composé de son RDN (Relative Distinguished Name) suivi du DN de son parent.

![](RackMultipart20210818-4-1u6nfdf_html_51c72b339275991d.png)

Par exemple si on prend le schéma ci-dessus, le RDN de bob est rnd : _uid = bob_ et son DN est dn : _uid = bob, ou = People, dc = acme, dc = org_

**Son utilité en réseau d&#39;entreprise**

L&#39;avantage principal du protocole LDAP est qu&#39;elle peut réunir des informations de toute une organisation dans un même lieu. De plus, grâce à sa dernière version, elle prend en charge des fonctions de sécurité (SSL, SASL) pour protéger les informations des intrusions. Elle est très utilisée car elle est facilement implémentable et possède une API bien définie.

Finalement, elle est compatible avec de nombreuse applications et prend en déjà en charge l&#39;IPv6.

**Sources**

- [https://web.maths.unsw.edu.au/~lafaye/CCM/internet/ldap.htm](https://web.maths.unsw.edu.au/~lafaye/CCM/internet/ldap.htm)
- [https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203397-ldap-lightweight-directory-access-protocol-definition-traduction/](https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203397-ldap-lightweight-directory-access-protocol-definition-traduction/)
- [https://www.commentcamarche.net/contents/525-le-protocole-ldap](https://www.commentcamarche.net/contents/525-le-protocole-ldap)
- [https://fr.wikipedia.org/wiki/Internet\_Engineering\_Task\_Force](https://fr.wikipedia.org/wiki/Internet_Engineering_Task_Force)
- [http://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-fr-4/ch-ldap.html](http://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-fr-4/ch-ldap.html)
- [https://openclassrooms.com/fr/courses/2257706-presentation-du-concept-dannuaire-ldap/2263561-references](https://openclassrooms.com/fr/courses/2257706-presentation-du-concept-dannuaire-ldap/2263561-references)

2