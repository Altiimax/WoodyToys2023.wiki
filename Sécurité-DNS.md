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
* DNSSEC (Domain Name System Security Extensions) : DNSSEC est une extension de sécurité pour le système de noms de domaine (DNS) qui permet de garantir l'authenticité et l'intégrité des réponses DNS en utilisant des signatures numériques. Cela permet d'empêcher les attaques de type "man-in-the-middle" et garantit que les réponses DNS sont authentiques.
* Protection contre les attaques de déni de service (DoS) : Les attaques de déni de service (DoS) peuvent rendre les ressources en ligne indisponibles en surchargeant le système DNS avec un trafic excessif. Pour se protéger contre ces attaques, des mesures telles que la limitation des connexions par adresse IP ou la mise en place de systèmes de détection et de prévention des intrusions peuvent être utilisées.
* Listes blanches et listes noires : Les listes blanches et les listes noires sont des listes de noms de domaine approuvés ou bloqués. Les listes blanches peuvent être utilisées pour limiter l'accès aux ressources en ligne à des utilisateurs spécifiques, tandis que les listes noires peuvent être utilisées pour bloquer l'accès à des sites malveillants connus.
# 6. Mise en place des contre-mesures
* DNSSEC : 
1. La première partie de l'implémentation du DNSSEC consiste à générer une paire de clés : 
``` dnssec-keygen -a RSASHA256 -b 2048 -n ZONE l2-2.ephec-ti.be ``` 
2. Il faut ensuite signer la zone DNS avec DNSSEC : 
```dnssec-signzone -A -N INCREMENT -o l2-2.ephec-ti.be -t ns.l2-2.ephec-ti.be```
3. Configurer le serveur DNS pour accepter le DNSSEC : Il suffit simplement d'ajouter les enregistrements DNSKEY et DS dans notre zone DNS. DNSKEY contient la clé publique et DS contient une empreinte de la clé publique DNSKEY.
4. Finalement, tester la configuration du DNSSEC avec la ligne de commande suivante : 
```dnssec-verify ns.l2-2.ephec-ti.be/signed```


# 7. Documentations des risques résiduels
* Lorsque les contre-mesures seront mises en places, il est important de tenir compte des risques résiduels afin d'assurer la gestion efficace de la sécurité du sytème DNS. Ces risques peuvent être enregistrés dans un registre par exemple pour pouvoir les traiter ultérieurement.

# 8. Maintenance
* Les principales mesures à prendre pour la maintenance sont la mise à jour continue des différents sytèmes DNS ainsi que du DNSSEC, la surveillance continue du système et de son fonctionnement afin de prévenir ou détecter des attaques quelconques.