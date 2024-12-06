
### Introduction
Dans cette documentation, nous allons décrire en détail la topologie réseau et la configuration que nous avons mises en place pour notre infrastructure  dans GNS3. Nous avons intégré des pare-feux pfSense en tant que dispositifs de sécurité périmétriques, avec un tunnel VPN IPSec pour connecter les deux sites (intranet et extranet). La topologie est organisée en plusieurs segments, notamment le LAN, la DMZ et des VLAN, avec différents serveurs que nous avons configurés pour fournir des services essentiels tels que le Contrôleur de Domaine, DNS, DHCP, Serveur de fichiers et Serveur Web. Cette configuration assure une connectivité sécurisée et un routage efficace entre les deux sites.

### Notre projet dans gns3




<img src="https://github.com/user-attachments/assets/f0dea36d-f30f-4ff9-a157-3ca55a3102dc" alt="description de l'image" width="1000">

### Topologie

<img src="https://github.com/user-attachments/assets/e111800c-f2de-41b4-9bd7-f72bb3c85eec" alt="description de l'image" width="1000">

### Flux


<img src="https://github.com/user-attachments/assets/36c78bef-9081-4250-a037-cc19ce728fe0" alt="description de l'image" width="1000">


* Pare-feux pfSense : Deux pare-feux pfSense sont déployés, jouant le rôle de dispositifs de sécurité périmétriques. Ils sont connectés à l'intranet et à l'extranet (représentés par des "clouds") pour permettre une communication sécurisée via un tunnel VPN IPSec.

* Clouds : Ils représentent des réseaux externes ou Internet, facilitant l'établissement d'un tunnel VPN IPSec sécurisé entre l'intranet et l'extranet.

* Serveurs : Dans l'intranet, un serveur héberge des services essentiels tels que l' active directory, DNS et DHCP. Dans l'extranet, un autre serveur fournit des services via un Serveur Web et un Serveur de Fichiers. Ces serveurs jouent un rôle central pour assurer la disponibilité des services réseau dans les deux environnements.

* Switches : Deux switches sont déployés derrière le pare-feu de l'intranet. Le premier switch est utilisé pour le routage inter-VLAN et le routage réseau, tandis que le second gère la connectivité entre différents VLANs.

* Clients Windows : Trois machines clientes Windows sont réparties sur différents VLANs pour valider plusieurs aspects critiques du réseau.

### Détails de la configuration


* Active Directory, DNS et DHCP : Ces services sont hébergés sur un serveur dans la DMZ du site LAN, garantissant que les utilisateurs des VLANs Médecins et Secrétaires peuvent rejoindre le domaine, obtenir des adresses IP et résoudre des noms de domaine. La centralisation de ces services simplifie la gestion et améliore les performances du réseau.

* File server, gestion administrative et dossier medicaux : Ces serveurs sont déployés sur le site extranet pour une haute disponibilité et un accès à distance. Cependant, l'accès à ces serveurs est restreint pour les utilisateurs du VLAN Patients ceux-ci peuvent seulement acceder au file server via le port 80 pour accéder au site web, renforçant ainsi la segmentation entre les différents groupes d'utilisateurs. Les dossier medicaux sont seulement disponible aux medecins se connectant depuis le site ou a distance tandis que le serveur de gestion administrative est accessible au medecin et au secretaire.

* Tunnel VPN IPSec : Un tunnel VPN IPSec site to site est configuré entre les pare-feux pfSense des sites LAN et extranet. Seul le trafic autorisé provenant des VLANs Médecins et Secrétaires est autorisé à traverser le tunnel vers le site Cloud. En revanche, le trafic provenant du VLAN Patients est explicitement bloqué pour l'accès au tunnel VPN. Le site meditechbelgica.be reste disponible pour les patients