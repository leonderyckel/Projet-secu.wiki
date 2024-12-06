Pour vérifier la configuration, nous avons effectué les tests suivants :

**VLAN Secrétaire (VLAN 20) :**
* Sur le PC Secrétaire (Sec-01), nous avons testé la connectivité avec le contrôleur de domaine dans la DMZ et l'accès au serveur de fichiers ainsi qu'au serveur web du site B via le tunnel VPN. 
* Ping vers le contrôleur de domaine : Le ping vers le serveur DMZ (IP : 192.168.2.2) a réussi, confirmant la connectivité entre le PC Secrétaire et le contrôleur de domaine.



<img src="https://github.com/user-attachments/assets/0f81f9f9-3790-4d68-bf64-36af9360ea15" alt="description de l'image" width="500"> <br>
* Ping vers le serveur de fichiers : Le ping vers le serveur de fichiers (IP : 192.168.4.2) a également réussi, confirmant l'accès au serveur de fichiers via le tunnel VPN.

<img src="https://github.com/user-attachments/assets/c4f7356a-2af9-4bca-bf88-7d33b869b1c5" alt="description de l'image" width="500">

* Accès au serveur web : La page web hébergée sur meditechbelgica.be (192.168.4.2) était accessible depuis le PC Secrétaire, indiquant un accès réussi au serveur web.

<img src="https://github.com/user-attachments/assets/e9c79194-3d0c-4bc9-bdc0-53ce3c856ea0" alt="description de l'image" width="500"> <br>

* Accès au serveur de gestion administrative: La page web hébergée sur le serveur (192.168.6.2) était accessible depuis le PC Secrétaire, indiquant un accès réussi au serveur de gestion.

<img src="https://github.com/user-attachments/assets/b528abfd-d792-4fda-9c12-2c51f0f909b6" alt="description de l'image" width="500"> <br>

* Statistiques du VPN IPSec : Les statistiques du pare-feu pfSense montrent que le trafic provenant du PC Secrétaire est passé par le tunnel VPN IPSec, comme prévu.

<img src="https://github.com/user-attachments/assets/b4280eef-c270-4ed5-b207-634cd9b52898" alt="description de l'image" width="500"> <br>


**VLAN Médecins (VLAN 10) :** La même configuration et les mêmes tests ont été effectués pour le VLAN Médecins. Les résultats étaient cohérents, avec des connexions réussies au contrôleur de domaine, au serveur de fichiers et au serveur web via le tunnel VPN.


**VLAN Patients (VLAN 30) :** Pour le VLAN Patients, nous avons testé l'accès restreint en tentant de pinguer le serveur DMZ et le serveur de fichiers.

* Ping vers le serveur DMZ : Le ping depuis le PC Patient (Patient-01) vers le contrôleur de domaine (IP : 192.168.2.2) a abouti à une perte de 100 % des paquets, confirmant que l'accès au serveur DMZ est bloqué.

<img src="https://github.com/user-attachments/assets/fedd7110-3c47-4e80-92f9-512b93797b33" alt="description de l'image" width="500"> <br>


* Logs du pare-feu : Les journaux du pare-feu pfSense montrent que le trafic provenant du VLAN Patients a été bloqué par la règle que nous avons configurée pour restreindre l'accès au serveur DMZ.

<img src="https://github.com/user-attachments/assets/d11908e7-fd7b-4d66-b0e8-10255e457c29" alt="description de l'image" width="500"> <br>

* Ping vers le serveur de fichiers : De manière similaire, le ping vers le serveur de fichiers (IP : 192.168.4.2) a abouti à une perte de 100 % des paquets, comme prévu, puisque l'accès est restreint.

<img src="https://github.com/user-attachments/assets/19131a86-dba8-4514-b6e8-56cef515124f" alt="description de l'image" width="500"> <br>

* Accès au serveur web : Malgré les restrictions, le PC Patient a uniquement pu accéder au serveur web (meditechbelgica.be), confirmant que le VLAN Patients est uniquement autorisé à accéder à Internet et aux ressources web.

<img src="https://github.com/user-attachments/assets/f4f7d9a8-f12d-4749-9926-6bf71c599352" alt="description de l'image" width="500"> <br>



