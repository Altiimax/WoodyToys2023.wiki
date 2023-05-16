# 1. Quels sont les biens à protéger? 
* Les données sensibles de l'entreprise stockées sur le VPS, qui comprend la base de données, fichiers, les informations liées aux comptes utilisateurs   
* Les accès aux fichiers de configurations des services et applications tournant sur le VPS.
* Les accès au VPS


# 2. Quelles sont les menaces et risques associés ?
* DDoS :  
  * Menace : une attaque par déni de service (DDoS) peut entraîner une saturation des ressources du VPS et rendre les services indisponibles pour les utilisateurs légitimes.
  * Risques : Les risques associés à une attaque DDoS peuvent inclure la parte d'accès au réseau de l'entreprise

* Brute force :  
  * Menace : Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles. Cette méthode est considéré comme la plus simple.
  * Risques : Cette attaque peut inclure la compromission de comptes utilisateur et donc la fuite de données

* Usurpation d'identité/Accès non autorisé :  
  * Menace : Les attaquants peuvent tenter de s'approprier des identités d'utilisateurs légitimes en utilisant des techniques telles que le phishing, l'hameçonnage, le détournement de session, ou la vulnérabilité des systèmes d'authentification. 
  * Risques : Le risque associé est l'accès non autorisé aux ressources et la compromission des données confidentielles.

* Panne de l'infrastructure :  
  * Menace : les pannes d'infrastructure peuvent être causées par des erreurs humaines, des défaillances de matériel ou des catastrophes naturelles. Ces pannes peuvent entraîner une interruption des services et une perte de données.
  * Risques : Interrution des services internes et externe liés au réseau de l'entreprise.


# 3. Classement des menaces en fonction du risques  

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure 
-- | -- | -- | -- | -- | 
Usurpation d'identité/accès non autorisé | Faible | Elevé | Moyen | Mise en place d'une politique de gestion des accès et authentification forte, surveillance des logs 
DDoS | Moyen | Elevé | Elevé | Mise en place d'un pare-feu 
Brute force | Moyen | Elevé | Elevé | Mise en place d'une politique de mot de passe forte, MFA, Blacklister les ip non autorisé 
Panne de l'infrastructure | Moyenne | Elevé | Elevé | Redondance des systèmes critiques, surveillance de l'infrastructure 


# 4. Identifications des contre-mesures
* DDoS :
  * Utilisation d'un pare-feu pour bloquer les adresses IP malveillantes.
  * Utilisation d'un système de détection et de prévention d'intrusion (IDS/IPS) pour détecter et bloquer les attaques DDoS.

* Brute force :
  * Utilisation de mots de passe forts et de complexité élevée.
  * Utilisation d'un système de blocage de compte après un nombre de tentatives de connexion échouées.
  * Utilisation d'un système d'authentification à deux facteurs.

* Usurpation d'identité/accès non autorisé :
  * Utilisation d'un système d'authentification à deux facteurs.
  * Gestion des accès et des privilèges : octroyer des privilèges uniquement à des personnes ayant besoin d'y accéder.
  * Utilisation de certificats SSL/TLS pour sécuriser les communications.

* Panne de l'infrastructure :
  * Utilisation d'un système de redondance et de sauvegarde des données.
  * Utilisation d'un système de clustering pour répartir la charge entre plusieurs serveurs.
  * Utilisation de monitoring pour détecter les pannes rapidement.

# 5. Mise en place des contre-mesures

1. Comptes et connexion
  - [ ] Désactivation de l'authentification par root
  - [ ] Rendre uniquement accessible le vps par clé ssh
  - [ ] Donner aux comptes utilisateurs les droits minimum à leur fonction dans l'entreprise
  - [ ] Exiger des mot de passes robustes pour une connexion à un poste client

2. Fail2Ban
  - [ ] Modifier les fichiers de configuration de Fail2ban pour ajouter les règles personnalisées en fonction des services et des protocoles utilisés.

3. UFW
  - [ ] Configurer les règles de pare-feu pour bloquer ou autoriser le trafic réseau en fonction des ports et protocoles utilisés.

## Validation

 - [ ] Tester si la connexion au vps en root est bien inactive
 - [ ] Tester si la connexion au vps par mot de passe échoue bien 
 - [ ] Vérifier si un user possède les droits établis : `ls -ld /home/nom_utilisateur`
 - [ ] Tester une création de compte user avec un mot de passe faible : cela doit échouer
 - [ ] Vérifier si la configuration Fail2ban a été modifié avec des règles personnalisées
 - [ ] Vérifier les ports fermés et ouverts sur le vps : `ufw status`

# 6. Documentations des risques résiduels

* Vulnérabilité des comptes utilisateurs : Due à une non mise en place d'une politique d'authentification à deux facteurs
* Manque de redondance dans notre réseau : Pas d'infrastructure redondante mise en place (Docker Swarm)
* Manque de ressources quant à la surveillance du réseau : Pas de services externes concernant la protection contre les DDoS, la gestion des identités et des accès (IAM) ou de la gestion des vulnérabilités.

# 7. Maintenance
* Effectuer régulièrement des MAJ sur les services qui sont implémentés sur le vps
* Surveiller les journaux d'activités serveur pour identifier des comportements anormaux
* Mettre en place des sauvegardes régulières pour éviter des pertes de données.

# Bibliographie

CrowdStrike. (s. d.). Cloud Security Risks, Threats, and Challenges. https://www.crowdstrike.fr/cybersecurity-101/cloud-security/cloud-security-risks-threats-challenges/

Ubuntu Community Help Wiki. (s. d.). UFW - Community Help Wiki. https://help.ubuntu.com/community/UFW

Fail2Ban Community Wiki. (s. d.). Fail2ban - Community Help Wiki. https://www.fail2ban.org/wiki/index.php/Fail2Ban

DigitalOcean. (s. d.). 5 Common Server Setups For Your Web Application | DigitalOcean. https://www.digitalocean.com/community/tutorials/5-common-server-setups-for-your-web-application

Amazon Web Services. (s. d.). AWS Identity and Access Management (IAM) Best Practices. https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege

Cloudflare. (s. d.). What is a DDoS Attack? | Cloudflare. https://www.cloudflare.com/fr-fr/learning/ddos/what-is-a-ddos-attack/

OWASP. (s. d.). A10: Insufficient Logging & Monitoring | OWASP. https://owasp.org/www-project-top-ten/2017/A10_2017-Insufficient_Logging%2526Monitoring

Amazon Web Services. (s. d.). Disaster Recovery on AWS. https://aws.amazon.com/fr/disaster-recovery/

OWASP. (s. d.). Brute Force Attack | OWASP. https://owasp.org/www-community/attacks/Brute_force_attack

OWASP. (s. d.). OWASP Top Ten Project | OWASP. https://owasp.org/www-project-top-ten/

Microsoft. (s. d.). What is multifactor authentication? https://support.microsoft.com/en-us/topic/what-is-multifactor-authentication-e5e39437-121c-be60-d123-eda06bddf661

DigitalOcean. (s. d.). DDoS Protection at Digital Ocean Datacenter | DigitalOcean. https://www.digitalocean.com/community/questions/ddos-protection-at-digital-ocean-datacenter?answer=27112