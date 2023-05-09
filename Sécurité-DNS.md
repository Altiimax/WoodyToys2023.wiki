# 1. Quels sont les biens à protéger? 
* Les informations stockées dans le système DNS   
* Les serveurs de noms
* Les utilisateurs accédant aux ressources en ligne.


# 2. Quelles sont leurs vulnérabilités et les menaces qui en découlent?
* Attaques de déni de service (DOS) : Visant à rendre le service indisponible en submergeant le système de trafic ou de données.

* Attaques de redirection DNS : visant à rediriger le trafic d'un utilisateur vers un site web malveillant en altérant les enregistrements DNS.

* Attaques de cache falsifié : visant à coorompre le cache du serveur DNS en y introduisant de fausses informations.

# 3. Pour chaque menace, quels sont les risques associés ?
* Les risques principaux des menaces sur le DNS sont les suivants : 
1. Perte de disponibilité des ressources en ligne (dans le cas d'une attaque DOs par exemple).
2. Corruption des données (lors d'une attaque de type cache falsifié, les données présentes dans le DNS peuvent être facilement corrompues).
3. Risques liés à la confidentialité des données (principalement dans le cas d'une attaque de redirection DNS, les enregistrements DNS étant altérés, la confidentialité de ces enregistrements est mise en danger).

# 4. Classement des menaces en fonction du risques
On peut aisément distinguer 2 niveau de risques au niveau des attaques DNS : 
* Les menaces de haut niveau (considérées comme telles car elles peuvent entraîner une perte de disponibilités des ressources en ligne, ou une perte de l'accès aux ressources complètement). Sont considérées comme menaces de haut niveau : les attaques de déni de service (DOS) et les attaques de cache falsifié.
* Les menaces de niveau moyen (considérées comme telles car elles impactent la confidentialité et/ou l'intégrité des données). Sont considérées comme menaces de niveau moyen : les attaques de redirection et de réflexion DNS.

# 5. Identifications des contre-mesures
* 
# 6. Mise en place des contre-mesures

# 7. Documentations des risques résiduels

# 8. Maintenance
plan de suivi, monitoring, stratégies de réaction/mitigation