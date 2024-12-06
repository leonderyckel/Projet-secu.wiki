Bonnes pratiques de sécurité appliquées dans la topologie réseau

**1. Segmentation du réseau et VLANs <br>**
Mise en œuvre : Nous avons divisé le réseau local (LAN) en plusieurs VLANs (Médecins, Secrétaires, Patients) afin de garantir que les utilisateurs de chaque groupe n'ont accès qu'aux ressources nécessaires. Cela réduit la surface d'attaque en limitant les déplacements latéraux entre segments. Le VLAN Patients (VLAN 30) est strictement isolé des ressources critiques telles que le contrôleur de domaine et le serveur de fichiers, minimisant ainsi les risques d'accès non autorisé ou de compromission. <br>
Avantage en matière de sécurité : L'isolation des actifs critiques (Active Directory, DNS, serveurs de fichiers) des utilisateurs moins fiables (patients) améliore la sécurité globale en empêchant la propagation des logiciels malveillants ou des accès non autorisés.

**2. Règles de pare-feu strictes et contrôle d'accès**
<br>
Mise en œuvre : Des pare-feux pfSense ont été déployés sur les deux sites pour gérer le flux de trafic entre les VLANs et le tunnel VPN IPSec. Des règles spécifiques ont été appliquées pour restreindre l'accès entre VLANs et imposer le principe du moindre privilège :
Le VLAN Patients est bloqué pour l'accès aux ressources critiques telles que le contrôleur de domaine, DNS, DHCP et le serveur de fichiers.
Les VLANs Médecins et Secrétaires ont un accès sécurisé aux serveurs critiques via le tunnel VPN IPSec. Les medecins sur site et connecté à distance sont les seuls à pouvoir accèder au serveur de dossier medicaux tandis que les secretaire et les medecins peuvent acceder au serveur de gestion administrative.
Les VLANs Patients sont limités à des services spécifiques comme DHCP et les services web.
Avantage en matière de sécurité : L'application de règles strictes garantit que seul le trafic autorisé est permis, réduisant ainsi le risque d'accès non autorisé, de fuite de données ou d'attaques.
<br>
**3. Tunnel VPN IPSec pour une communication sécurisée site-à-site**
<br>
Mise en œuvre : Un tunnel VPN IPSec a été configuré entre les pare-feux pfSense des sites LAN et Cloud, chiffrant toutes les données en transit et garantissant une communication sécurisée entre les sites. Seul le trafic des VLANs Médecins et Secrétaires est autorisé à traverser le tunnel vers les serveurs de fichiers et web hébergés sur le site Cloud. Le trafic du VLAN Patients est restreint au port HTTP dans le tunnel VPN, les autres ports étant explicitement bloqués.
Avantage en matière de sécurité : Le VPN IPSec garantit que les données entre les sites sont chiffrées et protégées contre les interceptions, les falsifications et les attaques de type "man-in-the-middle". <br>

**4. Contrôle d'accès et authentification via Active Directory**  <br>
Bonnes pratiques : L’authentification centralisée via Active Directory (AD) garantit que tous les utilisateurs sont authentifiés avant d’accéder aux ressources réseau.
Mise en œuvre : Le contrôleur de domaine (DC) est hébergé sur le site LAN dans la DMZ, offrant une authentification centralisée pour les utilisateurs des VLANs Médecins et Secrétaires. Cela permet un contrôle d'accès précis, exigeant que les utilisateurs s'authentifient avant d'accéder aux serveurs critiques, systèmes de fichiers ou services web.
Avantage en matière de sécurité : Active Directory applique des politiques strictes d’authentification des utilisateurs (complexité des mots de passe, expiration, etc.), réduit les risques d'accès non autorisé et garantit une gestion appropriée des droits d'accès pour chaque utilisateur.<br>

**5. Journalisation et surveillance**  <br>
Mise en œuvre : Les journaux des pare-feux pfSense sont régulièrement surveillés pour analyser les modèles de trafic et détecter toute tentative d'accès suspecte ou non autorisée. Les journaux des serveurs et des passerelles VPN sont également collectés pour détecter rapidement toute violation ou mauvaise configuration.
Avantage en matière de sécurité : Une surveillance continue et une analyse des journaux permettent d'identifier et de répondre rapidement aux menaces de sécurité, assurant ainsi une atténuation rapide des risques et la conformité aux politiques de sécurité. <br>

**6. Chiffrement fort pour les données en transit**  <br>
Mise en œuvre : Le tunnel VPN IPSec garantit que toutes les données transmises entre le site LAN et le site Cloud sont chiffrées à l'aide d'algorithmes cryptographiques robustes (par exemple, AES-256). Cela protège les données sensibles contre tout accès non autorisé pendant leur transit sur Internet.
Avantage en matière de sécurité : Le chiffrement garantit la confidentialité, l’intégrité et l’authenticité des données, les protégeant contre les écoutes ou les falsifications. <br>

**7. Contrôle d'accès des utilisateurs et principe du moindre privilège <br>**
Mise en œuvre : Les comptes utilisateurs pour les Médecins et les Secrétaires sont gérés via Active Directory, avec des politiques garantissant qu'ils n'ont accès qu'aux services et données nécessaires. Le VLAN Patients est restreint de manière à ne pas pouvoir accéder aux serveurs internes, ne permettant qu’un accès à Internet et aux ressources web.
Avantage en matière de sécurité : En appliquant le principe du moindre privilège, les utilisateurs sont empêchés d'accéder à des ressources sensibles, réduisant ainsi la probabilité d'accès non autorisé ou de fuite accidentelle de données.





