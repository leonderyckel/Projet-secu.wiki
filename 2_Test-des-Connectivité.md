Pour vérifier la configuration, nous avons effectué les tests suivants :

## **VLAN Secrétaire (VLAN 20) :**
* Sur le PC Secrétaire (Sec-01), nous avons testé la connectivité avec le contrôleur de domaine dans la DMZ et l'accès au serveur de fichiers ainsi qu'au serveur web du site B via le tunnel VPN. 
* Ping vers le contrôleur de domaine : Le ping vers le serveur DMZ (IP : 192.168.2.2) a réussi, confirmant la connectivité entre le PC Secrétaire et le contrôleur de domaine.


<img src="https://github.com/user-attachments/assets/0f81f9f9-3790-4d68-bf64-36af9360ea15" alt="description de l'image" width="500"> <br>
* Ping vers le serveur de fichiers : Le ping vers le serveur de fichiers (IP : 192.168.4.2) a également réussi, confirmant l'accès au serveur de fichiers via le tunnel VPN.

<img src="https://github.com/user-attachments/assets/c4f7356a-2af9-4bca-bf88-7d33b869b1c5" alt="description de l'image" width="500">

* Accès au serveur web : La page web hébergée sur meditechbelgica.be (192.168.4.2) était accessible depuis le PC Secrétaire, indiquant un accès réussi au serveur web.

<img src="https://github.com/user-attachments/assets/e9c79194-3d0c-4bc9-bdc0-53ce3c856ea0" alt="description de l'image" width="500"> <br>

* Accès au serveur de gestion administrative: La page web hébergée sur le serveur (192.168.6.2) était accessible depuis le PC Secrétaire, indiquant un accès réussi au serveur de gestion.

<img src="https://github.com/user-attachments/assets/b528abfd-d792-4fda-9c12-2c51f0f909b6" alt="description de l'image" width="500"> <br>


* Accès au serveur de dossier medicaux: La page web hébergée sur le serveur (192.168.5.2) n'est pas accessible depuis le PC Secrétaire, ce qui est correct vu nos regle de ne laisser que les medecins acceder à cela.

<img src="https://github.com/user-attachments/assets/9d648108-98f2-48cb-92d2-288a2bc2cc98" alt="description de l'image" width="500"> <br>


* Statistiques du VPN IPSec : Les statistiques du pare-feu pfSense montrent que le trafic provenant du PC Secrétaire est passé par le tunnel VPN IPSec, comme prévu.

<img src="https://github.com/user-attachments/assets/b4280eef-c270-4ed5-b207-634cd9b52898" alt="description de l'image" width="500"> <br>


## **VLAN Médecins (VLAN 10) :** 

La même configuration et les mêmes tests ont été effectués pour le VLAN Médecins. Les résultats étaient cohérents, avec des connexions réussies au contrôleur de domaine, au serveur de web via le tunnel VPN. Nous avons aussi tester le serveur de dossier medicaux qui est donc seulement accessible aux medecins. Le serveur de gestion administrative est aussi disponible comme prévu.

<img src="https://github.com/user-attachments/assets/11f671ac-7140-4631-bc96-b955921133f1" alt="description de l'image" width="500">
<img src="https://github.com/user-attachments/assets/654466f0-bb7f-47ea-80ef-6888aec59c32" alt="description de l'image" width="500">
<img src="https://github.com/user-attachments/assets/f16522fa-8e51-4cc4-935f-c96aed5e5356" alt="description de l'image" width="500">



## **VLAN Patients (VLAN 30) :** 
Pour le VLAN Patients, nous avons testé l'accès restreint en tentant de pinguer le serveur DMZ et le serveur de fichiers.

* Ping vers le serveur DMZ : Le ping depuis le PC Patient (Patient-01) vers le contrôleur de domaine (IP : 192.168.2.2) a abouti à une perte de 100 % des paquets, confirmant que l'accès au serveur DMZ est bloqué.

<img src="https://github.com/user-attachments/assets/fedd7110-3c47-4e80-92f9-512b93797b33" alt="description de l'image" width="500"> <br>


* Logs du pare-feu : Les journaux du pare-feu pfSense montrent que le trafic provenant du VLAN Patients a été bloqué par la règle que nous avons configurée pour restreindre l'accès au serveur DMZ.

<img src="https://github.com/user-attachments/assets/d11908e7-fd7b-4d66-b0e8-10255e457c29" alt="description de l'image" width="500"> <br>

* Ping vers le serveur de fichiers : De manière similaire, le ping vers le serveur de fichiers (IP : 192.168.4.2) a abouti à une perte de 100 % des paquets, comme prévu, puisque l'accès est restreint.

<img src="https://github.com/user-attachments/assets/19131a86-dba8-4514-b6e8-56cef515124f" alt="description de l'image" width="500"> <br>

* Accès au serveur web : Malgré les restrictions, le PC Patient a uniquement pu accéder au serveur web (meditechbelgica.be), confirmant que le VLAN Patients est uniquement autorisé à accéder à Internet et aux ressources web.

<img src="https://github.com/user-attachments/assets/f4f7d9a8-f12d-4749-9926-6bf71c599352" alt="description de l'image" width="500"> <br>

* Accès au serveur de gestion administrative et de dossier médicaux: 
comme prévu les patients ne peuvent pas accèder à cela.

<img src="https://github.com/user-attachments/assets/037b798f-21e8-4798-a034-49f48d859bdc" alt="description de l'image" width="500"> <br>
<img src="https://github.com/user-attachments/assets/f163ce00-ad59-4cb7-a8db-82ca40a6b17a" alt="description de l'image" width="500"> <br>

## **Pc à distance :** 

<img src="https://github.com/user-attachments/assets/4267122b-7d51-4a8a-abbe-d7fb355e6bb7" alt="description de l'image" width="500"> <br>
<img src="https://github.com/user-attachments/assets/de0767f6-edfe-42a0-b026-e56668085f55" alt="description de l'image" width="500"> <br>

## **File server :** 

![image](https://github.com/user-attachments/assets/69405863-c0ec-4efb-b910-b1bf7d46d92d)

On peut voie que le file server arrive bien à pinger le serveur de gestion administrative ce qui correspond à ce que nous avons configuré

