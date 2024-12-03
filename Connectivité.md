Pour vérifier la configuration, nous avons effectué les tests suivants :

VLAN Secrétaire (VLAN 20) : 
* Sur le PC Secrétaire (Sec-01), nous avons testé la connectivité avec le contrôleur de domaine dans la DMZ et l'accès au serveur de fichiers ainsi qu'au serveur web du site B via le tunnel VPN. 
* Ping vers le contrôleur de domaine : Le ping vers le serveur DMZ (IP : 192.168.2.2) a réussi, confirmant la connectivité entre le PC Secrétaire et le contrôleur de domaine.



<img src="https://github.com/user-attachments/assets/0f81f9f9-3790-4d68-bf64-36af9360ea15" alt="description de l'image" width="500"> <br>
* Ping vers le serveur de fichiers : Le ping vers le serveur de fichiers (IP : 192.168.4.2) a également réussi, confirmant l'accès au serveur de fichiers via le tunnel VPN.

<img src="https://github.com/user-attachments/assets/c4f7356a-2af9-4bca-bf88-7d33b869b1c5" alt="description de l'image" width="500">

* Accès au serveur web : La page web hébergée sur meditechbelgica.be était accessible depuis le PC Secrétaire, indiquant un accès réussi au serveur web.

<img src="https://github.com/user-attachments/assets/e9c79194-3d0c-4bc9-bdc0-53ce3c856ea0" alt="description de l'image" width="500"> <br>

* Statistiques du VPN IPSec : Les statistiques du pare-feu pfSense montrent que le trafic provenant du PC Secrétaire est passé par le tunnel VPN IPSec, comme prévu.
