# 1. Quels sont les biens à protéger? 
* Les données personnelles des utilisateurs (nom, adresse mail, mot de passe)
* L'intégrité des données des emails. Ils ne doivent pas être altérés pendant l'envoie ou le stockage.
* Disponibilité du service de messagerie de manière fiable en interne et externe à l'entreprise


# 2. Quelles sont les menaces et risques associés ?
Références [1][2]

## La confidentialité :  
* Les menaces
  * Divulgation des informations confidentielles pendant le parcours du message
  * Espionnage des communications
  * Vol des informations confidentielles
* Les risques
  * Fuites d'informations sensibles qui pourraient causer des dommages à l'entreprise


## L'intégrité :  
* Les menaces 
  * Modification ou altération des messages lors de la transmission ou du stockage
  * Usurpation d'identité (spoofing) à l'envoi ou durant le transit
  * Intrusion dans les fichiers de configuration des serveurs
* Les risques

## La disponibilité :  
* Les menaces
  * Compromission des serveurs, qui peuvent être utilisés comme Open Relay pour envoyer du spam et se faire blacklister.
  * Attaques par déni de services (DoS) ciblant l'agent MTA, accessible publiquement. Ces attaques peuvent provoquer une surcharge du serveur et le rendre indisponible.

* Les risques
  * Indisponibilité du service mail pour les utilisateurs.

# 3. Classement des menaces en fonction du risques  

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
-- | -- | -- | -- | --
Intrusion dans les fichiers de configuration des serveurs | Moyenne | Élevé | Élevé | Politiques de sécurité renforcées
Modification ou altération des messages lors de la transmission ou du stockage | Faible | Élevé | Moyen | Chiffrement des données
Usurpation d'identité (spoofing) à l'envoi ou durant le transit | Faible | Élevé | Moyen | Authentification forte
Divulgation des informations confidentielles pendant le parcours du message | Moyenne | Très élevé | Élevé | Chiffrement des données
Espionnage des communications | Faible | Très élevé | Élevé | Chiffrement des données
Vol des informations confidentielles | Faible | Très élevé | Élevé | Contrôles d'accès et de surveillance
Compromission des serveurs, qui peuvent être utilisés comme Open Relay pour envoyer du spam et se faire blacklister | Faible | Élevé | Moyen | Configuration appropriée du serveur de messagerie
Attaques par déni de services (DoS) ciblant l'agent MTA, accessible publiquement. Ces attaques peuvent provoquer une surcharge du serveur et le rendre indisponible | Faible | Très élevé | Élevé | Politiques de sécurité renforcées




# 4. Identifications des contre-mesures

## Confidentialité :
* Utilisation d'un MSA (Mail Submission Agent) pour chiffrer les messages avant l'envoi. Cela peut être réalisé à l'aide de la méthode S/MIME (Secure/Multipurpose Internet Mail Extensions) ou PGP (Pretty Good Privacy).
* Chiffrage des volumes de données échangées à l'aide d'outils tels que VeraCrypt ou BitLocker.
* Utilisation du protocole TLS (Transport Layer Security) pour chiffrer les communications entre les différents serveurs de messagerie.
* Utilisation de SPF (Sender Policy Framework) et de DKIM (DomainKeys Identified Mail) pour vérifier l'authenticité des messages et éviter le spoofing.
* Filtrage des messages et des pièces jointes par des filtres anti-spam pour éviter la divulgation accidentelle d'informations sensibles.

## Intégrité :
* Utilisation de certificats SSL/TLS pour sécuriser les connexions avec les différents serveurs de messagerie.
* Utilisation de signatures numériques pour garantir l'intégrité des messages et éviter la modification des données lors de la transmission.
* Mise en place de contrôles d'accès pour empêcher l'intrusion dans les fichiers de configuration des serveurs.

## Disponibilité :
* Mise en place de filtres anti-spam pour réduire la quantité de courrier indésirable et éviter les attaques de DoS par surcharge des serveurs.
* Surveillance régulière des performances des serveurs de messagerie pour détecter les éventuelles attaques par déni de service et prendre les mesures nécessaires pour rétablir le service.

# 5. Mise en place des contre-mesures



# 6. Documentations des risques résiduels


# 7. Maintenance


# Bibliographie
[1] Virginie Van Den Schrieck, [Synthèse et références pour la théorie](https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=77107 
 
[2] Araz Guidanian, [Top 11 Email Security Risks in 2021](https://dev.to/araz_guidanian)https://dev.to/araz_guidanian/top-11-email-security-risks-in-2021-2opd