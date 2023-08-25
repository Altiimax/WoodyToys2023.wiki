### Auteur: _Christopher Fauconnier_
# Biens à protéger
### Ports du serveur
Le serveur mail doit pouvoir limiter l'ouverture des ports uniquement sur ceux nécessaires à l'envoi et à la réception pour réduire la surface d'attaque (hardening).   
Il s'agit de la première étape à mettre en oeuvre afin de sécuriser le service. 

### Disponibilité
Dès lors qu'un serveur mail existe sur internet, il sera forcément victime d'attaques DOS, ou du moins soumis à un grand nombre de tentatives de connexion.  
Ces connexions risquent de ralentir le serveur et de polluer les logs, agrandissant la taille de ceux-ci.

### Confidentialité
Seuls les utilisateurs ayant un compte pourront se connecter, une authentification sera obligatoire.  
Pour cela, une méthode de login sera sélectionnée et un protocole d'authentification sera mis en place sur notre MSA.  
Il faut s'assurer que les données des mails soient sécurisées ainsi que les mots de passe. Ceux-ci devront être chiffrés pour éviter d'être interceptés. 

### Integrité
Un mail doit pouvoir être vérifiable par son destinataire, il faut garantir qu'il provient bien de nous avec une signature de notre serveur.  

### Propreté du courriel
Le serveur mail doit pouvoir accepter du courrier venant de l'extérieur mais celui-ci doit être garanti sans virus et sans spam afin de conserver une boite de réception saine.  
Bien qu'il soit évident que les virus sont à interdire, les spams sont tout aussi gênants dans le cadre d'une entreprise car ils entravent le temps de travail d'un employé et prennent de la place, diminuant ainsi la productivité.

### Le serveur ne doit pas servir de relai ouvert
Seuls les mails provenant du domaine interne sont autorisés à quitter le serveur (@l2-2.ephec-ti.be ou @mail.l2-2.ephec-ti.be).  
Les redirections de mail sont interdites.

### Usurpation d'identité
Il faut empêcher l'utilisation de notre nom de domaine par des serveurs tiers pour envoyer des mails.

# Risques
- Attaques Brute Force ou DOS: forte probabilité avec risques élevés/très élevés selon le contenu des mails du compte de l'entreprise.
- Réception de SPAM: malgré une diminution des spams depuis plusieurs années, ceux-ci circulent encore et toujours. Probabilité moyenne d'en recevoir et faible impact sur la sécurité.
- Réception de virus: selon une évolution des [statistiques](https://www.altospam.com/actualite/2019/05/statistiques-sur-les-spams-et-le-phishing-les-virus-et-ransomwares-et-les-publicites/#:~:text=Le%20taux%20moyen%20de%20mails,souvent%20en%20dessous%20de%200.5%25.) de mai 2019, le taux moyen d'envoi d'un virus est de 2.48%. Si celui-ci est faible, le risque de compromettre des informations importantes de l'entreprise ou du client qui l'ouvre est élevé.
- Un logiciel pourrait écouter les conversations entre un client et un serveur afin d'intercepter les données (si manque de chiffrement dans les échanges par exemple). Risques modérés mais impact élevé si une fuite de données venait à arriver.
- Si le serveur autorise toutes les sources d'envoi et sert de relai ouvert, il sera vite fiché comme générateur de spam, ce qui peut dénigrer la réputation de l'entreprise. 
- Un serveur mail pourrait se faire passer pour nous en récupérant notre nom de domaine.  

# Tableau récapitulatif
| Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------ | ----------- | ------ | -------------------- | ------------- |
| Déni de service | Haute | Élevé | Élevé | fail2ban |
| Virus | Faible | Élevé | Élevé | anti-virus (Amavis) |
| Divulgation des informations confidentielles pendant le transport | Moyen | Élevé | Élevé | TLS, SASL, S-MIME |
| Mail spoofing | Moyen | Élevé | Élevé | SPF, DKIM, DMARC |
| Open Relay | Moyen | Moyen | Modéré | Configuration MSA (Postfix) |
| SPAM | Moyenne | Faible | Faible | anti-spam (Amavis qui intègre SpamAssassin) |

# Contre-mesures et mise en place
### Ports du serveur
Sur notre VPS (OS: Ubuntu 20.04 LTS), le pare-feu est activé avec la commande suivante: `sudo ufw enable` et autorise les ports suivants:
- 25 (SMTP)
- 465 (SMTPS)
- 587 (SMTPS)
- 993 (IMAPS)
- 995 (POP3S)  

Un port est activé en entrant cette commande: `sudo ufw allow <port_number>/tcp`.  
Pour vérifier les ports actifs ainsi que l'état du pare-feu: `sudo ufw status`.

### Confidentialité
Afin de chiffrer nos messages et méthodes d'authentification, nous allons employer TLS et SASL (pour l'authentification).  
Tout ceci se passe dans nos MSA et MDA: Postfix et Dovecot.  
La première étape pour permettre l'utilisation de ces services est l'authentification auprès d'une autorité afin d'obtenir un certificat et sa clé. Ils serviront à nous authentifier et à chiffrer nos données.  
Nous avons utilisé LetsEncrypt avec certbot pour créer le notre mais il existe d'autres fournisseurs.  

<details><summary>Configuration Postfix</summary>

Voici les différentes options à ajouter à Postfix dans le fichier main.cf (dans le dossier /etc/postfix/):
- TLS:
```
smtpd_tls_cert_file = /etc/certificat/fullchain.pem
smtpd_tls_key_file = /etc/certificat/private.pem
smtpd_use_tls=yes
smtp_tls_security_level = may
smtpd_tls_security_level = may
smtpd_tls_protocols = !SSLv2, !SSLv3
smtp_tls_note_starttls_offer = yes
smtpd_tls_loglevel = 1
```
les deux premiers fichiers correspondants à notre clé et certificat LetsEncrypt générés plus tôt.
- SASL:
```
smtpd_sasl_auth_enable = yes
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain=$myhostname
```
Maintenant il faut décommenter la ligne (#15) `smtpd     pass  -       -       y       -       -       smtpd` dans le fichier /etc/postfix/master.cf pour autoriser le port 587.
</details>

<details><summary>Configuration Dovecot</summary>

Il faudra ajouter dans le fichier /etc/dovecot/dovecot.conf ceci:
```
ssl=required
disable_plaintext_auth = yes
```
On active le chiffrement et on retire l'authentification en clair.
Maintenant on se dirige dans le dossier /etc/dovecot/conf.d/ pour y modifier deux fichiers:
- 10-ssl/.conf
```
ssl = required
ssl_cert = </etc/certificat/fullchain.pem
ssl_key = </etc/certificat/private.pem
ssl_min_protocol = TLSv1.2
```
- 10-master.conf
```
service imap-login {
  inet_listener imaps {
    port = 993
    ssl = yes
  }
}
service pop3-login {
  inet_listener pop3s {
    port = 995
    ssl = yes
  }
}
service auth {
  # Postfix smtp-auth
  unix_listener /var/spool/postfix/private/auth {
    mode = 0666
    user = postfix
    group = postfix
  }
}
```
Les ports 993 et 995 sont désormais actifs et nécessitent une connexion sécurisée.
</details>

### Fail2ban
Pour éviter la surcharge de requêtes sur notre serveur mail, le paquet fail2ban a été installé et configuré comme suit: 
- /etc/fail2ban/jail.local
```
[dovecot]
enabled = true
port = pop3,pop3s,imap,imaps
filter = dovecot
logpath = /var/log/dovecot.log
maxretry  = 5

[postfix]
enabled  = true
port     = smtp,ssmtp
filter   = postfix
logpath  = /var/log/postfix.log
maxretry  = 5
```
- /etc/fail2ban/jail.d/custom.conf
```
[DEFAULT]
ignoreip = 127.0.0.1 165.22.67.79
findtime = 10m
bantime = 24h
maxretry = 5
```
Il va ignorer les tentatives de connexion de notre serveur (pour éviter un blocage possible) mais surveiller les logs de Postfix et Dovecot et établir des iptables ainsi que des règles dans le pare-feu si une adresse IP tente trop de connexions en peu de temps.  
Après 5 tentatives échouées, l'IP sera ban pendant une journée.

### Antivirus ET anti-spam
Notre antivirus et anti-spam est Amavis, une solution open-source qui permet d'activer plusieurs filtres sur postfix. Vous verrez plus bas qu'il permet aussi la signature des mails avec DKIM.  
Le service Amavis fonctionne avec les ports 10024 et 10025 par défaut. 
<details><summary>Voici comment l'activer avec Postfix:</summary>

- /etc/postfix/main.cf
```
content_filter = smtp-amavis:[127.0.0.1]:10024
receive_override_options = no_address_mappings
```
Cela permet d'activer l'écoute sur le port 10024 afin d'appliquer l'anti-spam
- /etc/postfix/master.cf
```
smtp-amavis     unix    -       -       -       -       2       smtp
      -o smtp_data_done_timeout=1200
      -o smtp_send_xforward_command=yes
      -o disable_dns_lookups=yes
      -o max_use=20

127.0.0.1:10025 inet    n       -       -       -       -       smtpd
        -o content_filter=
        -o local_recipient_maps=
        -o relay_recipient_maps=
        -o smtpd_restriction_classes=
        -o smtpd_delay_reject=no
        -o smtpd_client_restrictions=permit_mynetworks,reject
        -o smtpd_helo_restrictions=
        -o smtpd_sender_restrictions=
        -o smtpd_recipient_restrictions=permit_mynetworks,reject
        -o smtpd_data_restrictions=reject_unauth_pipelining
        -o smtpd_end_of_data_restrictions=
        -o mynetworks=127.0.0.0/8
        -o smtpd_error_sleep_time=0
        -o smtpd_soft_error_limit=1001
        -o smtpd_hard_error_limit=1000
        -o smtpd_client_connection_count_limit=0
        -o smtpd_client_connection_rate_limit=0
        -o receive_override_options=no_header_body_checks,no_unknown_recipient_checks,no_milters
```
Le premier point déclare le service smtp-amavis qui apparait dans le fichier main.cf et le 2e indique qu'il faut écouter le port 10025 du localhost pour vérifier les virus en appliquant une série de filtres configurables.  
Amavis s'occupe de rediriger le trafic entrant sur ces ports et de le réinjecter dans postfix une fois celui-ci analysé.  
IMPORTANT: il faut lancer la commande `freshclam` au moins une fois pour télécharger la dernière version de base de données antivirus appartenant à Amavis.   
Il est intéressant de préciser que la vérification de virus prend 1Go de RAM supplémentaire et peut ralentir un serveur possédant peu de ressources lors de la réception d'un mail.
</details>

<details><summary>Configuration d'Amavis</summary>

Nous avons vu comment intégrer Amavis dans Postfix mais pas comment configurer Amavis pour qu'il réagisse correctement.  
Tous les fichiers de configuration suivants se trouvent dans le dossier /etc/amavis/conf.d/:
- 05-node_id
```
use strict;
chomp($myhostname = `hostname --fqdn`);
$myhostname = "mail.l2-2.ephec-ti.be";
1;  # ensure a defined return
```
Amavis connait notre Fully Qualified Domain Name désormais.
- 15-content_filter_mode
```
use strict;
@bypass_virus_checks_maps = (
   \%bypass_virus_checks, \@bypass_virus_checks_acl, \$bypass_virus_checks_re);
@bypass_spam_checks_maps = (
   \%bypass_spam_checks, \@bypass_spam_checks_acl, \$bypass_spam_checks_re);
1;  # ensure a defined return
```
Par défaut les options "@bypass..." sont commentées, il faut les décommenter pour que la vérification des mails prenne effet.
- 50-user
```
$sa_tag_level_deflt = -9999;     # note minimale pour ajouter les tags X-Spam... à l'en-tête des emails
                                 # ici, nous sommes à peu près surs que le tag sera toujours présent
$sa_tag2_level_deflt = 5.0;      # note minimale pour ajouter le tag X-Spam-Flag: YES
                                 # et modifier l'objet
$sa_kill_level_deflt = 100;      # note à partir de laquelle les mails sont traités comme définis
                                 # par la variable $final_spam_destiny (ici ils sont acceptés)
$sa_spam_subject_tag = '[SPAM]'; # chaine ajoutée à l'objet de l'email
$final_spam_destiny       = D_PASS;

# Pour ne pas en dire trop sur les armes employées
$X_HEADER_LINE = "spam & virus filtering at l2-2.ephec-ti.be";
```
Il s'agit des paramètres pour décider à partir de quel score un mail est considéré comme spam. Il peut être autorisé, autorisé et modifié (comme ici) ou bien rejeté.

</details>

### Open Relay
Pour limiter l'envoi de mails à certaines adresses, Postfix possède des options très pratiques dans le fichier /etc/postfix/main.cf:
```
mynetworks = 165.22.67.79 127.0.0.0/8 [::1]/128
smtpd_recipient_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination
smtpd_relay_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination
```
Ainsi, seul le réseau 165.22.67.79 sera autorisé à envoyer des mails.

### Signature des mails (DKIM)
Amavis permet la signature des mails envoyés vers l'extérieur. Pour cela, il faut générer une clé privée et un record TXT avec la commande:  
`amavisd-new genrsa /var/lib/amavis/dkim/<nom_de_la_cle> 2048`.  
Pour afficher le record TXT à ajouter dans le DNS: `amavisd-new showkeys`  

Ensuite il faut modifier le fichier /etc/amavis/conf.d/50-user et ajouter: 
```
$enable_dkim_verification = 1;
$enable_dkim_signing = 1;

dkim_key('l2-2.ephec-ti.be', 'mail', '/var/lib/amavis/dkim/dkimkey.pem');
@dkim_signature_options_bysender_maps = (
  {
    '.' => {
      ttl => 30*24*3600,
      c => 'relaxed/simple'
    }
  }
);
```

### SPF et DMARC
Un mail provenant de @mail.l2-2.ephec-ti.be doit obligatoirement être envoyé depuis l'adresse IPv4 figurant dans le Resource Record du DNS sinon il s'agit d'usurpation d'identité.  
Pour éviter ce problème, un SPF (Sender Policy Framework) doit être ajouté dans le fichier de zone du DNS. Il va permettre de lister la ou les adresses IPv4/IPv6 autorisées à envoyer du courrier avec le nom de domaine.  
Exemple: `@           IN      TXT     "v=spf1 ip4:165.22.67.79 ~all"`  
Dans le cas où SPF et DKIM ne suffisent pas à authentifier un mail, le protocole DMARC permet de finir le tri. Il va indiquer les mesures à prendre, s'il faut rejeter, accepter ou mettre en quarantaine un mail.  
Exemple de DMARC: `_dmarc      IN      TXT     "v=DMARC1;p=quarantine;sp=quarantine;adkim=r;aspf=r;"`

# Surveillance
Tous les fichiers logs se trouvent dans le dossier /var/log du container.  
- postfix.log: le plus long car il listera toutes les tentatives de connexion ainsi que les protocoles utilisés, les mots de passe et utilisateurs ainsi que les adresses IP.
- dovecot.log: affiche toutes les opérations concernant la boite de réception (ouverture, modification, suppression...).
- fail2ban.log: toutes les informations concernant des changements effectués dans le pare-feu et les adresses bannies.

# Maintenance
### Certificat certbot
Le certificat doit être renouvelé tout les 3 mois via cette commande: `sudo certbot renew` afin de maintenir un domaine sécurisé.

### Mise à jour de la base de données antivirus
Il faut vérifier une fois par semaine si Amavis n'a pas mis à jour sa base de données via la commande `freshclam`.  
La dernière version sera automatiquement téléchargée et installée.

# Risques résiduels
Il s'agit des risques et dangers potentiels qui peuvent survenir malgré la mise en place de la sécurité.  
Ceux-ci peuvent être:
- Nouvelles vulnérabilités: bien que nos services soient sécurisés, des failles pourraient apparaitre dans le futur. Pour y remédier, il vaut mieux surveiller les mises à jours logiciels de nos services.
- Ingénierie sociale: c'est une pratique de manipulation psychologique à des fins d'escroquerie. Ce risque dépend des utilisateurs/employés de Woodytoys peu attentifs ou mal intentionnés.
- Configuration trop faible: si nos configurations (Dovecot, Postfix, SpamAssassin et ClamAV) ne sont pas suffisantes, des failles pourraient en découler.
- Attaque zero day: une attaque informatique qui survient lorsqu'une vulnérabilité n'a pas encore été découverte et qu'aucun correctif n'est prévu pour la contrer.
- Défaillances humaines: il est tout à fait probable qu'un problème survienne suite à une erreur du personnel. Par exemple: une fuite de données involontaire ou une négligence de sécurité.

Pour réduire ces risques persistants, il est crucial de maintenir les logiciels à jour, de rester vigilant face aux alertes de sécurité, de sensibiliser les utilisateurs aux bonnes pratiques de sécurité, et d'établir une solide stratégie de sauvegarde. Une surveillance constante de la sécurité et la réalisation de tests de pénétration peuvent aussi contribuer à repérer et à réduire les vulnérabilités éventuelles.

# Validation
Afin de vérifier nos services mail, nous allons tester le filtre anti-spam de SpamAssassin avec GTUBE (Generic Test for Unsolicited Bulk Email) fourni par la [documentation officielle](https://spamassassin.apache.org/gtube/) de leur site.  
Lors d'un envoi d'un mail qui contient le GTUBE, le serveur mail doit détecter le contenu comme du spam et agir en conséquence (mise en quarantaine, suppression ou autorisation avec en-tête personnalisé). Si ce n'est pas le cas, le filtre spam est mal configuré.  

Pour vérifier l'antivirus, EICAR propose un fichier test pour vérifier les antivirus présents dans des mails. Il suffit d'envoyer un mail contenant ce fichier (il peut être en txt, zip, .com) vers notre serveur et celui-ci sera intercepté et supprimé.  
Pour en être sûr, les logs de postfix indiqueront la suppression du mail pour risque d'infection.  

Il existe également des services tiers pour vérifier que notre mail marche correctement, ici nous emploierons [MXtoolbox](https://mxtoolbox.com/emailhealth/l2-chris.ephec-ti.be/). Si tout se déroule correctement, le site devrait afficher ceci:   
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/945f4771-633f-41e2-abe8-cf87805943a9)



# Bibliographie
https://wiki.archlinux.org/title/Amavis  
https://upcloud.com/resources/tutorials/secure-postfix-using-lets-encrypt
https://docs.digitalocean.com/support/how-can-i-renew-lets-encrypt-certificates/
https://www.eicar.org/download-anti-malware-testfile/
https://www.kaspersky.fr/resource-center/definitions/what-is-social-engineering
https://spamassassin.apache.org/gtube/