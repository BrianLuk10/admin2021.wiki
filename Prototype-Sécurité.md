# Risques 
* Tentative de connexion par brute force sur les VPS
* Tentative d'intrusion sur les ports les plus couramment utilisés (3306, 5060,...)
* Profiter d'une non mise à jour des VPS

# Contre-mesures
## Fail2ban
Fail2ban a été installé sur les deux VPS afin de bloquer les IP qui envoient trop de requêtes sur un court laps de temps.<br>
Fail2ban est chargé de bloquer les tenatives d'intrusion sur ssh, apache ainsi que voip.<br>

![fail2banconf](https://user-images.githubusercontent.com/50208294/129945960-b4e3c716-c483-4568-87dd-fbe6368e63b9.PNG)
![fail2banconf2](https://user-images.githubusercontent.com/50208294/129945989-8f038965-e19d-4758-ac89-edf1aacfd35a.PNG)

Notre service fail2ban est actif `sudo service fail2ban status` : <br>

![fail2banstatus](https://user-images.githubusercontent.com/50208294/129946176-d30e9d82-4412-49f0-9bae-a53933e61e28.PNG)


## Connexion aux serveurs
Comme évoqué dans la configuration du prototype, nous avons mis en place un compte commun pour travailler sur nos VPS avec un mot de passe complexe. De plus, nous avons mis en place une connexion par échange de clés publiques / privées. La connexion par mot de passe n'a pas été bloquée car nous ne nous connections pas toujours depuis le même poste.<br>
Les comptes root ne peuvent plus se connecter par SSH car nous avons changé dans le fichier `/etc/ssh/sshd_config` le PermitRootLogin.

## Utilisation des ports
Afin de limiter les ports ouverts, nous avons utilisés ufw pour ne permettre que les ports nécessaires comme renseignés sur le schéma du protype.<br>
VPS de Brian : <br>

![ufwbrian](https://user-images.githubusercontent.com/50208294/129947455-d363728b-663c-46bf-853a-ef7c74593b01.PNG)

VPS de Gaëtan : <br>

![ufwgaetan](https://user-images.githubusercontent.com/50208294/129947461-f3be8a98-23b9-4d56-b3ea-1696987eb989.PNG)

Nous pouvons également vérifier cela grace à NMAP avec la commande suivante : `nmap ns.tm1-5.ephec-ti.be`<br>
![namaptm1](https://user-images.githubusercontent.com/50208294/129947886-1289e67a-9a40-47f0-8511-e2d7736e011c.PNG)


# Responsable
Gaëtan : https://youtu.be/-8Ge79lkjPs ou [Onedrive](https://ephec-my.sharepoint.com/:v:/g/personal/he201732_students_ephec_be/EVu4B8X6MiBHlhmvW7y9gQgB7M7hc9oftCfURCml3OMHww?e=Fdh4LM)