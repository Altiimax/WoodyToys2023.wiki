## Documentation serveur d'autorité (SOA)

### Arborescence des fichiers
```
├── Public
│   ├── soa
│   │   ├── Dockerfile
│   │   ├── named.conf
│   │   ├── woodytoys.forward.zone
│   │   └── woodytoys.reverse.zone
├── Intranet
│   ├── soa
│   │   ├── Dockerfile
│   │   ├── named.conf
│   │   ├── woodytoys.lab.zone
│   │   └── woodytoys.reverse.zone
└── docker-compose.yml
```
### Lancement du service dans le docker compose
**Le service public**:
```
  external_soa:
    build:
      context: ./Public/soa
      dockerfile: Dockerfile
    ports:
      - "165.22.67.79:53:53/udp"
      - "165.22.67.79:53:53/tcp"
    container_name: external_soa
```
**Le service interne**:
```
  soa:
    build:
      context: ./Intranet/soa
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.2
    container_name: soa
```
### Dockerfile
```
# Image de base
FROM ubuntu:latest

# Installation des paquets nécessaires
RUN apt-get update && apt-get install -y bind9

#Création du répertoire pour les logs
RUN mkdir /var/log/named

# Copie les fichiers de configuration
COPY named.conf /etc/bind/named.conf
COPY woodytoys.lab.zone /etc/bind/woodytoys.lab.zone
COPY woodytoys.reverse.zone /etc/bind/woodytoys.reverse.zone

# Ouverture des ports
EXPOSE 53/tcp
EXPOSE 53/udp

# Lancement de bind9
CMD ["named" ,"-g"]
```
### Fichiers de configuration du service interne
<details>
<summary>named.conf</summary>

```
options {
    directory "/var/cache/bind";
    allow-query { 
        192.168.1.0/24;
        127.0.0.1;
    };
    allow-recursion { none; };
    recursion no;

    // Configure the IPs to listen on here.
    listen-on port 53 {any;};
    listen-on-v6 { none; };

    pid-file "/var/run/named/named.pid";
    allow-transfer { none; };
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
    type master;
    file "/etc/bind/woodytoys.lab.zone";
    allow-update { none; };
    notify no;
};

zone "1.168.192.in-addr.arpa" IN {
    type master;
    file "/etc/bind/woodytoys.reverse.zone";
    allow-update { none; };
    notify no;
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
Le fichier named.conf permet de configurer les réseaux qui auront accès à nos zones ainsi que le choix de la récursion, le port d'écoute...  
Dans notre cas, le réseau interne est "192.168.1.0/24" et nous souhaitons que seules les machines présentes puissent y accéder.
Deux zones ont été ajoutées afin de faire autorité dessus: 
- "woodytoys.lab" qui permet de traduire les noms de domaine en adresse ip
- "1.168.192.in-addr.arpa" qui fait une traduction inversée, elle obtient le nom grâce à l'ip qu'on lui fournit  
Il y a également un champ "logging" qui va pouvoir afficher les logs dans un dossier selon le type de requête.
</details>

<details>
<summary>woodytoys.lab.zone</summary>

```
$TTL 86400
$ORIGIN woodytoys.lab.
@           IN      SOA     ns.woodytoys.lab.     hostmaster.woodytoys.lab. (
                            1          ; serial
                            21600      ; refresh after 6 hours
                            3600       ; retry after 1 hour
                            604800     ; expire after 1 week
                            86400 )    ; minimum TTL of 1 day

; Name server for the domain
            IN      NS      ns.woodytoys.lab.
; Mail record
            IN      MX      10      mail.woodytoys.lab.
; Resource records
ns          IN      A       192.168.1.2
resolver    IN      A       192.168.1.3
mail        IN      A       192.168.1.4
erp         IN      A       192.168.1.5
```
Le fichier de zone indiquant les adresses ip des différents services ainsi que le nom associé. Le champ "$ORIGIN" indique le Fully Qualified Domain Name du serveur.
</details>

<details>
<summary>woodytoys.reverse.zone</summary>

```
$TTL 86400
$ORIGIN 1.168.192.in-addr.arpa.
@           IN      SOA     ns.woodytoys.lab.     hostmaster.woodytoys.lab. (
                            1          ; serial
                            21600      ; refresh after 6 hours
                            3600       ; retry after 1 hour
                            604800     ; expire after 1 week
                            86400 )    ; minimum TTL of 1 day

; Name server for the domain
            IN      NS      ns.woodytoys.lab.

;Resource records
2           IN      PTR     ns.woodytoys.lab.
3           IN      PTR     resolver.woodytoys.lab.
4           IN      PTR     mail.woodytoys.lab.
5           IN      PTR     erp.woodytoys.lab.
```

Le reverse zone file demande un en-tête "$ORIGIN" avec l'adresse ip inversée (l'ordre des octets).  
Chaque ressource contient le numéro qui correspond à son adresse.  
Exemple: le resource record 2 correspond à 192.168.1.2 et pointe vers ns.woodytoys.lab.
</details>

### Fichiers de configuration du service public
<details>
<summary>named.conf</summary>

```
options {
    directory "/var/cache/bind";
    allow-query { 
        any;
    };
    allow-recursion { none; };
    recursion no;

    // Configure the IPs to listen on here.
    listen-on port 53 {any;};
    listen-on-v6 { none; };

    pid-file "/var/run/named/named.pid";
    allow-transfer { none; };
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

zone "l2-2.ephec-ti.be" IN {
    type master;
    file "/etc/bind/woodytoys.forward.zone";
    allow-update { none; };
    notify no;
};

zone "67.22.165.in-addr.arpa" IN {
    type master;
    file "/etc/bind/woodytoys.reverse.zone";
    allow-update { none; };
    notify no;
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
Le fichier named.conf permet de configurer les réseaux qui auront accès à nos zones ainsi que le choix de la récursion, le port d'écoute...  
Deux zones ont été ajoutées afin de faire autorité dessus: 
- "l2-2.ephec-ti.be" qui permet de traduire les noms de domaine en adresse ip
- "67.22.165.in-addr.arpa" qui fait une traduction inversée, elle obtient le nom grâce à l'ip qu'on lui fournit  
Il y a également un champ "logging" qui va pouvoir afficher les logs dans un dossier selon le type de requête.
</details>

<details>
<summary>woodytoys.forward.zone</summary>

```
$TTL 86400
$ORIGIN l2-2.ephec-ti.be.
@           IN      SOA     ns.l2-2.ephec-ti.be.     hostmaster.l2-2.ephec-ti.be. (
                            2023052001          ; serial
                            21600      ; refresh after 6 hours
                            3600       ; retry after 1 hour
                            1209600    ; expire after 1 week
                            86400 )    ; minimum TTL of 1 day

; Name server for the domain
            IN      NS      ns.l2-2.ephec-ti.be.
; Mail record
            IN      MX  10  mail.l2-2.ephec-ti.be.
; Resource records
ns          IN      A       165.22.67.79
mail        IN      A       165.22.67.79
www         IN      A       165.22.67.79
b2b         IN      A       165.22.67.79

@           IN      TXT     "v=spf1 ip4:165.22.67.79 ~all"

mail._domainkey.l2-2.ephec-ti.be.   3600   IN      TXT (
  "v=DKIM1; h=sha256; k=rsa; p="
  "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAqa1M+LDvsM5QEm4l93i5rLsDQd1VZCbt3a4HBkBhFlk8nD7pcqEBuid+zPDl/9GXv3XEllYRgfO1OftWx7nmP5WkTyWl94oUhs/mDJy9bgoSShFaTQcNKltHad5JQ5J5AJ1OGFejyV83TfaJwQ4S"
  "8awBK6S0Hq/8v9lw2wTJlJJtcbKfRt3d55y6RbWpKthiNT/luqvjPX+WDgQrosGmZ6DFOK45u0uUK2/lltLWWPeh/aIPRnxLYF2gwSwzwg+8d0lViKhJ7HdVv4bkctr4MlA1aKqf8dSo7IXMelvVhYh/T1697PxLx1AYYO4IGpWmVew0Iu1O38Nmdr4c1BieNQIDAQAB")

_dmarc      IN      TXT     "v=DMARC1;p=quarantine;sp=quarantine;adkim=r;aspf=r;"
```
Le fichier de zone indiquant les adresses ip des différents services ainsi que le nom associé. Le champ "$ORIGIN" indique le Fully Qualified Domain Name du serveur.  
Trois records TXT sont présents:
1) Le premier est le SPF (Sender Policy Framework), il permet d'indiquer quelles adresses IP sont autorisées à envoyer des mails avec notre nom de domaine.
2) Le second est le DKIM (DomainKeys Identified Mail), il s'agit de la clé publique de notre signature pour prouver que le message vient bien de nous.
3) Le dernier, le DMARC (Domain-based Message Authentication, Reporting, and Conformance) va permettre d'agir sur les messages où les protocoles DKIM et SPF ont échoué en appliquant des effets supplémentaires. Dans notre cas, les messages destinés au domaine ou sous-domaine seront mis en quarantaine.
</details>

<details>
<summary>woodytoys.reverse.zone</summary>

```
$TTL 86400
$ORIGIN 67.22.165.IN-ADDR.ARPA.
@           IN      SOA     ns.l2-2.ephec-ti.be.     hostmaster.l2-2.ephec-ti.be. (
                            1          ; serial
                            21600      ; refresh after 6 hours
                            3600       ; retry after 1 hour
                            604800     ; expire after 1 week
                            86400 )    ; minimum TTL of 1 day

; Name server for the domain
            IN      NS      ns.l2-2.ephec-ti.be.

;Resource records
79          IN      PTR     ns.l2-2.ephec-ti.be.
79          IN      PTR     mail.l2-2.ephec-ti.be.
79          IN      PTR     www.l2-2.ephec-ti.be.
79          IN      PTR     b2b.l2-2.ephec-ti.be.

```

Le reverse zone file demande un en-tête "$ORIGIN" avec l'adresse IP inversée (l'ordre des octets).  
Chaque ressource contient le numéro (dernier octet de l'IP) qui correspond à son adresse.  
</details>


## Maintenance du service

Afin d'ajouter de futurs services, il faudra créer un resource record pour chaque service supplémentaire, dans le fichier de zone ET dans le fichier de reverse zone.   
Pour ajouter un resource record dans une zone, il faut préciser le type:
- A pour IPv4
- AAAA pour IPv6
- MX pour du courriel  

Exemple:  
```<nom>    IN     A    <ip_du_service>```

Pour la reverse zone, c'est plus facile, il faut juste préciser le dernier octet de l'adresse ip et le nom qui lui correspond.  
Exemple:  
```24    IN    PTR    exemple.woodytoys.lab.```

### Troubleshooting
Si des erreurs venaient à survenir, les premiers réflexes à avoir sont les suivants:
- vérifier que le port 53 tcp + udp est ouvert sur la machine et sur les containers Docker
- vérifier les fichiers de zone, la configuration est-elle dans une syntaxe correcte ? Tous les services sont répertoriés avec l'adresse exacte ? le paramètre $ORIGIN est présent ? 
- vérifier les fichiers named.conf du soa, est-ce que les zones sont correctement référencées ?
Si le problème survient toujours, il reste la possibilité de vérifier les logs dans le dossier /var/log/named du container défaillant. Deux fichiers (misc.log et query.log) permettront de fournir plus de contexte aux erreurs.