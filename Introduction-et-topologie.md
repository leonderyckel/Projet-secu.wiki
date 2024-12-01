
### Introduction
Dans cette documentation, nous allons d"crire en détail la topologie réseau et la configuration que nous avons mises en place pour notre infrastructure  dans GNS3. Nous avons intégré des pare-feux pfSense en tant que dispositifs de sécurité périmétriques, avec un tunnel VPN IPSec pour connecter les deux sites (intranet et extranet). La topologie est organisée en plusieurs segments, notamment le LAN, la DMZ et des VLAN, avec différents serveurs que nous avons configurés pour fournir des services essentiels tels que le Contrôleur de Domaine, DNS, DHCP, Serveur de fichiers et Serveur Web. Cette configuration assure une connectivité sécurisée et un routage efficace entre les deux sites.

### topologie 