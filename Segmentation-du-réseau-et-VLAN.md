### Segmentation du réseau et VLAN

L'intranet est divisé en trois VLAN pour séparer différents groupes d'utilisateurs et améliorer la sécurité et les performances. Ces VLAN sont les suivants :

* VLAN 10 : Pour les Médecins <br>
* VLAN 20 : Pour les Secrétaires <br>
* VLAN 30 : Pour les Patients <br> 

De plus, un segment DMZ est présent sur l'intranet, où se trouvent les serveurs critiques tels que l'active directory, le serveur DNS et le serveur DHCP.

Configuration de chaque VLAN :
* VLAN Médecins et Secrétaires (VLAN 10 et VLAN 20) :
Ces VLAN sont configurés pour avoir accès aux serveurs de la DMZ, nécessaires pour les services d’authentification, DHCP et DNS. Les utilisateurs de ces VLAN s'authentifient via Active Directory sur le contrôleur de domaine. Leurs appareils reçoivent des adresses IP à partir du serveur DHCP.


* VLAN Patients (VLAN 30) :

Les utilisateurs de ce VLAN n’ont pas accès aux serveurs de la DMZ ni aux serveurs Web et de fichiers situés dans l'extranet.
Ils ont uniquement accès à Internet.
Pour appliquer cette restriction, le pare-feu pfSense est configuré pour bloquer le trafic provenant du VLAN Patients vers les serveurs de la DMZ et empêcher l'accès au tunnel VPN IPSec vers l'extranet.

<img src="https://github.com/user-attachments/assets/2b536c10-920f-443d-86f4-06cf6823d904" alt="description de l'image" width="500">


Ainsi, tous les utilisateurs pour les médecins et les secrétaires seront créés sur le serveur principal Active Directory, puis se connecteront sur les appareils clients.