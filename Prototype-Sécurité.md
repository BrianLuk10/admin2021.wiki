# Risques 
* Tentative de connexion par brute force sur les VPS
* Tentative d'intrusion sur les ports les plus couramment utilisés (3306, 5060,...)
* Profiter d'une non mise à jour des VPS

# Contre-mesures
# Fail2ban
Fail2ban a été installé sur les deux VPS afin de bloquer les IP qui envoient trop de requêtes sur un court laps de temps.<br>
Fail2ban est chargé de bloquer les tenatives d'intrusion sur ssh, apache ainsi que voip.<br>

![fail2banconf](https://user-images.githubusercontent.com/50208294/129945960-b4e3c716-c483-4568-87dd-fbe6368e63b9.PNG)
![fail2banconf2](https://user-images.githubusercontent.com/50208294/129945989-8f038965-e19d-4758-ac89-edf1aacfd35a.PNG)

Notre service fail2ban est actif `sudo service fail2ban status` : <br>

![fail2banstatus](https://user-images.githubusercontent.com/50208294/129946176-d30e9d82-4412-49f0-9bae-a53933e61e28.PNG)



# Sécurité des VPS
## Connexion aux serveurs
Comme évoqué dans la configuration du prototype, nous avons mis en place un compte commun pour travailler sur nos VPS avec un mot de passe complexe. De plus, nous avons mis en place une connexion par échange de clés publiques / privées. La connexion par mot de passe n'a pas été bloquée car nous ne nous connections pas toujours depuis le même poste.<br>
Les comptes root ne peuvent plus se connecter par SSH car nous avons changé dans le fichier `/etc/ssh/sshd_config` le PermitRootLogin.

