## Membres du groupe

- Dourov Maxime
- Gendebien Jonas
- Meire Julien
- Moers Simon
- Montalto Logan -  absent

## Topologie (schéma logique)

![g66](https://github.com/thePFLy/MeditTech-Belgica/assets/92318644/31f47de7-3a16-42a5-acda-93de446ca4dc)

Diagramme de flux

![flow_chart](https://github.com/thePFLy/MeditTech-Belgica/assets/44191284/e04d2b4c-e982-4d42-96bb-570b364531df)


## Topologie physique

![image](https://github.com/thePFLy/MeditTech-Belgica/assets/92318644/a4b34f1c-446d-4efc-b76b-590600a1008d)


## Tableau des subnets

Voici les réseaux utilisés. Les Décription Machine 1 / Machine 2 correspondent à un réseau entre deux machines.

| Déscription | Subnet | Masque | Passerelle par défaut |plage DHCP |
| --- | --- | --- | --- | --- |
| FW-01 / SWL3 LAN | 10.1.0.0 | /30 | / |/ |
| VLAN PROD (10) | 10.1.10.0 | /24 | .1 | .50 -> .99 |
| VLAN IT (20) | 10.1.20.0 | /24 | .1 |.50 -> .99 |
| VLAN MED (30) | 10.1.30.0 | /24 | .1 | .50 -> .99 |
| TRUSTED | 10.10.1.0 | /29 | .1 | / |
| FW-01 / FW-02 | 10.0.0.4 | /30 | / | / |
| DMZ | 10.20.0.0 | /24 | .1 |/ |
| WIFI | 10.30.0.0 | /24 | .1 | .2 -> .254 |


## Justification de la topologie

### FIREWALL
Le premier firewall va jouer le rôle de sécurité par rapport aux attaques provenant du *LAN* vers les serveurs ou l'interface *LAN* du FW-01.

Un deuxième firewall qui va jouer un rôle important car il gère l'accès depuis l'extérieur. Il est installé afin de protégé la base de donnée qui contient des informations utilisateurs. Il empêche aussi toutes connexions vers les zones internes.

Nous avons réfléchis au nombre de firewall utile pour cette entreprise et avons décidé d'en implémenter deux. Ce n'est pas plus sécurisé mais cela nous permet de configurer plus facilement et clairement les règles pour les différentes zones. De plus la surveillance du trafic séparé en zones est plus simple avec deux firewalls. 
Même si un firewall est compromis l'autre est toujours en place. De ce fait nous ne perdons que le web mais nous gardons la connexion VPN.

De plus, si le 2e FW tombe, nous pouvons configurer le premier pour que les médecins puissent s'y connecter en 4G et toujours accéder aux services internes.

Au vu de la taille de l'entreprise, un firewall aurait pu être suffisant étant donné du nombre de machines et de serveurs dans le réseau. Cependant, le fait que l'entreprise veuille prioriser la sécurité de l'infrastructure car les données sensibles tel que les dossiers médicaux des patient sont un élément important à sécuriser, nous a convaincu d'ajouter un deuxième firewall. De plus la gestion et donc l'évolutivitée est plus simple a gérer avec cette topologie. 

En cas de défaillance de l'ISP, la connexion Internet pourrait basculer sur une connexion 4G en utilisant le firewall. Cette redondance garantit la disponibilité continue des services, ce qui donc permettrait aux utilisateurs de rester connectés même en cas de panne de l'ISP.

Dernièrement, plus de firewall serait totalement inutile et overkill point de vue sécuritée et prix de l'infrastrucure. Le fait d'avoir trop de firewall pourrait ausi impacter les performances

### LAN
Dans la zone *LAN* il y'a:
- 2 PC administrateurs pour gérer l'infrastructure
- 2 PC pour la réception et 2 PC pour le secrétariat
- 3 PC pour les 3 médecins actuels
Nous avons prévus l'ajout de PC avec une plage d'adresse IP assez grande. Lors de l'ajout d'un PC il sera automatiquement ajouté en tant que PC secrétariat/réception. 

Pour cela:

Nous avons séparés notre *LAN* en différents *VLANS*:
- **VLAN 10**: *PROD* (secrétariat/réception)
- **VLAN 20**: *IT* (admins)
- **VLAN 30**: *MED* (medecins)

Le but de cet agencement est encore une fois la sécurité et la flexibilité. Les PC des médecins devront avoir accès à l'AD et les autres seront bloqués par le firewall, c'est la raison principale de leur séparation. 

Les administrateurs ont quant à eux accès aux différents équipements réseaux tel que les switch firewall et routeurs (en *SSH* ou *HTTPS* pour les *PFSENSE*).

### TRUSTED
La *TRUSTED* zone se trouve logiquement séparée du *LAN* et de la *DMZ*. Au niveau des serveur, après réflexion, nous avons installé 1 seul serveur qui gère le *DNS*, le *DHCP* et les dossiers médicaux car:

1. les différents rôles de ce serveur (*dns, dhcp, ad*) pourront être sécurisé en autorisant que les machines du LAN à accéder au DNS et DHCP. Les dossiers médicaux ne seront accessible que par le PC du VLAN 30 (MED) et les médecins qui se connecteront à distance à l'aide du VPN.

2. Les performances demandées sont suffisante pour l'entreprise.

3. Avoir deux machines ne règlerait pas le problème d'une potentielle panne.

4. L'entreprise souhaitait regrouper DNS et DHCP dans un même serveur. Il y a donc eu possibilité d'ajouter un serveur de fichier.

Le serveur web se trouve dans la *DMZ* et non dans la *TRUSTED*, pour cause, les patients doivent accéder au site web depuis l'extérieur et prendre rendez-vous via celui-ci. Il est donc préférable de ne pas le placer dans cette zone.

### DMZ
Deux serveurs sont présents dans cette zone: le serveur web et la base de donnée.
Ceux-ci permettront que les clients prennent rendez-vous depuis l’extérieur ou du réseau *WIFI*. La base de donné est du **postgresql** et expose le port 5432, le serveur WEB est sous **nginx** (performance, stabilité) et expose les ports 80-8080-443. 

### WIFI
Nous avons décidés de séparer physiquement le réseau invité de la TRUSTED zone et du LAN de l'entreprise pour empêcher des accès non autorisé aux ressources internes grâce au firewall et à l'emplacement du wifi. En plus de ça depuis le wifi via des règles du FW-02 nous autorisons seulement l'accès au web de la DMZ. 

### VPN
La place du VPN est définie sur le FW-01 pour des raisons logiques de sécurité et d'accès. Le vpn sera accessible par les médecins via openVPN quand ils sont en déplacement. Les médecins doivent pouvoir accéder à l'AD pour consulter les dossiers médicaux à distance, ils ont donc accès à la TRUSTED zone via un port personnalisé par sécurité.

### MAIL
L'entreprise Meditech Belgica souhaite externalisé le mail sur office365 sans doute par facilité pour les utilisateurs et les admins. De ce fait, pas besoin de serveur mail interne/externe. Les ports d'envoi et de réception des mails doivent tout de même être ouvert au niveau des firewall.

### NAT
on ouvre la NAT pour le serveur WEB et database. Le port 777 est aussi ouvert pour autoriser le VPN depuis l'extérieur.

## Fichiers de configuration
<details>
<summary> FW1 </summary>

```
!
!OSPF
!

install package FRR
enable ospf routing
enable log adjancy 
router id 1.1.1.1
default area 0.0.0.0
enable redistribuate connected network

interfaces: area 0.0.0.0
ignore MTU

OPENVPN

```

**Voir justification pour les règles firewall**


</details>
<details>
<summary> FW2 </summary>

```
!OSPF

install package FRR
enable ospf routing
enable log adjancy 
router id 4.4.4.4
default area 0.0.0.0
enable redistribuate connected network

interfaces: area 0.0.0.0
ignore MTU

```

**Voir justification pour les règles firewall**

</details>

### LAN [10.1.0.0/24]

<details>
<summary> Configuration SWL3-LAN-01 </summary>

```
en 
conf t
line console 0
logging synch
exit
hostname SWL3-LAN 

ip routing

int g0/0
no switchport
ip add 10.0.0.2 255.255.255.252
no shut

vlan 10
name PROD

vlan 20
name IT

vlan 30
name MED

int vlan 10
ip address 10.1.10.1 255.255.255.0
ip helper-address 10.10.1.2
no shut

int vlan 20
ip address 10.1.20.1 255.255.255.0
ip helper-address 10.10.1.2
no shut

int vlan 30
ip address 10.1.30.1 255.255.255.0
ip helper-address 10.10.1.2
no shut 
exit

int g0/1
no shut
exit

int g0/2
no shut
exit

int g0/3
no shut
exit
router ospf 1
network 10.1.10.0 0.0.0.255 area 0
network 10.1.20.0 0.0.0.255 area 0
network 10.1.30.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
passive-interface g0/1
passive-interface g0/2
passive-interface g0/3

access-list 1 permit 10.1.20.0 0.0.0.255
access-list 1 deny any

ip domain-name meditech.belgica.be
crypto key generate rsa
username admin secret grp08jjsm!

line vty 0 4
transport input ssh
login local
access-class 1 in

do copy run start
```
</details>
<details>
<summary> Configuration SW-LAN-01 </summary>

```
en
conf t
line console 0
logging synch
exit
hostname SW-LAN-01

vlan 10
name PROD
vlan 20
name IT
vlan 30
name MED

int range g1/0-3
switchport mode access
switchport access vlan 10
description reception-PROD
exit

int range g2/0-3
switchport mode access
switchport access vlan 10
description reception-PROD

int range g3/0-3
switchport mode access
switchport access vlan 10
description reception-PROD

int g0/1
switchport mode access
switchport access vlan 20
description admn-IT

int g0/2
switchport mode access
switchport access vlan 10
description secretary-PROD

int g0/3
switchport mode access
switchport access vlan 10
description reception-PROD

int g0/0
switchport trunk encapsulation dot1Q
switchport mode trunk

do copy run start
```
</details>
<details>
<summary> Configuration SW-LAN-02 </summary>

```
en
conf t
line console 0
logging synch
exit
hostname SW-LAN-02

vlan 10
name PROD
vlan 20
name IT
vlan 30
name MED

int range g1/0-3
switchport mode access
switchport access vlan 10
description reception-PROD
exit

int range g2/0-3
switchport mode access
switchport access vlan 10
description reception-PROD

int range g3/0-3
switchport mode access
switchport access vlan 10
description reception-PROD

int g0/1
switchport mode access
switchport access vlan 10
description secretary-PROD

int g0/2
switchport mode access
switchport access vlan 20
description admin-IT

int g0/3
switchport mode access
switchport access vlan 10
description reception-PROD

int g0/0
switchport trunk encapsulation dot1Q
switchport mode trunk

do copy run start
```
</details>
<details>
<summary> Configuration SW-LAN-03 </summary>

```
en
conf t
line console 0
logging synch
exit
hostname SW-LAN-03

vlan 10
name PROD
vlan 20
name IT
vlan 30
name MED

int range g1/0-3
switchport mode access
switchport access vlan 10
description reception-PROD
exit

int range g2/0-3
switchport mode access
switchport access vlan 10
description reception-PROD

int range g3/0-3
switchport mode access
switchport access vlan 10
description reception-PROD

int g0/1
switchport mode access
switchport access vlan 30
description medecin-MED

int g0/2
switchport mode access
switchport access vlan 20
description medecin-MED

int g0/3
switchport mode access
switchport access vlan 10
description medecin-MED

int g0/0
switchport trunk encapsulation dot1Q
switchport mode trunk

do copy run start
```
</details>
<details>
<summary> Configuration poste clients LAN-01 </summary>

```
secretary-LAN-01
--------------------------
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname secretary-LAN-01

--------------------------
reception-LAN-01
--------------------------
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname reception-LAN-01
````
</details>

<details>
<summary> Configuration poste clients LAN-02 </summary>

```
admin-LAN-02
--------------------------
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname admin-LAN-02

--------------------------
secretary-LAN-02
--------------------------
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname secretary-LAN-02
```
</details>
<details>
<summary> Configuration pour poste clients LAN-03 </summary>

```
medecin-LAN-01
--------------------------
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname medecin-LAN-01

--------------------------
medecin-LAN-02 
--------------------------
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname medecin-LAN-02

--------------------------
medecin-LAN-03
--------------------------
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname medecin-LAN-03
```
</details>

### TRUSTED [10.10.0.0/24]

<details>
<summary> DHCP </summary>

```
Configuration:
Default gateway en .1
DNS en 10.10.0.2
- vlan 10: 
name PROD, 10.1.10.50 -> .99
- vlan 20: 
name IT, 10.1.20.50 -> .99
- vlan 30: 
name MED, 10.1.30.50 -> .99

Lease-Time -> 24h
```
</details>
<details>
<summary> DNS</summary>

```
Configuration:
FORWARD:
www -> serveur web
api -> serveur database
REVERSE:
creation de la zone (vide -> empêche usurpation)
```
</details>

### DMZ [10.20.0.0/24]

<details>
<summary> DB-DMZ </summary>

```
# eth0
auto eth0
iface eth0 inet static
	address 10.20.0.2 
        netmask 255.255.255.0
        gateway 10.20.0.1
````
</details>
<details>
<summary> WEB-DMZ </summary>

```
# eth0
auto eth0
iface eth0 inet static
	address 10.20.0.3
        netmask 255.255.255.0
        gateway 10.20.0.1
````
</details>


### WIFI [10.30.0.0/24]

<details>
<summary> WIFI-USER-01</summary>

```
# DHCP config for eth0
auto eth0
iface eth0 inet dhcp
	hostname wifi-USER-01
````
</details>

## Justification de la configuration

### Règles firewall
FW-01
bloquage :
de l'add spoofing  -> on bloque les réseaux privés pas used (172 et 192)

on bloque le host 0.0.0.0

on bloque le traffic loopback -> 127.0.0.0

on blique les ip utilisé pours des docs ->  192.0.2.0

on bloque le multicast -> 224.0.0.0

on bloque  -> 255.255.255.255 (requete de diffusion)

on bloque des paquets icmp

on bloque le traffic vers le broadcast -> en .255

**FW-01:**

<details>
<summary> LAN </summary>

![image (1)](https://github.com/thePFLy/MeditTech-Belgica/assets/71373002/6a8cef71-834b-4d2f-8918-6994bbccf515)

![image (9)](https://github.com/thePFLy/MeditTech-Belgica/assets/71373002/ed47eec3-a892-4d25-95a0-4c1715da351b)

</details>

<details>
<summary>TRUSTED</summary>

![image (7)](https://github.com/thePFLy/MeditTech-Belgica/assets/71373002/9b2cfdec-435f-4aa4-bd79-fb751e0c7178)

</details>

<details>
<summary>WAN1</summary>

![image](https://cdn.discordapp.com/attachments/1152188598028873739/1186073454353584138/image.png?ex=6591ebfb&is=657f76fb&hm=78e7e411d1aec6b0e67a66fdb39bf94a7cfb7848b3abf5e597afb6a1657e857b&)

</details>

<details>
<summary>WAN2</summary>

![image](https://cdn.discordapp.com/attachments/1152188598028873739/1186073114229100595/image.png?ex=6591ebaa&is=657f76aa&hm=eb60f17adcc2961278ab638af079a9c4004c13df0d99377d6a5283323bc3b239&)

</details>

**FW-02:**

<details>
<summary> LAN </summary>

![image](https://cdn.discordapp.com/attachments/1152188598028873739/1186072327507677245/image.png?ex=6591eaef&is=657f75ef&hm=af6fd4eace770565238942da3fc3ec78978925f8fd3b8572f35721bf26090f2a&)

</details>

<details>
<summary> DMZ </summary>

![image](https://github.com/thePFLy/MeditTech-Belgica/assets/71373002/ac88d8d1-18d4-4268-a35e-b0dfbae94894)

</details>

<details>
<summary>WIFI</summary>

![image](https://cdn.discordapp.com/attachments/1152188598028873739/1186074726494380173/image.png?ex=6591ed2a&is=657f782a&hm=edac11ca747a8f482b55f8134d11b49daae06d8932f41dcfc43df692eef23491&)

</details>

<details>
<summary>WAN</summary>

![image(7)](https://github.com/thePFLy/MeditTech-Belgica/assets/71373002/91c37677-5e68-41d6-9376-3df16b8e070d)

</details>

on allow que les paquets web/dhcp/dns depuis la lan et les paquets pour folder sharing depuis les pc du vlan medecin
on allow le traffic mail pour le office externe

Nous utilisons des limiteurs et filtrage par protocole pour nous protéger des attaques par flooding. Toutes les connexions venant de l'extérieur seront des requêtes web, nous allons filtrer le protocole https. 

### Configuration VPN
La configuration VPN utilise le port 7777 et nécessite des certificats. L'option "Dynamic IP" est activée, permettant aux utilisateurs de partager leur connexion 4G pour changer dynamiquement leur adresse IP. Pour renforcer la sécurité, la topologie "net30" est sélectionnée, plaçant les clients dans des sous-réseaux /30. Bien que cela réduise les adresses IP, cela suffit étant donné le faible nombre de médecins utilisant le VPN. Pour éviter la mise en cache des identifiants, l'option "auth-nocache" est ajoutée.

Une bonne pratique serait d'avoir toujours un certificat de secours en cas de problème pour garantir le bon fonctionnement du VPN.

### Configuration SSH
La configuration SSH implique l'utilisation de mots de passe distincts pour le switch Layer 3 (SWL3) et l'accès est limité au VLAN 20. Les mots de passe sont stockés de manière sécurisée sous forme de hachage.



### Configuration du DHCP

<details>
<summary> VLAN </summary>
En gérant les requêtes DHCP par VLAN, nous limitons la charge globale du réseau en confinant le trafic DHCP à ce vlan.

Il est également plus aisé de configurer les pools et accès en segmentant par vlans. Ainsi, nous empêchons le risque de conflit d'adresse IP.
</details>

<details>
<summary> LAN </summary>

Un lease time d'une journée est plus adapté pour notre LAN car:
- Nous sommes dotés d'un nombre prévisible d'appareils. 
- Les appareils du LAN sont pas nombreux donc libérer une adresse trop souvent ne serait pas utile (contrairement au pc public)
- Le fait de le définir à une journée est un peu un entre deux entre le jamais renouveler et le faire trop régulièrement

De plus, une durée de location longue peut simplifier la gestion et l'administration du réseau.

Pour se protéger du DHCP flooding, nous voulions configurons sur notre serveur Windows le nombre de requêtes DHCP qu'il peut recevoir. Malheureusement, nous n'avons pas accès aux règles GPO pour l'AD sur notre serveur.

Au niveau du pare-feu, nous bloquons le trafic DHCP ne provenant pas de la LAN ou trusted zone. Nous n'avons alors pas besoin de nous protéger contre une attaque DHCP flooding.

Cela est impossible mais dans l'éventualité où une personne se connecterait physiquement et tenterait par une attaque DHCP flooding de rediriger le trafic sur son serveur DHCP, nous pourrions configurons sur les interfaces du SW-TRUSTED-01 et du SWL3-LAN du DHCP snooping.

Étant donné que nos postes clients sont virtualisés grâce à une image, à chaque reboot ces dernières sont construites avec une nouvelle Mac address. Impossible donc d'utiliser Dynamic Arp Inspection. Il est donc infaisable d'enregistrer manuellement les adresses Mac pour se protéger du ARP cache poisoning.

Une idée était de configuré sur le serveur DHCP, uniquement les adresses MAC autorisées à envoyer des requêtes DHCP. Mais avec notre soucis, cela nous est impossible à configurer.

</details>
<details>
<summary> DMZ </summary>

Un petit lease time (1h) peut contribuer à la sécurité du réseau en réduisant le risque que des appareils non autorisés accèdent au réseau pendant une longue période. De plus, une durée de location courte peut améliorer la précision de la surveillance et du dépannage du réseau, car elle reflète plus fréquemment l’état actuel du réseau. En hébergeant un Wi-Fi public qui dessert de nombreux visiteurs, nous souhaitons utiliser une durée de location courte pour libérer rapidement des adresses IP et éviter d'en manquer.

Nous utilisons à nouveau un limiteur sur notre Pfsense pour se prémunir contre le DHCP flooding.

</details>

### Configuration DNS

Limiteur sur le Pfsense pour limiter le trafic et empêcher les attaques par déni de services.

Règles FW pour limiter l'accès aux personnes autorisées.

N'ayant pas de serveur DNS dans la DMZ, nous ne devons pas nous soucis d'attaques comme le cache poisoning ou le DNS Spoofing. Si toutefois nous décidons pour l'avenir d'en déployer un, il faudrait utiliser DNSSEC et désactiver les réponses récursives pour se protéger correctement.

Nous avons créé une zone reverse pour empêcher qu'un utilisateur malveillant nous l'usurpe.

### Configuration de l'AD

L'Active Directory à comme rôle : DHCP, DNS et file server. 

Des comptes utilisateurs ont été créés pour chaque fonction.

Notre version Windows ne nous a pas permis de créer des règles gpo.

### Ports

<details>
<summary> Active Directory </summary>

![image (4)](https://github.com/thePFLy/MeditTech-Belgica/assets/71373002/894e2a09-5f8f-4faa-9470-af6f2bc12c33)

</details>

### Configuration contre ARP cache poisoning

Comme expliqué dans le point DHCP -> LAN, nous ne pouvons pas configurer les adresses mac statiquement. De toute manière, la LAN n'a pas besoin de se protéger contre cette menace car elle ne communique pas avec l'extérieur. 

### Configuration STP Exploit

N'ayant pas de boucle dans notre infrastructure, nous n'avons pas besoin de configuré Spanning Tree et de le protéger.

### Configuration DTP Exploit

Nous n'utilisons pas DTP pour la négociation automatique. A la place, nous configurons manuellement le mode de fonctionnement de chaque port en fonction de son rôle prévu dans le réseau.

De plus, nous configurons le VLAN natif sur les ports trunk pour éviter les vulnérabilités qui pourraient être exploitées par un changement du VLAN natif par une attaque DTP.

## aller plus loin

### Appareils d'imagerie médicales (scan, radio)
Si on avait besoin d'installer ce genres d'appareil, un VLAN serait ajouté pour ce matériel. Les ports des machines d'imagerie médicale connectées en local devraient être autorisés pour permettre la communication des données générées par ces dispositifs. 

### Imprimantes
Dans le cas ou des imprimantes sont ajoutées par la suite elles seraient dans le VLAN 10 (PROD).

### WI-FI

Bloquer certains URL, certains d'entre eux sont connus pour être à problèmes. 

Idem pour certains protocoles


## Conclusion

Ce projet a été une tâche fort complexe et a représenté une charge de travail conséquente qui a demandé une assez grande organisation et coordination de notre part. Néanmoins, le fait de pouvoir enfin mettre en pratique ce côté du cours de réseau dont on nous parle depuis la première année était très enrichissant. Devoir apprendre de nouveaux protocols de notre côté et expérimenter avec certains modèles de matériels auxquels nous ne sommes pas habitué nous a vraiment poussé à sortir de notre zone de confort. Aujourd'hui il est facile de considéré la sécurité comme la partie la plus importante lorsque l'on parle de réseaux, et ce travail a été d'une part une excellente introduction à ce que représente réellement la sécurité des réseaux de nos jour, mais aussi une opportunité de montrer notre bonne assimilation de la matière des cours de réseaux de cette année et de toutes les années précédentes.

Nous avons travaillé ensemble ou en général par 2 (via discord + Proxmox): Une personne sur la machine et l'autre supervisant le tout ou reprennant la première personne (review).
Les autres éléments du groupe disponibles pendant ce temps travaillait sur le rapport et la recherche de sécurité.
Au niveau de la topologie, nous avons tous réflechi lors des TP à celle-ci. 

| Tâche | Participants |
| --- | --- |
| TOPOLOGIE | Simon / Julien / Jonas / Max |
| SSH | jonas / Simon |
| VPN | Simon / Max |
| WIKI | Julien / Simon |
| ROUTER CISCO | Simon / Julien / Max |
| SWITCH CISCO | Simon / Julien / Max |
| ROUTAGE | Simon / Julien / Max |
| REGLES FIREWALL | Maxime / Simon / Julien / Jonas |
| DHCP | Julien / Max |
| DNS | Max |
| WEB | Max |
| WIFI | Max / Simon |
| AD | Simon / Max |
| Schéma Topologique précis | Jonas |
| RECHERCHES SECU | Julien |