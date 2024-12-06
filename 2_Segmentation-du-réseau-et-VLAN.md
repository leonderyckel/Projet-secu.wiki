### Segmentation du réseau et VLAN

L'intranet est divisé en trois VLAN pour séparer différents groupes d'utilisateurs et améliorer la sécurité et les performances. Ces VLAN sont les suivants :

* VLAN 10 : Pour les Médecins <br>
* VLAN 20 : Pour les Secrétaires <br>
* VLAN 30 : Pour les Patients <br> 

De plus, un segment DMZ est présent sur l'intranet, où se trouvent les serveurs critiques tels que l'active directory, le serveur DNS et le serveur DHCP.

Configuration de chaque VLAN :
* VLAN Médecins et Secrétaires (VLAN 10 et VLAN 20) :
Ces VLAN sont configurés pour avoir accès aux serveurs de la DMZ, nécessaires pour les services d’authentification, DHCP et DNS. Les utilisateurs de ces VLAN s'authentifient via Active Directory sur le contrôleur de domaine. Leurs appareils reçoivent des adresses IP à partir du serveur DHCP.
<img src="https://github.com/user-attachments/assets/2b536c10-920f-443d-86f4-06cf6823d904" alt="description de l'image" width="500">

Ainsi, tous les utilisateurs pour les médecins et les secrétaires seront créés sur le serveur principal Active Directory, puis se connecteront sur les appareils clients.

* VLAN Patients (VLAN 30) :

 Les utilisateurs de ce VLAN sont restreints dans leur accès aux serveurs de la DMZ (contrôleur de domaine, DNS et DHCP), ainsi qu'aux serveurs de fichiers et web hébergés sur le site Cloud. Ils sont limités à un accès internet uniquement. Le pare-feu pfSense sur le site LAN est configuré avec des règles empêchant le trafic provenant du VLAN Patients vers les serveurs de la DMZ et bloquant l'accès au tunnel VPN IPSec vers le site Cloud. Une capture d'écran ci-dessous montre les règles spécifiques du pare-feu bloquant ce trafic.

<img src="https://github.com/user-attachments/assets/992d986e-edd0-42fe-9da0-23b49deafb7d" alt="description de l'image" width="500">


### Connectivité des utilisateurs distants avec le VPN IPSec

Nous avons configuré un VPN IPSec sur le pare-feu pfSense du site afin de faciliter l'authentification des utilisateurs distants et d'assurer des connexions sécurisées aux serveurs de fichiers et de dossier.
La capture d'écran suivante illustre l'établissement réussi de la connexion.

<img src="https://github.com/user-attachments/assets/c199db31-4a2a-4573-ae35-6e66258d9631" alt="description de l'image" width="500">
<img src="https://github.com/user-attachments/assets/dc40c08a-e5ca-4879-ac66-cbfa5e55d9db" alt="description de l'image" width="500">

Ensuite, nous testerons la connectivité en effectuant un ping vers le serveur de fichiers depuis l'utilisateur distant et en accédant au serveur web.

<img src="https://github.com/user-attachments/assets/d2d29cab-28e8-4b66-a144-a486310c7117" alt="description de l'image" width="500">
<img src="https://github.com/user-attachments/assets/a8766b72-1929-4219-bfd4-783b5bbfd573" alt="description de l'image" width="500">


