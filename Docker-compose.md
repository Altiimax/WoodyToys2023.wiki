# Explications

Ci-dessous se trouve notre docker compose, il s'agit du fichier reliant tous nos services et offrant un déploiement très pratique en ne devant écrire que 2 lignes de commandes:
- `docker compose up -d`: lance le docker compose en mode detached qui va faire tourner tous les services en fond
- `docker compose down`: arrête les services du fichier

Le fichier contient 2 parties distinctes: la partie `services` et la partie `networks`.  

### Les services
Un service est écrit comme tel (dans la partie `services`):
```
<nom_du_service>:
  build:
    context: <chemin_vers_dockerfile>
    dockerfile: <nom_du_dockerfile>
  container_name: <nom_personnalisé>
  networks:
    <nom_du_reseau>:
      ipv4_address: <ip_statique>
```
des options supplémentaires peuvent être ajoutées:
- `dns`: On précise l'adresse IP d'un ou plusieurs serveurs à ajouter au container, Docker utilisant uniquement ceux connus de l'hôte par défaut.
- `ports`: les ports qu'il faut ouvrir entre le container et l'hôte afin de communiquer avec l'extérieur.

### Les réseaux
Un réseau (ou sous-réseau) est écrit ainsi (dans la partie `networks`):
```
<nom_du_reseau>:
  name: <nom_du_reseau>
  ipam:
    driver: default
    config:
      - subnet: <ip_reseau_et_son_masque> (ex: 192.168.0.0/24)
        gateway: <ip_statique> (optionnel car docker prend la première adresse disponible par défaut mais permet d'être sûr de sa configuration)
```
Docker n'autorisera pas la création d'un sous-réseau ayant la même plage d'adresse que le réseau bridge (celui de Docker par défaut). 
# Docker compose
Voici notre fichier pour les services internes:
```
version: "3"
services:
  soa:
    build: 
      context: ./Intranet/soa
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.2
    container_name: soa

  resolver:
    build: 
      context: ./Intranet/resolver
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.3
    container_name: resolver
    

  mail:
    dns: 192.168.1.3
    build:
      context: ./Intranet/mail
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.4
    container_name: mail

  web_erp: 
    dns: 192.168.1.3
    build: 
      context: ./Intranet/web
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.5
    container_name: erp

  web_public:
    dns: 192.168.1.3
    build:
      context: ./Public/web_public
      dockerfile: Dockerfile
    ports:
      - 80:80/tcp
    networks:
      intranet:
        ipv4_address: 192.168.1.6
    container_name: web_public
    
  client:
    dns: 192.168.1.3
    build: 
      context: ./Intranet/client
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.7
    container_name: client

  client2:
    dns: 192.168.1.3
    build: 
      context: ./Intranet/client2
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.8
    container_name: client2

networks:
  intranet:
    name: intranet
    ipam:
      driver: default
      config:
        - subnet: 192.168.1.0/24
          gateway: 192.168.1.1
```