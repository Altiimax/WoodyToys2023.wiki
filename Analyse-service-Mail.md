## Identification des fonctionnalités
- Fournir une adresse mail sous format "nom.prenom@woodytoys.be" à chacun des employés
- Deux adresses génériques: 
  * contact@woodytoys.be -> redirigée chez la secrétaire
  * b2b@woodytoys.be -> redirigée chez les commerciaux
- Les employés peuvent envoyer/recevoir depuis un client mail sur les postes de l'entreprise.
- Possibilité d'utiliser leur mail à l'extérieur (déplacement/domicile)

## Identification des besoins techniques
- Il faudra un serveur de réception (POP/IMAP)
- Il faudra un serveur d'envoi (SMTP)
- Vérifier que les ports peuvent être ouverts sur la plateforme d'hébergement (dans notre cas: DigitalOcean n'autorise pas l'ouverture du port 25 par défaut [1] donc il faudra contourner cette restriction en changeant le port [2] ou en introduisant une demande au support)
- Ajouter les informations liées au mail dans le DNS (MX record)
- Vérifier que les messages ne contiennent pas de spam (à l'envoi et la réception) ni de virus

## Choix architecturaux
### Gestion des utilisateurs
Pour créer des comptes mails, il nous faut des utilisateurs. Ceux-ci peuvent être créés de diverses méthodes:
- via un utilisateur Unix: on créé un utilisateur sur le serveur qui disposera d'un répertoire mail
- via une base de données: les utilisateurs se connectent au serveur qui communique avec la base de données et qui stocke les informations à l'intérieur
Dans une entreprise professionnelle, le choix de la base de données serait le plus intéressant car il permettrait une gestion centralisée des comptes et une évolutivité plus importante que les utilisateurs Unix qui peuvent prendre de la place seraient trop peu mobiles.

### Gestion des mails
Il existe plusieurs façons de stocker des mails sur serveur:
- maildir: chaque message est stocké individuellement dans un dossier
- mbox: les messages sont stockés dans un fichier unique pour chaque utilisateur
- base de données: les messages sont stockés dans un volume avec sa propre gestion

Dans le cadre d'un projet professionnel et à déployer physiquement, je pense que la solution d'une base de données ou d'un maildir serait la plus viable pour la décomposition des mails en multiples répertoires, l'accès concurrentiel aux fichiers.  
Cependant, le format mbox dans le cadre d'un projet conteneurisé servant de prototype de réseautage, conviendrait au déploiement rapide et efficace d'utilisateurs tests pour vérifier la fonctionnalité de nos services.


## Sélection des logiciels
### Critères de sélection
Nous aurons besoin de logiciels permettant de configurer nos Mail Transport Agent (MTA) pour l'envoi et Mail Delivery Agent (MDA) pour la réception.  
De plus, une couche sécurité supplémentaire viendra vérifier les spams et autres virus possibles.  
Les logiciels doivent tous pouvoir tourner sur Linux car ils seront conteneurisés.

### Identification des candidats

MTA:
- Sendmail (devenu Proofpoint): est un des MTA les plus anciens et possède beaucoup de limitations par rapport aux concurrents actuel. [4]
- Postfix: il a été conçu comme alternative plus rapide, plus sécurisé et moins complexe que Sendmail par Wietse Venema (IBM research). [5]
- Exim: MTA gratuit développé par l'Université de Cambridge pour des systèmes d'exploitation basés sur Unix.
- QMail: a la même utilité que Sendmail ou Postfix mais il possède une architecture modulaire, comportant un ensemble de commandes simples, selon la règle du KISS (keep it simple and stupid). [6]

MDA:
- Fetchmail: c'est un agent de récupération mail gratuit supportant tous les protocoles en utilisation sur internet actuellement [7]. Il est souvent employé avec Procmail qui s'occupe de faire le tri de courriels.
- Dovecot: c'est un serveur IMAP et POP3 conçu pour les systèmes Unix qui a pour principal objectif la sécurité. Il est compatible avec Postfix et Exim nativement. Il supporte les formats mbox et Maildir. Il s'emploie généralement avec une base de données (MariaDB ou MySQL).
- Courier-IMAP: tout comme Dovecot, il est compatible avec Exim et Postfix ainsi que QMail. Il supporte Maildir en tant que format de stockage par défaut mais également mailbox.

Sécurité:
- SpamAssassin: plateforme anti-spam numéro 1 en open-source, elle utilise des plugins et scripts pour détecter les spams et les ajouter dans une base de données collaborative. 
- ClamAV: un logiciel antivirus pour systèmes UNIX, utilisé également avec les serveurs de courriels.
- Certificat SSL à installer sur notre serveur de messagerie

### Comparatif des solutions
| Nom | Rôle | Spécificités | Protocoles |
| --- | --- | --- | --- |
| Sendmail | MTA | Perd en popularité face à des concurrents plus rapides. | SMTP |
| Postfix | MTA | Alternative sécurisée et facile à administrer.[5] | SMTP |
| Exim | MTA | Intégration facilitée anti-spam et anti-virus, configuration complexe.[6] | SMTP |
| QMail | MTA | Architecture modulaire, absence de filtres anti-spam et anti-virus.[7] | SMTP |
| Fetchmail + Procmail | MTA/MDA | Récupération et tri des courriels, Procmail délaissé.[8] | SMTP, POP3, IMAP |
| Dovecot | MDA | Réputé pour la sécurité, auto-optimisation des indexs, authentification flexible. | POP3, IMAP |
| Courier-IMAP | MDA | Intègre webmail et filtre anti-spam, serveur IMAP indépendant. | IMAP, POP3, SMAP, LDAP, SSL |


### Choix de la solution
Nous avons décidé d'utiliser Postfix et Dovecot pour le prototype de réseau à fournir à l'entreprise WoodyToys. Postfix est devenu une référence parmi les agents de transport et permet une configuration rapide et plus simple que chez la concurrence. Les Mail Delivery Agent mentionnent également souvent qu'ils sont compatibles avec Postfix, ce qui en fait un avantage non négligeable.  
Pour le MDA, nous sommes partis vers Dovecot pour ses propositions de sécurité et ses outils autonomes permettant une gestion efficace des problèmes. Courier-IMAP était notre second choix car il est facile à mettre en place, ne nécessite pas de base de données (mais peut très bien intégrer Berkeley DB, MySQL ou PostgreSQL) et est réputé pour son évolutivité horizontale impressionnante.  
Niveau sécurité, SpamAssassin et ClamAV ont retenu notre attention et sont apparus comme les leaders dans leur catégorie, ils sont utilisés dans énormément d'ensemble de MTA/MDA et sont open-source.

## Instructions de configuration
Ajouter le serveur mail dans le Resource Record du DNS.  
Faire en sorte de pouvoir utiliser le service en dehors de l'entreprise.  
  
Mail Transport Agent:
- Modifier les ports pour permettre le trafic sortant (port 25 -> 587 / 465)
- Définir les adresses de redirection (email forwarding)
- Autoriser le pare-feu avec les ports nécessaires

Mail Delivery Agent:
- limiter la taille des mails (25Mo par exemple)
- Configurer l'authentification
- Limiter les interfaces d'écoute
- Configurer l'emplacement du Maildir/Mailbox
- Activer le chiffrement SSL/TLS
- Autoriser les ports sur le pare-feu (IMAP:143 - POP3:110)

Sécurité:
- Avoir un filtre anti-spam fonctionnel (à l'envoi ET à la réception) avec SpamAssassin
- Pouvoir analyser les emails ainsi que leur dangerosité avec un anti-virus (à l'envoi ET à la réception) avec ClamAV
- Authentification: installation d'un certificat SSL à employer avec nos agents de messagerie pour permettre:
  1. des connexions chiffrées entre le client et le serveur
  2. une authentification de notre identité
  3. une intégrité des données 
  4.  la confidentialité des informations de connexion du client.

## Bibliographie
[1] DigitalOcean, [why is SMTP blocked?](https://docs.digitalocean.com/support/why-is-smtp-blocked/?utm_medium=email&utm_source=newsletter&utm_campaign=july-2022&mkt_tok=MTEzLURUTi0yNjYAAAGF4DHKrtkTlEglJve1k_baYjTDlZw8nJUPJf2IY8E4MCn-ne_bUNq_ObruYBgdLEJaDGssZrXzTUXLvtV3YJQkKdrkHkXw20JMOckkQBn4vw4), 11 janvier 2021, consulté le 7 mars 2023  
[2] Sijin George, [DigitalOcean SMTP blocked – Here’s how to fix it](https://bobcares.com/blog/digitalocean-smtp-blocked/), 22 décembre 2018, consulté le 7 mars 2023  
[3] Matteo Duò, [How to Choose the Right SMTP Port (Port 25, 587, 465, or 2525)](https://kinsta.com/blog/smtp-port/), 5 octobre 2022, consulté le 7 mars 2023  
[4] Wikipedia, [Sendmail](https://fr.wikipedia.org/w/index.php?title=Sendmail&oldid=189441629), mis à jour le premier janvier 2022, consulté le 7 mars 2023  
[5] Postfix, [Postfix](https://www.postfix.org/), consulté le 7 mars 2023  
[6] Exim, [Exim](https://www.exim.org/), consulté le 3 août 2023  
[7] qmail, [qmail](https://fr.wikipedia.org/w/index.php?title=Qmail&oldid=201568857), 20 février 2023, consulté le 8 mars 2023  
[8] Fetchmail, [Fetchmail](https://www.fetchmail.info/), 26 février 2023, consulté le 8 mars 2023  
[9] Ubuntu-fr, [Postfix: agent de transfert de courriel (SMTP)](https://doc.ubuntu-fr.org/postfix), dernière modification le 11 septembre 2022, consulté le 9 mars 2023  
[10] Sefran, [Installer un serveur de courriel avec postfix, procmail et fetchmail](https://doc.ubuntu-fr.org/serveur_mail_avec_postfix_et_fetchmail), dernière modification le 2 mars 2023, consulté le 9 mars 2023 