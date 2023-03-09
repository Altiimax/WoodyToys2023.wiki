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
- Avoir un courrielleur web pour consulter depuis une page internet partout dans le monde

## Sélection des logiciels
### Critères de sélection
Nous aurons besoin de logiciels permettant de configurer nos Mail Transport Agent (MTA) pour l'envoi et Mail Delivery Agent (MDA) pour la réception.  
Un serveur web sera également nécessaire afin de profiter du courrielleur web.    
De plus, une couche sécurité supplémentaire viendra vérifier les spams et autres virus possibles.
### Identification des candidats
MTA:
- Sendmail (devenu Proofpoint) est un des MTA les plus anciens et possède beaucoup de limitations par rapport aux concurrents actuel. [4]
- Postfix, il a été conçu comme alternative plus rapide, plus sécurisé et moins complexe que Sendmail par Wietse Venema (IBM research). [5]
- Exim, MTA gratuit développé par l'Université de Cambridge pour des systèmes d'exploitation basés sur Unix.
- QMail a la même utilité que Sendmail ou Postfix mais il possède une architecture modulaire, comportant un ensemble de commandes simples, selon la règle du KISS (keep it simple and stupid). [6]

MDA:
- Postfix
- Procmail
- Dovecot

courriel web:

Sécurité:
### Comparatif des solutions
**Mail Transport Agent**
|Nom|Rôle|Spécifités|Protocoles|
|---|----|----------|----------:|
|Postfix|MTA| |587|

### Choix de la solution

## Bibliographie
[1] DigitalOcean, [why is SMTP blocked?](https://docs.digitalocean.com/support/why-is-smtp-blocked/?utm_medium=email&utm_source=newsletter&utm_campaign=july-2022&mkt_tok=MTEzLURUTi0yNjYAAAGF4DHKrtkTlEglJve1k_baYjTDlZw8nJUPJf2IY8E4MCn-ne_bUNq_ObruYBgdLEJaDGssZrXzTUXLvtV3YJQkKdrkHkXw20JMOckkQBn4vw4), 11 janvier 2021, consulté le 7 mars 2023  
[2] Sijin George, [DigitalOcean SMTP blocked – Here’s how to fix it](https://bobcares.com/blog/digitalocean-smtp-blocked/), 22 décembre 2018, consulté le 7 mars 2023  
[3] Matteo Duò, [How to Choose the Right SMTP Port (Port 25, 587, 465, or 2525)](https://kinsta.com/blog/smtp-port/), 5 octobre 2022, consulté le 7 mars 2023  
[4] Wikipedia, [Sendmail](https://fr.wikipedia.org/w/index.php?title=Sendmail&oldid=189441629), mis à jour le premier janvier 2022, consulté le 7 mars 2023  
[5] [Postfix](https://www.postfix.org/), consulté le 7 mars 2023  
[6] qmail, [qmail](https://fr.wikipedia.org/w/index.php?title=Qmail&oldid=201568857), 20 février 2023, consulté le 8 mars 2023