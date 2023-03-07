# 1. Identification des fonctionnalités depuis le CdC 

- Résolution DNS complète non dépendante d'un fournisseur
- Gestion de la zone DNS privée (intranet et services internes)
- Gestion de la zone DNS publique 
  => woodytoys.be

# 2. Identification des besoins techniques
- Serveur pouvant tenir le rôle de résolveur
- Serveur pouvant tenir le rôle de SOA
- Location de nom de domaine auprès d'un registar

# 3. Choix d'architecture
- Lister les possibilitées
- Argumenter les avantages inconvénients 
- Documenter le choix effectué
  => 3 serveurs séparés, SOA publique en DMz, SOA privé et résolveur en DMZ
  => Le résolveur et le SOA interner en Trusted Zone ont le même rôle, ils peuvent donc être regroupé sur le même serveur

# 4. Sélection du logiciel serveur DNS 
## 4.1. Identification des critères de sélection
Sur base des besoins identifiés et des choix architecturaux posés, il faut identifier les critères sur lesquels le choix du logiciel serveur va être basé.  

Tout d'abord, nous aurons besoin d'un résolveur.  Il nous faut donc un logiciel capable de répondre à des requêtes récursives.  Pour un SOA, il faut un logiciel pouvant gérer une zone (serveur autoritaire).  Pour des raisons d'uniformité et de facilité de maintenance et de gestion, nous favoriserons un logiciel capable d'assurer les deux rôles. 

Il faut également que le logiciel soit capable de supporter les mécanismes permettant la sécurisation du DNS (DNSSec).  Il doit être maintenu et mis à jour régulièrement afin de maximiser sa robustesse contre les failles.  Enfin, un support d'IPv6 est également indispensable à l'heure actuelle.   

L'infrastructure devant être déployée sur containers, le logiciel devra être compatible avec un système Linux.  

Les performances ne sont pas un point essentiel pour l'entreprise, car le nombre de requêtes attendues ne devrait pas être important vu sa base de clientèle (commerce b2b de taille modeste).  

D'autres critères à prendre en compte sont le coût, mais également les aspects développement durable.  Dans ce cadre, la sobriété est un critère intéressant : pas besoin de choisir une voiture Formule 1 si un vélo répond au besoin.  Le modèle de développement Open Source est également un choix dans la lignée des approches DD, puisqu'il met l'accent sur des stratégies de collaboration.
  
## 4.2. Identification de candidats
Les logiciels DNS sont nombreux [7], mais certains se démarquent sensiblement : 

- Bind, maintenu par l'Internet Systems Consortium, est un des serveur DNS Unix les plus utilisés sur Internet historiquement (65% de part de marché en 2007 [6]).  Note : L'information datant de 2007, sa pertinence est très limitée, mais nous  n'avons pas trouvé d'autres études plus récente sur le sujet.  Bind est Open source. 

- Microsoft DNS, tournant sur Windows Server et capable de supporter de nombreux rôles. Il s'intègre naturellement avec l'Active Directory.  Comme il n'est pas Open Source et ne tourne pas sous Linux, nous ne le retiendrons pas comme candidat.  

- Unbound est un concurrent sérieux de Bind, utilisé à présent comme serveur DNS par défaut dans FreeBSD et NetBSD [7]

- DNSMasq est un serveur DNS léger fournissant également des fonctionnalités DNS. 

- CoreDNS est un serveur DNS à l'origine développé par Google, et recommandé pour utilisation avec Kubernetes [7]. 

- Power DNS est également un serveur DNS permettant de gérer les données avec différents types de backends (par ex. des DB relationnelles).  Il est interfaçable avec des API REST.  La fonctionnalité de récursion est disponible séparément de la gestion de zone. 

## 4.3. Comparatif des logiciels serveurs DNS
Les données de ce tableau sont principalement extraites de la page Wikipedia fournissant un comparatif complet des serveurs DNS [7].  Nous n'avons gardé que les critères pertinents dans le cadre de la demande du client.  

Pour le critère de maintenance, un "Oui" signifie qu'il y a au moins une release récente (dans les 2-3 derniers mois), et que les releases mineures se succèdent à un rythme régulier (tous les quelques mois), avec des bug fixes éventuels entre deux releases.  

Une représentation sous forme de tableau à double entrée est un moyen compact et efficace de présenter une comparaison de solutions sur base de critères. 

  | Rôle résolveur | Rôle SOA | Maintenu? | Sécurité (DNSSec) | Support IPv6 | Open Source
-- | -- | -- | -- | -- | -- | --
Bind | Ok | Ok | Oui | Ok | Ok | Ok
Unbound | Ok | Partiel | Oui | Ok | Ok | Ok
DNSMasq | Non | Partiel | Oui | Ok | Ok | Ok
CoreDNS | Partiel | Ok | Oui | Ok | Ok | Ok
PowerDNS | Séparé | Ok | Oui | Ok | Ok | Ok

Remarque : Idéalement, chaque case du tableau devrait proposer au moins une source pour remonter l'information. Par exemple, pour le critère concernant les releases, un lien vers la liste des versions avec leurs dates de sortie est nécessaire.    

## 4.4. Choix du logiciel répondant au besoin client
Sur base du tableau, on constate que les solutions diffèrent par leur support des deux rôles DNS.  Bind et Power DNS sont en mesure de fournir les deux rôles.  PowerDNS fournit cependant le résolveur dans un logiciel séparé, ce qui ne correspond pas à notre besoin d'uniformisation.  CoreDNS est également intéressant puisqu'il s'intègre bien avec Kubernetes, qui pourrait être envisagé à plus long terme pour la gestion des containers de l'infrastructure, mais il ne fournit que partiellement la fonction de résolveur.  

Nous choisirons donc Bind, pour sa polyvalence et son respect de l'ensemble des critères identifiés.

# 5. Indications pour la configuration
Lors de la configuration des services conformément à la solution choisie, les étapes suivantes devront être implémentées : 

1. Serveur DNS Interne (SOA + résolveur) :    
- Restriction des requêtes aux adresses IP des postes clients de l'entreprise
- Récursion autorisée pour les postes clients
- Définition de la zone interne avec les services internes
- Définition de la zone public avec les services publics, accessibles depuis leurs IP internes
- Définition des zones reverses
2. Serveur DNS public : 
- N'accepte les requêtes que depuis l'extérieur
- Pas de récursion
- Définition de la zone public avec les services publics accessible via l'IP publique de l'entreprise (ou les IPs le cas échéant). 
3. Serveurs secondaires : 
- Configurer le transfert de zone sur les zones primaires, en limitant à l'IP du serveur secondaire
- Configurer les serveurs secondaires avec restrictions des requêtes aux clients autorisés.  

# Bibliographie
Notez le format de cette bibliographie :  
Chaque source comprend le nom du ou des auteurs (via éventuellement la mention et al. s'ils sont nombreux), l'affiliation, le titre du document, la date de rédaction et la date de consultation.  Chaque source est numérotée, et ce numéro est référencé dans le texte aux endroits dont le texte utilise des informations venant de cette source. 

[1] S. Bortzmeyer, [Il n'existe pas de TLD interne standard](https://www.bortzmeyer.org/pas-de-tld-interne.html), 25 octobre 2019, consulté le 1/3/2023

[2] Justin Ellingwood, Digital Ocean, [Tutorial : A Comparison of DNS Server Types : How To Choose the Right DNS Configuration](https://www.digitalocean.com/community/tutorials/a-comparison-of-dns-server-types-how-to-choose-the-right-dns-configuration), 1 juillet 2014, consulté le 1/3/2023

[3] Wikipedia, [DMZ (Computing)](https://en.wikipedia.org/w/index.php?title=DMZ_(computing)&oldid=1135947931), version du 27 janvier 2023, consulté le 1/3/2023

Wikipédia peut tout à fait figurer dans une bibliographie comme synthèse de référence sur un sujet.  Notez dans ce cas qu'il faut soigneusement indiquer la version de la page consultée.  Vous pouvez obtenir une URL "permanente" vers cette version en cliquant sur "History" et en choisissant la dernière version de la page.  Les pages Wikipédia sont également des points d'entrée intéressante pour remonter vers d'autres sources, plus précises.  Consultez donc soigneusement leurs bibliographies. 

[4] Patton et al., IETF, RFC1035/STD13, Domain names : Implementation and specifications, nov. 1987, dernière mise à jour : janv. 2020, consulté le 1/3/2023

Cette source est particulièrement fiable : il s'agit du document IETF standardisant le DNS, donc de la définition officielle du protocole et de l'organisation du DNS.  Ce document étant ancien, on a donc ajouté la date de dernière mise à jour comme indication de sa pertinence actuelle. De manière générale, dès que vous faites mention d'un protocole, la bonne référence à utiliser est le RFC correspondant (dans sa dernière version).   

[5] Patton et al., IETF, [RFC2182/BCP16 : Selection and operation of secondary DNS servers](https://datatracker.ietf.org/doc/rfc2182/), juil. 1997, dernière mise à jour : mars 2016, consulté le 1/3/2023

[6] Sean Michaël Kerner, Internet News, [The Trouble With BIND DNS Servers](https://www.internetnews.com/security/the-trouble-with-bind-dns-servers/), 20 nov. 2007

[7] Wikipedia, [Comparison of DNS server softwares](https://en.wikipedia.org/w/index.php?title=Comparison_of_DNS_server_software&action=history), version du 24 janvier 2023, consulté le 1/3/2023