## Résolveur DNS
Le résolveur DNS a pour but de répondre aux requêtes des utilisateurs en interrogeant les serveurs d'autorité.  
Il s'occupe de la récursion et du relai des requêtes vers la zone que le SOA occupe.  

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

Tout comme le SOA, nous avons deux zones supplémentaires: "woodytoys.lab" et "1.168.192.in-addr.arpa".  
Cependant, elles sont en type "forward" ce qui signifie qu'elles vont relayer les demandes vers le serveur d'autorité en précisant l'adresse de celui-ci.

## Maintenance du service
Pour garder un résolveur fonctionnel, il faudra ajouter les futures zones à relayer en précisant:
- le nom
- le type
- l'ip vers laquelle on souhaite rediriger

Il ne faut pas oublier d'ajouter la reverse zone si celle-ci est configurée sur le SOA.

Exemple: 
```
zone "<nom_du_domaine>" IN {
    type forward;
    forwarders { <ip_du_SOA> };
    forward only;
```