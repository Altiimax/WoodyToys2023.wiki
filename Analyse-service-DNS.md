# 1. Identification des fonctionnalités depuis le CdC
- Résolution DNS pour les employés, indépendante du fournisseur.
- Résolution des noms internes.
- Résolution pour les services publics.
- Alignement avec les pratiques de développement durable.

# 2. Identification des besoins techniques
Pour répondre aux besoins identifiés, il est nécessaire de mettre en place les éléments techniques suivants :

- Un serveur DNS avec rôle de résolveur. Un cache serait bénéfique pour économiser la bande passante.
- Un nom de domaine public.
- Un nom de zone interne.
- Un serveur DNS responsable de la zone interne.
- Un serveur DNS responsable de la zone publique.
    - Note importante : La zone publique doit être accessible depuis l'Internet et l'intérieur de l'entreprise. La résolution des noms des services publics pourrait varier selon les cas.

Il est donc nécessaire de :

1. Choisir un nom de zone.
2. Sélectionner une architecture pour les trois rôles dans le réseau de l'entreprise.
3. Choisir des logiciels adaptés pour les rôles.

# 3. Choix d'architecture
## 3.1. Zones et domaines
L'entreprise utilise le nom de domaine woodytoys.be et souhaite le garder. Pas de question sur ce choix. Pour la zone interne, choisir le sous-domaine internal.woodytoys.be.

## 3.2. Agencement des serveurs
Trois rôles identifiés : résolveur/cache, SOA interne, SOA public.
- Un seul serveur pour les trois rôles : centralisé mais problèmes de sécurité.
- Trois serveurs séparés : sécurisé mais configuration complexe.
- Regrouper résolveur et SOA interne : simplification, choix retenu.

## 3.3. Redondance des serveurs DNS
Redondance nécessaire pour les serveurs SOA, au moins deux par zone. Serveur secondaire dans une autre zone (partenaire) pour la zone publique. Possibilité de serveur secondaire dans la Trusted Zone pour la zone interne.

## 3.4. Schéma d'architecture de la solution
Schéma en trois zones : DMZ, Trusted (internes), Utilisateurs (clients). SOA primaire pour la zone publique dans DMZ, renforcé par SOA secondaire dans le réseau partenaire. SOA interne dans la zone Trusted. Serveurs secondaires ajoutés.

# 4. Sélection du logiciel serveur DNS
## 4.1. Critères de sélection
Besoin d'un résolveur et d'un logiciel gérant une zone (SOA). Support de DNSSec, mise à jour régulière, IPv6, Linux, performances non essentielles. Coût et durabilité pris en compte.

## 4.2. Candidats potentiels
Plusieurs logiciels DNS, Bind, Microsoft DNS, Unbound, DNSMasq, CoreDNS, PowerDNS.

## 4.3. Comparatif des logiciels serveurs DNS
Tableau comparatif basé sur rôles, maintenance, sécurité, IPv6, open source.

## 4.4. Choix du logiciel
Bind choisi pour sa polyvalence et respect des critères.

# 5. Indications pour la configuration
Étapes de configuration :
1. Serveur DNS interne : restrictions, récursion, zones interne et publique.
2. Serveur DNS public : restrictions, pas de récursion, zone publique.
3. Serveurs secondaires : transfert de zone, restrictions.

# Bibliographie
[1] S. Bortzmeyer, [Il n'existe pas de TLD interne standard](https://www.bortzmeyer.org/pas-de-tld-interne.html), 25 octobre 2019.

[2] Justin Ellingwood, Digital Ocean, [Tutorial : A Comparison of DNS Server Types](https://www.digitalocean.com/community/tutorials/a-comparison-of-dns-server-types-how-to-choose-the-right-dns-configuration), 1 juillet 2014.

[3] Wikipedia, [DMZ (Computing)](https://en.wikipedia.org/wiki/DMZ_(computing)), version du 27 janvier 2023.

[4] Patton et al., IETF, RFC1035/STD13, Domain names : Implementation and specifications, nov. 1987, dernière mise à jour : janv. 2020.

[5] Patton et al., IETF, [RFC2182/BCP16 : Selection and operation of secondary DNS servers](https://datatracker.ietf.org/doc/rfc2182/), juil. 1997, dernière mise à jour : mars 2016.

[6] Sean Michaël Kerner, Internet News, [The Trouble With BIND DNS Servers](https://www.internetnews.com/security/the-trouble-with-bind-dns-servers/), 20 nov. 2007.

[7] Wikipedia, [Comparison of DNS server softwares](https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software), version du 24 janvier 2023.
