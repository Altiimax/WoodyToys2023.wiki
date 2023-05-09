# 1. Quels sont les biens à protéger? 
* Les données sensibles de l'entreprise stockées sur le VPS, qui comprend la base de données, fichiers, les informations liées aux comptes utilisateurs   
* Les accès aux fichiers de configurations des services et applications tournant sur le VPS.
* Les accès au VPS


# 2. Quelles sont les menaces et risques associés ?
* DDoS :  
  * Menace : une attaque par déni de service (DDoS) peut entraîner une saturation des ressources du VPS et rendre les services indisponibles pour les utilisateurs légitimes.
  * Risques : Les risques associés à une attaque DDoS peuvent inclus la parte d'accès au réseau de l'entreprise

* Brute force :  
  * Menace : Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles. Cette méthode est considéré comme la plus simple.
  * Risques : Cette attauqe peut inclure la compromission de comptes utilisateur et donc la fuite de données

* Usurpation d'identité/Accès non autorisé :  
  * Menace : Les attaquants peuvent tenter de s'approprier des identités d'utilisateurs légitimes en utilisant des techniques telles que le phishing, l'hameçonnage, le détournement de session, ou la vulnérabilité des systèmes d'authentification. 
  * Risques : Le risque associé est l'accès non autorisé aux ressources et la compromission des données confidentielles.

* Panne de l'infrastructure :  
  * Menace : les pannes d'infrastructure peuvent être causées par des erreurs humaines, des défaillances de matériel ou des catastrophes naturelles. Ces pannes peuvent entraîner une interruption de service et une perte de données.
  * Risques : Interrution des services internes et externe liés au réseau de l'entreprise.


# 3. Classement des menaces en fonction du risques  

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
-- | -- | -- | -- | --
DDoS | Faible | Elevé | Moyen | Mise en place d'un pare-feu, CDN
Brute force | Faible | Elevé | Moyen | Mise en place d'une politique de mot de passe forte, MFA
Usurpation d'identité/accès non autorisé | Faible | Elevé | Moyen | Mise en place d'une politique de gestion des accès et authentification forte, surveillance des logs
Panne de l'infrastructure | Moyenne | Elevé | Elevé | Redondance des systèmes critiques, surveillance de l'infrastructure


# 4. Identifications des contre-mesures

# 5. Mise en place des contre-mesures

# 6. Documentations des risques résiduels

# 7. Maintenance
plan de suivi, monitoring, stratégies de réaction/mitigation