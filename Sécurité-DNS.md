# 1. Éléments nécessitant protection
* Données stockées dans le système DNS
* Serveurs de noms
* Utilisateurs accédant aux ressources en ligne.

# 2. Vulnérabilités et menaces associées
* Attaques de déni de service (DOS) : Ces attaques visent à rendre le service indisponible en submergeant le système de trafic ou de données.
* Attaques de redirection DNS : Elles ont pour but de rediriger le trafic des utilisateurs vers des sites web malveillants en altérant les enregistrements DNS.
* Attaques de falsification de cache : L'objectif est de corrompre le cache du serveur DNS en y introduisant de fausses informations.

# 3. Risques liés à chaque menace
* Les principales conséquences des menaces sur le DNS incluent :
   1. Perte de disponibilité des ressources en ligne (dans le cas d'une attaque DOS, par exemple).
   2. Corruption des données (lors d'une attaque de falsification de cache, les données du DNS peuvent être altérées facilement).
   3. Risques pour la confidentialité des données (surtout dans les attaques de redirection DNS, où les enregistrements DNS altérés mettent en péril la confidentialité de ces enregistrements).

# 4. Classification des menaces par niveau de risque
Deux niveaux de risque peuvent être distingués pour les attaques DNS :
* Menaces de haut niveau (pouvant causer la perte de disponibilité des ressources en ligne ou l'accès total à ces ressources) : attaques DOS et attaques de falsification de cache.
* Menaces de niveau moyen (impactant la confidentialité et/ou l'intégrité des données) : attaques de redirection et de réflexion DNS.

# 5. Mesures de protection identifiées
* DNSSEC (Extensions de sécurité du système de noms de domaine) : DNSSEC est une extension de sécurité pour le DNS qui assure l'authenticité et l'intégrité des réponses DNS grâce à des signatures numériques, prévenant ainsi les attaques de type « l'homme du milieu ».
* Mises à jour régulières :
On doit s'assurer que nos serveurs DNS sont toujours à jour avec les dernières versions de logiciels et de correctifs de sécurité. Les vulnérabilités connues sont souvent corrigées dans les mises à jour.
* Protection contre les attaques DOS : Des mesures comme la limitation des connexions par adresse IP ou l'utilisation de systèmes de détection et de prévention des intrusions permettent de se protéger contre ces attaques.
* Listes blanches et listes noires : Ces listes permettent de restreindre l'accès aux ressources en ligne à des utilisateurs approuvés et de bloquer l'accès aux sites malveillants connus.

# 6. Mise en œuvre des mesures de protection
* DNSSEC :
   1. Générer une paire de clés : ```dnssec-keygen -a RSASHA256 -b 2048 -n ZONE l2-2.ephec-ti.be```
   2. Signer la zone DNS avec DNSSEC : ```dnssec-signzone -A -N INCREMENT -o l2-2.ephec-ti.be -t ns.l2-2.ephec-ti.be```
   3. Configurer le serveur DNS pour le DNSSEC : Ajouter les enregistrements DNSKEY et DS à la zone DNS, contenant la clé publique et son empreinte.
   4. Tester la configuration de DNSSEC : ```dnssec-verify ns.l2-2.ephec-ti.be/signed```

# 7. Documentation des risques résiduels
* Après la mise en place des mesures de protection, il est crucial de prendre en compte les risques résiduels pour une gestion efficace de la sécurité du système DNS. Ces risques peuvent être enregistrés dans un registre pour un traitement ultérieur.

# 8. Maintenance
* La maintenance implique la mise à jour régulière des systèmes DNS et du DNSSEC, ainsi que la surveillance continue du système pour prévenir ou détecter toute attaque potentielle.