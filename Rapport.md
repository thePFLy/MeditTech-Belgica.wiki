## Membres du groupe

- Dourov Maxime
- Gendebien Jonas
- Meire Julien
- Moers Simon
- Montalto Logan

## Topologie (schéma logique)

to do (Jonas). -> Une topologie logique détaillée permettant de définir, expliciter et situer les
différentes sécurités à mettre en place

## Topologie physique

![290875616-424077d9-4b36-4803-bfcc-f2976d1d1a03](https://github.com/thePFLy/MeditTech-Belgica/assets/92318644/a7f65b85-204e-4c18-814f-32c109b6c425)

## Diagramme de flux

A améliorer / review

## Tableau des subnets

Voici les réseaux utilisés. Les Décription Machine 1 / Machine 2 correspondent à un réseau entre deux machines.

| Déscription | Subnet | Masque | Passerelle par défaut |plage DHCP |
| --- | --- | --- | --- | --- |
| FW-01 / SWL3 LAN | 10.1.0.0 | /30 | / |/ |
| LAN | 10.1.0.0 | /24 | / | / |
| VLAN PROD (10) | 10.1.10.0 | /24 | .1 | .50 -> .99 |
| VLAN IT (20) | 10.1.20.0 | /24 | .1 |.50 -> .99 |
| VLAN MED (30) | 10.1.30.0 | /24 | .1 | .50 -> .99 |
| TRUSTED | 10.10.1.0 | /29 | .1 | / |
| FW-01 / FW-02 | 10.0.0.4 | /30 | / | / |
| DMZ | 10.20.0.0 | /24 | .1 |/ |
| WIFI | 10.30.0.0 | /24 | .1 | .2 -> .254 |


## Justification de la topologie

### FIREWALL
Le premier firewall qui va jouer le rôle de sécurité par rapport aux attaques provenant du LAN vers les serveurs ou l'interface LAN du FW-01. Il est placé au centre des communications internes pour proteger les services contre les attaques malveillantes provenant donc des machines tel que une machine introduite dans le réseau interne ou même un attaquants en interne filtrant le trafic entrant et sortant et en n'autorisant que le trafic vers les serveurs hébergeant les services DNS et DHCP de la TRUSTED et bloquant l'accès aux machines en dehors du VLAN des médecins vers l'AD contenant des fichiers sensibles tel que le dossier médicaux des patients.

Un deuxieme firewall qui va jouer un rôle important car il gère l'accès depuis l'exterieur est installé afin de protégé la base de donnée qui contient des informations utilisateurs, telles que des informations d'identification, des données personnelles, ce qui en fait une cible attrayante pour les cybercriminels. Il est en fait une couche de protection supplémentaire pour les données stockés dans la base de donnée. Il empêche aussi toutes connexions vers les zones internes.

Nous avons réflechi au nombre de firewall utile pour cette entreprise. Le fait d'avoir un firewall qui est dédié pour protéger la zone DMZ et le WIFI et un autre placé du côté de la TRUSTED zone et de la LAN. La configuration est alors plus claire et plus sécurisée car nous avons des règles définies pour chaques zones. De plus la surveillance du trafic séparé en zones est plus simple avec deux firewall. 
Même si un firewall est compromis l'autre est toujours en place pour fournir donc une protection.

Au vu de la taille de l'entreprise, un firewall aurait pu être suffisant étant donné du nombre de machines et de serveurs dans le réseau. Cependant, le fait que l'entreprise veuille prioriser la sécurité de l'infrastructure car les données sensibles tel que les dossiers médicaux des patient sont un élément important à sécuriser, nous a convaincu d'ajouter un deuxième firewall. De plus la gestion et donc l'évolutivitée est plus simple a gérer avec cette topologie. 

Dernièrement, plus de firewall serait totalement inutile et overkill point de vue sécuritée et prix de l'infrastrucure. Le fait d'avoir trop de firewall pourrait ausi impacter les performances

### LAN

### TRUSTED

### DMZ

### WIFI
Nous avons décidé de séparer physiquement le réseau invité de la TRUSTED zone et du LAN de l'entreprise pour empêcher des accès non autorisé aux ressources internes grâce au firewall et à l'emplacement du wifi. En plus de ça depuis le wifi via des règles du FW-02 nous autorisons seulement l'accès au web de la DMZ. 

### VPN
La place du VPN est définie sur le FW-01 pour des raisons logiques de sécurité et d'accès. Le vpn sera accessible par les médecins via openVPN quand ils sont en déplacement. Les médecins doivent pouvoir accéder à l'AD pour consulter les dossiers médicaux à distance, ils ont donc accès à la TRUSTED zone via un port personnalisé par sécurité.

### MAIL
L'entreprise Meditech Belgica souhaite externalisé le mail sur office365 sans doute par facilité pour les utilisateurs et les admins. De ce fait, pas besoin de serveur mail interne/externe, le point à configurer serait d'un point de vue utilisateur la configuration de la sécurité des boites mail office365.

### NAT


## Fichiers de configuration

## Justification de la configuration

### Règles firewall

### Configuration VPN

### Configuration du DHCP

(lease time, etc)

### Configuration DNS

### Configuration de l'AD

### Ports utilisés


## aller plus loin

### Appareils d'imagerie médicales (scan, radio)

### Imprimantes

### Lien 4G au niveau du Firewall

## Conclusion

Une conclusion qui précise, entre autres, le rôle de chacun dans le travail.