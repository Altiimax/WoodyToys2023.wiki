## Documentation Mail

Tous les fichiers de configuration qui vont suivre sont disponibles dans l'onglet "code" de notre page GitHub. La structure des fichiers est à conserver.

### Arborescence des fichiers
```
├── Public
│   ├── mail
│   │   ├── Dockerfile
│   │   ├── amavis
│   │   │   ├── 05-node_id
│   │   │   ├── 15-content_filter_mode
│   │   │   ├── 50-user
│   │   │   └── dkimkey.pem
│   │   ├── dovecot
│   │   │   ├── 10-auth.conf
│   │   │   ├── 10-master.conf
│   │   │   ├── 10-ssl.conf
│   │   │   └── dovecot.conf
│   │   ├── fail2ban
│   │   │   ├── custom.conf
│   │   │   └── jail.local
│   │   ├── postfix
│   │   │   ├── main.cf
│   │   │   └── master.cf
│   │   ├── fullchain.pem
│   │   └── private.pem
├── Intranet
│   ├── mail
│   │   ├── Dockerfile
│   │   ├── dovecot.conf
│   │   └── main.cf
└── docker-compose.yml
```
### Services dans docker compose

**Le service public**:
```
  external_mail:
    build:
      context: ./Public/mail
      dockerfile: Dockerfile
    ports:
      - "165.22.67.79:25:25/tcp"
      - "165.22.67.79:465:465/tcp"
      - "165.22.67.79:587:587/tcp"
      - "165.22.67.79:993:993/tcp"
      - "165.22.67.79:995:995/tcp"
    container_name: external_mail
```
**Le service interne**:
```
  mail:
    dns: 192.168.1.3
    build:
      context: ./Intranet/mail
      dockerfile: Dockerfile
    ports:
      - 25:25/tcp
      - 587:587/tcp
      - 110:110/tcp
      - 143:143/tcp
    networks:
      intranet:
        ipv4_address: 192.168.1.4
    container_name: mail
```

### Déploiement des services
Tous nos services sont prévus pour un lancement simultané en inscrivant la commande `docker compose up -d` depuis le répertoire possédant le fichier "docker-compose.yml". Cette commande va venir construire nos services en leur donnant un nom (attribué dans le docker-compose.yml), en ouvrant les ports spécifiés, attribuant une adresse IP statique si elle est précisée et enfin l'emplacement du Dockerfile ou le nom de l'image à pull depuis DockerHub (dans notre cas, il s'agit entièrement de Dockerfile sur mesure).  
Ici, nos services mail public et interne viendront créer leur image sur base de ces fichiers:  
**Dockerfile mail interne**
```
# Image de la distribution à utiliser
FROM ubuntu:latest

# Installe les paquets requis
RUN apt-get update -y && apt-get install
RUN apt install dovecot-imapd dovecot-pop3d -y
RUN apt install postfix -y
RUN apt install telnet -y

# Copie les fichiers postfix et dovecot
COPY main.cf /etc/postfix/
COPY dovecot.conf /etc/dovecot/

# Créer les utilisateurs + répertoire et modifie le mdp
RUN adduser tutu
RUN mkhomedir_helper tutu
RUN echo "tutu:tutu" | chpasswd
RUN adduser toto
RUN mkhomedir_helper toto
RUN echo "toto:toto" | chpasswd

# copy run script
COPY run.sh /run.sh
RUN chmod u+x /run.sh

# Ouverture des ports sur le container
EXPOSE 25/tcp
EXPOSE 110/tcp
EXPOSE 143/tcp

# Lancement des services
CMD service dovecot start && \
    service postfix start && \
    tail -f /dev/null
```

**Dockerfile mail public**
```
# Image de base
FROM ubuntu:latest

# Paquets nécessaires
RUN apt-get update -y && apt-get install -y
RUN apt install dovecot-imapd dovecot-pop3d -y
RUN apt install postfix -y
RUN apt install amavisd-new -y
RUN apt install spamassassin -y
RUN apt install clamav -y
RUN apt install fail2ban -y

# Certificats LetsEncrypt pour le ssl
COPY private.pem /etc/certificat/
COPY fullchain.pem /etc/certificat/

# Fichiers pour postfix
COPY postfix/main.cf /etc/postfix/
COPY postfix/master.cf /etc/postfix/

# Fichiers pour dovecot
COPY dovecot/dovecot.conf /etc/dovecot/
COPY dovecot/10-ssl.conf /etc/dovecot/conf.d/
COPY dovecot/10-master.conf /etc/dovecot/conf.d/
COPY dovecot/10-auth.conf /etc/dovecot/conf.d/

# fichiers antivirus, antispam et DKIM signature
COPY amavis/15-content_filter_mode /etc/amavis/conf.d/
COPY amavis/05-node_id /etc/amavis/conf.d/
COPY amavis/50-user /etc/amavis/conf.d/
RUN mkdir /var/lib/amavis/dkim
COPY /amavis/dkimkey.pem /var/lib/amavis/dkim/
RUN chown amavis:amavis /var/lib/amavis/dkim -R

# fail2ban pour postfix et dovecot
COPY /fail2ban/jail.local /etc/fail2ban/
COPY /fail2ban/custom.conf /etc/fail2ban/jail.d/

# Utilisateurs et mots de passe
RUN adduser tutu
RUN mkhomedir_helper tutu
RUN echo "tutu:tutu" | chpasswd
RUN adduser toto
RUN mkhomedir_helper toto
RUN echo "toto:toto" | chpasswd

# Ajout d'utilisateurs dans les groupes amavis et clamav pour les droits de lecture/écriture
RUN adduser clamav amavis 
RUN adduser amavis clamav

# Activation de Spamassassin
RUN update-rc.d spamassassin enable

# Téléchargement de la base de données pour antivirus
RUN freshclam

# Ports à exposer
EXPOSE 993/tcp
EXPOSE 995/tcp
EXPOSE 465/tcp
EXPOSE 587/tcp
EXPOSE 25/tcp

# Lancement des services
CMD service postfix start && \
    service dovecot start && \
    service amavis restart && \
    service spamassassin restart && \
    service fail2ban start && \
    tail -f /dev/null
```

Ces fichiers sont déjà commentés pour chaque opération qu'ils effectuent.  

### Modification de la configuration
Si pour une raison quelconque il fallait changer des paramètres ou ajouter des variables, la page [sécurité MAIL - mise en place](https://github.com/Altiimax/WoodyToys2023/wiki/S%C3%A9curit%C3%A9-MAIL#contre-mesures-et-mise-en-place) explique le fonctionnement des fichiers et donc comment les modifier. ATTENTION, cette page fait référence à la configuration du mail PUBLIC, le mail interne sera présenté ci-dessous.  

Le mail interne est beaucoup moins poussé que le mail public, il se préoccupe moins de la sécurité car il est prévu pour fonctionner dans un réseau isolé (docker network) sans connexion avec l'extérieur.  
Il est composé de 3 fichiers: le Dockerfile (vu plus haut), la configuration dovecot et celle de postfix.

<details>
<summary>dovecot.conf</summary>

```
protocols = pop3 imap
#Utilisation des utilisateurs systèmes et des shadow password
passdb {
  driver = shadow
}
userdb {
  driver = passwd
}

#Dovecot doit faire partie du groupe mail pour avoir les permissions sur /var/mail
mail_privileged_group = mail
#Indiquer à dovecot où sendmail stocke les mails et où il peut créer ses INBOX
mail_location = mbox:~/mail:INBOX=/var/mail/%u
#Pas de ssl par facilité dans le cadre du TP
ssl=no
disable_plaintext_auth = no

listen=*
#Configuration des logs : On veut un maximum d'information
log_path=/var/log/dovecot.log
auth_verbose = yes
auth_verbose_passwords = yes
auth_debug = yes
auth_debug_passwords = yes
mail_debug = yes
```
Il s'agit de la configuration par défaut de Dovecot si ce n'est qu'un chemin pour des logs a été ajouté (log_path).

</details>

<details>
<summary>main.cf</summary>

```
# Define server identity
myhostname = mail.woodytoys.lab
mydomain = woodytoys.lab

# Outgoing mail must use this as source address domain
myorigin = $mydomain
# Accepting local mail delivery for those destinations
mydestination = $myhostname localhost.$mydomain localhost $mydomain

smtpd_banner = $myhostname ESMTP $mail_name

# Network from which we accept smtp connexions
mynetworks = 192.168.1.0/24 127.0.0.0/8 [::1]/128
smtpd_relay_restrictions = permit_mynetworks, reject
# inet_interfaces = all

#Log configuration
maillog_file=/var/log/postfix.log
#debug_peer_list = woodytoys.lab
#debug_peer_level = 5
```
Le fichier de configuration de postfix, les paramètres `myhostname` et `mydomain` servent à indiquer le domaine et le FQDN qui sera employé avec les adresses mail.  
Le paramètre `mynetworks` doit aussi être modifié pour accepter les requêtes des réseaux qui sont autorisés à envoyer/recevoir du courrier.

</details>

### Tester le mail public et interne
Pour le mail public, il suffit de se connecter à une des adresses créées sur le container external_mail dans son Dockerfile (toto ou tutu) sur le port 993 (IMAPS) ou 995 (POP3S). Cela peut être fait depuis n'importe quel appareil étant donné que le serveur mail est disponible publiquement.  
Les adresses publiques peuvent recevoir du courrier depuis n'importe quelle adresse pourvu que celle-ci n'envoie pas de spam ou de virus (ces messages étant filtrés).  

Pour le mail interne, il faut passer par un container test ayant accès au réseau isolé du mail interne, dans notre cas nous possédons deux containers: client et client2. Ces containers possèdent divers outils de testing comme: telnet, iputils-ping, curl et mutt.  
Le dernier sera celui utilisé pour les mails. Pour que les tests marchent, il faut que le soa et le résolveur interne soient bien configurés.  
Pour cela, on peut taper cette commande depuis le container "client": `dig @192.168.1.3 mail.woodytoys.lab`, si tout est fonctionnel, le résolveur devrait répondre avec l'adresse IP du container mail interne.  
Après cette vérification, si vous êtes sur le container "client", vous pouvez vous connecter à l'utilisateur toto qui existe : `su toto`.  
Une fois cela fait, entrez la commande `mutt` qui devrait ouvrir l'interface du paquet du même nom. Si la configuration est correcte vous devriez arriver sur une boite vide.  
A partir de là vous pouvez écrire un mail via les commandes à l'écran et l'envoyer vers toto ou tutu@mail.woodytoys.lab.

### Troubleshooting

Configurer un serveur mail est loin d'être simple, toutes les informations que je donneront vont valoir pour le mail public et donc pour le mail interne dans une moindre mesure.

#### Mon serveur n'est pas reconnu
Vérifiez que votre fichier de zone dans le soa est bien configuré: est-ce que le mail est présent ? Y a-t-il un record MX ? Un record A ?  
Vérifiez aussi le fichier de reverse zone.

#### Je n'arrive pas à joindre les ports de mon serveur
Est-ce que le docker-compose.yml ouvre les bons ports ? le Dockerfile également ? Si oui alors il faut se pencher sur le fichier main.cf dans le dossier postfix et observer si `mynetworks` autorise l'IP du serveur.  
Ouvrez également les ports nécessaires du pare-feu sur le serveur.

#### Je ne reçoit pas de messages de l'extérieur
Il s'agit certainement du fait que les certificats ont expirés ou sont invalides pour employer les communications SASL. Il faut les renouveler avec certbot (je vous invite à voir la page [sécurité MAIL](https://github.com/Altiimax/WoodyToys2023/wiki/S%C3%A9curit%C3%A9-MAIL#certificat-certbot)) et ensuite les déplacer dans le dossier mail.

#### Tout fonctionne mais je ne peux pas envoyer de mails vers l'extérieur
Sans doute cela provient de votre ISP qui bloque le port 25 (port SMTP par défaut). Ce port est bloqué par défaut depuis quelques années par de nombreux fournisseurs afin de réduire le trafic de spam.

#### Comment vérifier que je ne reçois pas de tentatives de connexions suspectes ? 
Pour cela, le dossier `/var/log` est extrêmement utile : les fichiers dovecot.log, psotfix.log et fail2ban.log vous tiendront au courant de toutes les interactions effectuées sur le serveur.