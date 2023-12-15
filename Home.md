# Topologie

## Schéma logique

![image](https://github.com/thePFLy/MeditTech-Belgica/assets/92318644/3f936f90-bec7-46ba-9b27-f3fcd2318bbf)


## Schéma physique

![image](https://github.com/thePFLy/MeditTech-Belgica/assets/92318644/424077d9-4b36-4803-bfcc-f2976d1d1a03)

## Diagramme de flux de données

![diagramme_flux](https://github.com/thePFLy/MeditTech-Belgica/assets/71373002/3d3764a2-7b19-4654-bcfc-708cb8cef179)

# sécurité à mettre en place et justification

## WIFI

- Séparer physiquement le réseau invité du réseau interne de l'entreprise pour éviter tout accès non autorisé aux ressources internes. Utiliser un VLAN pour cette séparation

- Utiliser un chiffrement fort (WPA2/WPA3) pour protéger les communications entre les appareils invités et le point d'accès Wi-Fi.

- Définir des politiques d'utilisation du réseau invité, comme les limitations d'accès, les règles de sécurité et les responsabilités des utilisateurs invités.

- Mise en place des systèmes de surveillance pour suivre l'utilisation du réseau invité, identifier les éventuelles activités suspectes et conserver des logs pour une analyse ultérieure si nécessaire.

- Limiter la durée d'accès au réseau invité pour éviter les connexions prolongées et réduire les risques potentiels.

## VPN

- Utilisation des méthodes d'authentification fortes comme les certificats ou les clés RSA pour que seuls les utilisateurs autorisés puissent se connecter au VPN.

- Utilisation de trafic VPN chiffré à l'aide de protocoles sécurisés (IPSec ou OpenVPN).

- Renouveler régulièrement les clés d'authentification et en les stockant de manière sécurisée.

- Mettre en place des politiques strictes de contrôle d'accès pour déterminer l'accès ressources et utiliser des logs pour garder sous surveillance l'activité vpn.

## Réseau globale

- Définir des règles de FW robustes limitant l'accès au réseau interne depuis l'extérieur et la DMZ.

- Toutes accès aux serveurs de fichiers doit être contrôlé, l'interne à accès aux deux serveurs tandis que seul le serveur WEB à accès au serveur de fichier externe.

- Séparer dans des réseaux différents les serveurs qui ne doivent pas communiquer ou le faire de manière sécurisée.