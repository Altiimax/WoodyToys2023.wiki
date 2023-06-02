## Résolveur DNS
Le résolveur DNS a pour but de répondre aux requêtes des utilisateurs en interrogeant les serveurs d'autorité.  
Il s'occupe de la récursion et du relai des requêtes vers la zone que le SOA occupe.  

### Arborescence des fichiers

```
├── Public
│   ├── soa
│   │   ├── Dockerfile
│   │   ├── named.conf
│   │   ├── woodytoys.forward.zone
│   │   └── woodytoys.reverse.zone
├── Intranet
│   ├── resolver
│   │   ├── Dockerfile
│   │   └── named.conf
│   ├── soa
│   │   ├── Dockerfile
│   │   ├── named.conf
│   │   ├── woodytoys.lab.zone
│   │   └── woodytoys.reverse.zone
└── docker-compose.yml
```

### Description du service dans docker compose

```
services:
  resolver:
    build: 
      context: ./Intranet/resolver
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.3
    container_name: resolver
```
Le dossier de configuration du service se situe dans le dossier Intranet/resolver.  
Le service a comme adresse IP statique: 192.168.1.3 et un nom de container (resolver) pour être plus facilement modifiable via les commandes Docker.

### Dockerfile
```
# Image de base
FROM ubuntu:latest

# Installation des paquets nécessaires
RUN apt-get update && apt-get install -y bind9

#Création du répertoire pour les logs
RUN mkdir /var/log/named

# Copie du fichier de configuration
COPY named.conf /etc/bind/named.conf

# Ouverture des ports
EXPOSE 53/tcp
EXPOSE 53/udp

# Lancement de bind9
CMD ["named" ,"-g"]
```
### Fichier de configuration

```
options {
    directory "/var/cache/bind";
    allow-recursion {
        192.168.1.0/24;
        127.0.0.1;
    };
    // Configure the IPs to listen on here.
    listen-on port 53 {any;};
    listen-on-v6 { none; };
    pid-file "/var/run/named/named.pid";
    allow-transfer { none; };

    dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
    type master;
    file "db.local";
    allow-update { none; };
    notify no;
};

zone "127.in-addr.arpa" IN {
    type master;
    file "db.127";
    allow-update { none; };
    notify no;
};

zone "woodytoys.lab" IN {
    type forward;
    forwarders { 192.168.1.2; };
    forward only;
};

zone "1.168.192.in-addr.arpa" IN {
    type forward;
    forwarders { 192.168.1.2; };
    forward only; 
};

zone "l2-2.ephec-ti.be" IN {
    type forward;
    forwarders { 165.22.67.79; };
    forward only;
};

zone "67.22.165.in-addr.arpa" IN {
    type forward;
    forwarders { 165.22.67.79; };
    forward only; 
};

logging {
    channel "misc" {
        file "/var/log/named/misc.log" versions 4 size 4m;
        print-time YES;
        print-severity YES;
        print-category YES;
    };
    channel "query" {
        file "/var/log/named/query.log" versions 4 size 4m;
        print-time YES;
        print-severity NO;
        print-category NO;
    };
    category default {
        "misc";
    };
    category queries {
        "query";
    };
};
```
Pour modifier le résolveur, le champ "options" nous est utile afin de préciser les réseaux qui ont accès à la récursion ainsi que le port à l'écoute (53).  
D'autres options sont envisageables mais nous ne les utilisons pas dans le cadre de notre réseau interne.[(Documentation Bind)](https://bind9.readthedocs.io/en/v9_18_6/chapter3.html#resolver-caching-name-servers)  
La ligne ``dnssec-validation no`` désactive la validation dnssec (à éviter) mais notre configuration réseau Docker ne nous permet pas de l'activer sans que cela impacte le travail du résolveur: si le dnssec est activé, le résolver ne parvient plus à contacter le SOA et renvoyer les noms de domaine.  
Nous avons quatre zones configurées: "woodytoys.lab", "1.168.192.in-addr.arpa", "l2-2.ephec-ti.be" ainsi que "67.22.165.in-addr.arpa".  
Elles sont en type "forward" ce qui signifie que les demandes concernant ces domaines et adresses IP seront relayées vers le serveur d'autorité correspondant.

## Maintenance du service
Pour garder un résolveur fonctionnel, il faudra ajouter dans le fichier "named.conf" les futures zones à relayer en précisant:
- le nom
- le type
- l'ip vers laquelle on souhaite rediriger

Il ne faut pas oublier d'ajouter la reverse zone également si celle-ci est configurée sur le SOA.

Exemple d'ajout d'une zone: 
```
zone "<nom_du_domaine>" IN {
    type forward;
    forwarders { <ip_du_SOA> };
    forward only;
```

### Toubleshooting

Si des erreurs venaient à survenir, les premiers réflexes à avoir sont les suivants:
- vérifier que le port 53 tcp + udp est ouvert sur la machine et sur les containers Docker
- vérifier les fichiers de zone, la configuration est-elle dans une syntaxe correcte ? Tous les services sont répertoriés avec l'adresse exacte ? le paramètre $ORIGIN est présent ? 
- vérifier les fichiers named.conf du résolveur et soa, est-ce que les zones sont correctement référencées ?
Si le problème survient toujours, il reste la possibilité de vérifier les logs dans le dossier /var/log/named du container défaillant. Deux fichiers (misc.log et query.log) permettront de fournir plus de contexte aux erreurs.
