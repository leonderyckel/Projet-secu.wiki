
### Introduction
Dans cette documentation, nous allons décrire en détail la topologie réseau et la configuration que nous avons mises en place pour notre infrastructure  dans GNS3. Nous avons intégré des pare-feux pfSense en tant que dispositifs de sécurité périmétriques, avec un tunnel VPN IPSec pour connecter les deux sites. La topologie est organisée en plusieurs segments, notamment le LAN, la DMZ et des VLAN, avec différents serveurs que nous avons configurés pour fournir des services essentiels tels que le Contrôleur de Domaine, DNS, DHCP, Serveur Web, gestion administrative et dossier medicaux. Cette configuration assure une connectivité sécurisée et un routage efficace entre les deux sites et le pc à distance.

### Notre projet dans gns3




<img src="https://github.com/user-attachments/assets/f0969ca5-024e-4447-bf2f-d59b7bb165bb" alt="description de l'image" width="1000">

### Topologie

<img src="https://github.com/user-attachments/assets/e111800c-f2de-41b4-9bd7-f72bb3c85eec" alt="description de l'image" width="1000">

### Flux


<img src="https://github.com/user-attachments/assets/06c9d250-1df9-4195-86d3-c16b17c21c03" alt="description de l'image" width="1000">


* Structure Générale : Le réseau est divisé en 2 sites, le premier contient plusieurs sous-réseaux distincts, chacun dédié à un usage spécifique : médecins, secrétaires, patients, et la DMZ. Chaque sous-réseau possède une plage d'adresses IP spécifique pour simplifier la gestion et renforcer la sécurité. Le deuxieme site contient differents serveur avec chacun dédié à un usage différent. Nos deux site sont connecté via vpn Ipsec. Nous avons aussi un Pc à distance qui permet aux médecins d'accèder au file server ainsi qu'au serveur de dossier medicaux. Ce pc à distance est connecté via vpn Ipsec.

* Médecins (192.168.10.0) : Réservé aux professionnels médicaux, ce sous-réseau permet un accès sécurisé aux dossiers médicaux via des règles strictes de filtrage.

* Secrétaires (192.168.20.0) : Utilisé pour les tâches administratives et la gestion des rendez-vous, avec des restrictions sur l'accès aux données sensibles.

*  Patients (192.168.30.0) : Permet aux patients d'accéder au WiFi sans compromettre la sécurité des autres réseaux internes.

* DMZ (192.168.2.0) : Cette zone critique héberge des services essentiels tels que les serveurs Active Directory, DHCP, et DNS, garantissant un contrôle centralisé des ressources réseau.

* VPN : Un VPN IPsec de type site-à-site relie le site principal au site distant, sécurisant les échanges de données entre les deux. Un VPN client-à-site permet également aux collaborateurs distants d'accéder au réseau interne en toute sécurité.

* Infrastructure Sécurisée : Un pare-feu (firewall) central gère les flux entre ces zones, appliquant des règles strictes pour interdire tout trafic non autorisé.

* Flux Interne (Intranet) :
Les médecins accèdent aux dossiers médicaux hébergés sur un serveur dédié sur l'autre site. 
Les secrétaires peuvent accéder aux services administratifs sur un serveur dédié sur l'autre site.

* Flux entre la DMZ et l’Intranet :
Les requêtes DNS et DHCP transitent entre la DMZ et les sous-réseaux internes pour résoudre les noms de domaine et attribuer dynamiquement des adresses IP.L'accès au serveur Active Directory est limité aux dispositifs autorisés, garantissant une gestion centralisée et sécurisée des utilisateurs.


Le site web externe de la maison médicale est accessible aux patients pour la prise de rendez-vous. Ce trafic est isolé dans la DMZ pour protéger les ressources internes.

* Flux VPN :

Les communications entre les deux sont chiffrées grâce au VPN IPsec, permettant un transfert sécurisé des données médicales.
Les utilisateurs distants accédant via le VPN client-à-site peuvent interagir avec les ressources internes de manière sécurisée, tout en étant soumis aux mêmes règles de filtrage que les utilisateurs locaux.

### Détails de la configuration


* Active Directory, DNS et DHCP : Ces services sont hébergés sur un serveur dans la DMZ du site LAN, garantissant que les utilisateurs des VLANs Médecins et Secrétaires peuvent rejoindre le domaine, obtenir des adresses IP et résoudre des noms de domaine. La centralisation de ces services simplifie la gestion et améliore les performances du réseau.

* File server, gestion administrative et dossier medicaux : Ces serveurs sont déployés sur le site pour une haute disponibilité et un accès à distance. Cependant, l'accès à ces serveurs est restreint pour les utilisateurs du VLAN Patients ceux-ci peuvent seulement acceder au file server via le port 80 pour accéder au site web, renforçant ainsi la segmentation entre les différents groupes d'utilisateurs. Les dossier medicaux sont seulement disponible aux medecins se connectant depuis le site ou a distance tandis que le serveur de gestion administrative est accessible au medecin et au secretaire.

* Tunnel VPN IPSec : Un tunnel VPN IPSec site to site est configuré entre les pare-feux pfSense des sites LAN et extranet. Seul le trafic autorisé provenant des VLANs Médecins et Secrétaires est autorisé à traverser le tunnel vers le site Cloud. En revanche, le trafic provenant du VLAN Patients est explicitement bloqué pour l'accès au tunnel VPN. Le site meditechbelgica.be reste disponible pour les patients


### Segmentation du réseau et VLAN

L'intranet est divisé en trois VLAN pour séparer différents groupes d'utilisateurs et améliorer la sécurité et les performances. Ces VLAN sont les suivants :

* VLAN 10 : Pour les Médecins <br>
* VLAN 20 : Pour les Secrétaires <br>
* VLAN 30 : Pour les Patients <br> 

De plus, un segment DMZ est présent sur le site interne, où se trouvent les serveurs critiques tels que l'active directory, le serveur DNS et le serveur DHCP.

Configuration de chaque VLAN :
* VLAN Médecins et Secrétaires (VLAN 10 et VLAN 20) :
Ces VLAN sont configurés pour avoir accès aux serveurs de la DMZ, nécessaires pour les services d’authentification, DHCP et DNS. Les utilisateurs de ces VLAN s'authentifient via Active Directory sur le contrôleur de domaine. Leurs appareils reçoivent des adresses IP à partir du serveur DHCP.
<img src="https://github.com/user-attachments/assets/2b536c10-920f-443d-86f4-06cf6823d904" alt="description de l'image" width="500">

Ainsi, tous les utilisateurs pour les médecins et les secrétaires seront créés sur le serveur principal Active Directory, puis se connecteront sur les appareils clients.

* VLAN Patients (VLAN 30) :

 Les utilisateurs de ce VLAN sont restreints dans leur accès aux serveurs de la DMZ (contrôleur de domaine, DNS et DHCP), ainsi qu'aux serveurs de fichiers et web hébergés sur le site de droite. Ils sont limités à un accès internet uniquement. Le pare-feu pfSense sur le site intranet est configuré avec des règles empêchant le trafic provenant du VLAN Patients vers les serveurs de la DMZ et bloquant l'accès au tunnel VPN IPSec vers le site Cloud. Une capture d'écran ci-dessous montre les règles spécifiques du pare-feu bloquant ce trafic.

<img src="https://github.com/user-attachments/assets/992d986e-edd0-42fe-9da0-23b49deafb7d" alt="description de l'image" width="500">


### Connectivité des utilisateurs distants avec le VPN IPSec

Nous avons configuré un VPN IPSec sur le pare-feu pfSense du site afin de faciliter l'authentification des utilisateurs distants et d'assurer des connexions sécurisées aux serveurs de fichiers et de dossier.
La capture d'écran suivante illustre l'établissement réussi de la connexion.

<img src="https://github.com/user-attachments/assets/c199db31-4a2a-4573-ae35-6e66258d9631" alt="description de l'image" width="500">
<img src="https://github.com/user-attachments/assets/dc40c08a-e5ca-4879-ac66-cbfa5e55d9db" alt="description de l'image" width="500">

Ensuite, nous testerons la connectivité en effectuant un ping vers le serveur de fichiers depuis l'utilisateur distant et en accédant au serveur web.

<img src="https://github.com/user-attachments/assets/d2d29cab-28e8-4b66-a144-a486310c7117" alt="description de l'image" width="500">
<img src="https://github.com/user-attachments/assets/a8766b72-1929-4219-bfd4-783b5bbfd573" alt="description de l'image" width="500">

### Connectivité des deux sites distants avec le VPN IPSec

Nos 2 sites sont relié via le VPN IPSec

<img src="https://github.com/user-attachments/assets/cefb6406-757e-48a8-87da-3f4bf16043c6" alt="description de l'image" width="500">
