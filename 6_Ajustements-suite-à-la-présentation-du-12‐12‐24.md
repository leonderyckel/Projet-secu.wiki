# Remaniement de la topologie du réseau 



<img src="https://github.com/user-attachments/assets/8ca03c57-c93d-4497-93d2-5bda74932a91" alt="Image" width="1500" />


# Remaniement des rules firewall


<img src="https://github.com/user-attachments/assets/80da4ed3-8326-4c98-8f0f-ae3369435cdf" alt="Image" width="1500" />

![image](https://github.com/user-attachments/assets/f8a0cbfe-413c-4dc6-b783-024b67358024)
![image](https://github.com/user-attachments/assets/86868f84-df75-42f3-a20b-3eb37b6aaae5)



# Ajout de mesures de sécurité dans les switchs du réseau 

Les ajouts mentionnés ci dessous sont purement fictifs et je pense pas qu'on aura le temps de réellement les implémenter dans notre réseau 

## Se protéger contre : `ARP Cache Poisoning`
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
**Solution : DHCP Snooping**
* Activer DHCP Snooping : Restreint les réponses DHCP uniquement aux ports de confiance
```
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
```
* Configurer les ports de confiance : Les ports menant au serveur DHCP sont configurés en mode trust
```
interface GigabitEthernet0/1
ip dhcp snooping trust
```
* Limiter le taux des requêtes DHCP sur les ports clients : Évite les attaques d'inondation.
```
interface GigabitEthernet0/2
ip dhcp snooping limit rate 10
```
* Vérifier la configuration : Consulter les bindings DHCP autorisés.
```
show ip dhcp snooping binding
```
## Se protéger contre : `MAC Address Flooding`
**Solution : Port Security**

* Configurer Port Security : Limiter le nombre d’adresses MAC par port.

```
interface GigabitEthernet0/1
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security violation shutdown
```

* Sticky MAC Address : Apprend dynamiquement les adresses MAC autorisées et les sauvegarde.

```
switchport port-security mac-address sticky
```

* Surveiller l’état de Port Security : Consulter les violations.

```
show port-security
```

## Se protéger contre : `CDP Flooding` 

**Solution :  Désactiver CDP**

* Désactiver CDP globalement :

```
no cdp run
```

* Désactiver CDP par port :

```
interface GigabitEthernet0/1
no cdp enable
```

## Se protéger contre : `STP Exploit` 
**Solution : STP Guard**

* Activer BPDU Guard : Désactive les ports recevant des BPDUs non prévus.

```
spanning-tree portfast bpduguard default
```

* Activer Root Guard : Empêche un switch malveillant de devenir racine STP.

```
interface GigabitEthernet0/1
spanning-tree guard root
```

## Se protéger contre : `DTP Exploit`

**Solution : Désactiver DTP**


* Configurer les ports en mode access : Empêche la négociation de trunks.

```
interface GigabitEthernet0/2
switchport mode access
switchport nonegotiate
```

* Configurer les trunks explicitement : Limiter les VLANs autorisés.

```
interface GigabitEthernet0/1
switchport trunk allowed vlan 10,20,30
```

* Configurer un VLAN natif non utilisé : Évite les attaques sur le VLAN natif.

```
switchport trunk native vlan 999
```
