# 1. Quels sont les biens à protéger? 
* Les données sensibles de l'entreprise stockées sur le VPS, qui comprend la base de données, fichiers, les informations liées aux comptes utilisateurs   
* Les accès aux fichiers de configurations des services et applications tournant sur le VPS.
* Les accès à distance au VPS (ssh)


# 2. Quelles sont leurs vulnérabilités et les menaces qui en découlent?
* Vulnérabilités liées à l'administration système :  
Un accès non sécurisé au VPS et aux données sensibles peut entraîner des fuites d'informations, des interruptions de service, des pertes de données, etc.

* Vulnérabilités liées aux services implémentés :  
Des failles dans les services (web, mail, db) peuvent permettre à des attaquants d'accéder à des données sensibles, d'injecter des codes malveillants, de provoquer des dénis de service, etc.

* Vulnérabilités liées au réseau :  
Un réseau mal configuré peut permettre à des attaquants d'intercepter des données, d'effectuer des attaques de type Man-In-The-Middle (MITM), d'usurper des identités, etc.

# 3. Pour chaque menace, quels sont les risques associés ?
Vulnérabilités liées à l'administration système :

* Fuites d'informations : compromission des informations sensibles stockées sur le VPS (mots de passe, clés d'API, etc.) en raison d'un accès non sécurisé.
* Interruptions de service : perte de disponibilité du VPS et des services qu'il héberge en raison d'une mauvaise gestion de l'administration système. Peut aussi résulter d'une panne du côté de notre hébergeur [DigitalOcean](https://www.digitalocean.com/products/droplets)
* Pertes de données : perte de données stockées sur le VPS (fichiers de configuration, données utilisateur, etc.) en raison d'une mauvaise gestion de l'administration système.

# 4. Classement des menaces en fonction du risques

# 5. Identifications des contre-mesures

# 6. Mise en place des contre-mesures

# 7. Documentations des risques résiduels

# 8. Maintenance
plan de suivi, monitoring, stratégies de réaction/mitigation