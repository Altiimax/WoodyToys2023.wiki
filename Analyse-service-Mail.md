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

### Comparatif des solutions
|Nom|Rôle|Spécifités|Protocoles|
|---|---|---|---|
|Sendmail|MTA|Ancien leader en serveur de messagerie, Sendmail perd en popularité depuis l'arrivée de nouveaux concurrents plus simples et performants mais surtout plus rapides.|SMTP|
|Postfix|MTA|Il est l'agent de transfert par défaut d'Ubuntu [8]. Basé sur Sendmail, il est pourtant une alternative plus efficace, sécurisée et facile à administrer. Il possède une liste publique anti-spam par défaut mais il est recommandé de déléguer ce service à un processus tiers comme AssassinSpam.|SMTP|
|Exim|MTA|Basé initialement sur Smail 3, il a évolué pour devenir un des plus influents agents de distribution. Il dispose d'une intégration facilité  pour anti-spam et anti-virus. Il a cependant une architecture monolithique et une configuration qui peut s'avérer compliqué.|SMTP|
|QMail|MTA|Il possède une architecture modulaire composée de commandes simples. La plupart de ses qualités sont présentes dans les autres choix listés plus haut exceptés les filtres anti-spam et anti-virus.|SMTP|
|Fetchmail + Procmail|MTA/MDA|Fetchmail est un MTA alors que Procmail est un MDA. Le premier sert à récupérer le courriel tandis que le second se charge de trier grâce à des filtres appelés "recettes" [9]. Procmail est un programme stable mais délaissé depuis 2001 (information trouvée uniquement sur Wikipedia).| SMTP, POP, IMAP, ETRN, ODMR|
|dovecot|MDA|Il s'agit d'un programme très réputé pour sa sécurité. Il dispose de nombreux outils très intéressants comme : l'auto-optimisation des indexs, l'authentification flexible, une réparation autonome et automatique des erreurs survenant ainsi qu'un fichier log. Il est officiellement présenté comme un complément à Exim et Postfix sur sa page internet.| POP3, IMAP|
|Courier-IMAP|MDA|Il s'agit d'une autre combinaison célèbre de Postfix/Exim/QMail. Courier peut installer en tant que paquets indépendants le webmail, le filtre anti-spam ainsi que le serveur IMAP sur d'autres serveurs mail.| IMAP, POP3, SMAP, LDAP, SSL |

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
- Avoir un filtre anti-spam fonctionnel (à l'envoi ET à la réception)
- Pouvoir analyser les emails ainsi que leur dangerosité avec un anti-virus (à l'envoi ET à la réception)

## Bibliographie
[1] DigitalOcean, [why is SMTP blocked?](https://docs.digitalocean.com/support/why-is-smtp-blocked/?utm_medium=email&utm_source=newsletter&utm_campaign=july-2022&mkt_tok=MTEzLURUTi0yNjYAAAGF4DHKrtkTlEglJve1k_baYjTDlZw8nJUPJf2IY8E4MCn-ne_bUNq_ObruYBgdLEJaDGssZrXzTUXLvtV3YJQkKdrkHkXw20JMOckkQBn4vw4), 11 janvier 2021, consulté le 7 mars 2023  
[2] Sijin George, [DigitalOcean SMTP blocked – Here’s how to fix it](https://bobcares.com/blog/digitalocean-smtp-blocked/), 22 décembre 2018, consulté le 7 mars 2023  
[3] Matteo Duò, [How to Choose the Right SMTP Port (Port 25, 587, 465, or 2525)](https://kinsta.com/blog/smtp-port/), 5 octobre 2022, consulté le 7 mars 2023  
[4] Wikipedia, [Sendmail](https://fr.wikipedia.org/w/index.php?title=Sendmail&oldid=189441629), mis à jour le premier janvier 2022, consulté le 7 mars 2023  
[5] Postfix, [Postfix](https://www.postfix.org/), consulté le 7 mars 2023  
[6] qmail, [qmail](https://fr.wikipedia.org/w/index.php?title=Qmail&oldid=201568857), 20 février 2023, consulté le 8 mars 2023  
[7] Fetchmail, [Fetchmail](https://www.fetchmail.info/), 26 février 2023, consulté le 8 mars 2023  
[8] Ubuntu-fr, [Postfix: agent de transfert de courriel (SMTP)](https://doc.ubuntu-fr.org/postfix), dernière modification le 11 septembre 2022, consulté le 9 mars 2023  
[9] Sefran, [Installer un serveur de courriel avec postfix, procmail et fetchmail](https://doc.ubuntu-fr.org/serveur_mail_avec_postfix_et_fetchmail), dernière modification le 2 mars 2023, consulté le 9 mars 2023 