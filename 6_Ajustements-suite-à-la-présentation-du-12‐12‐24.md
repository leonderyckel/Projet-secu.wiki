# Remaniement de la topologie du réseau 



# Ajout de mesures de sécurité dans les switchs du réseau 

Les ajouts mentionnés ci dessous sont purement fictifs et je pense qu'on aura pas le temps de réellement les implémenter dans notre réseau 

## Se protéger contre : `ARP Cache Poisoning`## Se protéger contre : `ARP Cache Poisoning`
**Solution : Dynamic ARP Inspection (DAI)**
* Activer DHCP Snooping : nécessaire pour DAI car il fournit une base de données fiable des correspondances IP-MAC.
```
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
```
* Activer DAI : Bloque les paquets ARP non conformes ou malveillants.
```
ip arp inspection vlan 10,20,30
```
* Configurer les ports fiables : Les ports menant aux appareils de confiance doivent être configurés en mode trust.
```
interface GigabitEthernet0/1
ip arp inspection trust
```
* Surveiller l’activité ARP : Vérifiez les paquets bloqués et les anomalies.
```
show ip arp inspection
```
## Se protéger contre : `DHCP Flooding`
## Se protéger contre : `DHCP Snooping et Dynamic ARP Inspection (DAI)`
## Se protéger contre : `MAC Address Flooding`
## Se protéger contre : `CDP Flooding`
## Se protéger contre : `STP Exploit`
## Se protéger contre : `DTP Exploit`
**Solution : Dynamic ARP Inspection (DAI)**
* Activer DHCP Snooping : nécessaire pour DAI car il fournit une base de données fiable des correspondances IP-MAC.
```
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
```
* Activer DAI : Bloque les paquets ARP non conformes ou malveillants.
```
ip arp inspection vlan 10,20,30
```
* Configurer les ports fiables : Les ports menant aux appareils de confiance doivent être configurés en mode trust.
```
interface GigabitEthernet0/1
ip arp inspection trust
```
* Surveiller l’activité ARP : Vérifiez les paquets bloqués et les anomalies.
```
show ip arp inspection
```
## Se protéger contre : `DHCP Flooding`


## Se protéger contre : `DHCP Snooping et Dynamic ARP Inspection (DAI)`
## Se protéger contre : `MAC Address Flooding`
## Se protéger contre : `CDP Flooding`
## Se protéger contre : `STP Exploit`
## Se protéger contre : `DTP Exploit`