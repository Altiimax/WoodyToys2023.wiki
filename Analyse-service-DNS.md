# 1. Identification des fonctionnalités depuis le CdC 
- Résolution DNS pour les employés, non dépendante d'un fournisseur. 
- Résolution des noms internes
- Résolution pour les services publics
- Solution en phase avec les démarches de développement durable

# 2. Identification des besoins techniques
Pour répondre aux besoins identifiés plus haut, il faudra mettre en place les éléments techniques suivants : 

- Un serveur DNS avec le rôle de résolveur.  Un système de cache est souhaitable pour économiser la bande passante. 
- Un nom de domaine public
- Un nom de zone interne
- Un serveur DNS responsable de la zone interne 
- Un serveur DNS responsable de la zone publique     
    - Note importante : la zone publique doit être accessible de l'extérieur (Internet) mais également depuis l'intérieur (employés).  La résolution des noms des services publics pourrait différer dans chacun de ces deux cas.   

Il faut donc : 

1. Choisir un nom de zone
2. Choisir un agencement physique des trois rôles dans le schéma réseau global de l'entreprise (architecture).  
    - Combien de "serveurs" ?  Un seul pour les trois rôles?  Trois, un pour chaque rôle?  Ou une solution intermédiaire?  
    - Quelles sont les possibilités de redondance pour garantir la robustesse du service?  
3. Sélectionner un ou des logiciels pouvant assurer le rôle de serveur récursif et/ou autoritaire
    - Un seul logiciel pour tous les rôles, ou bien différents logiciels, chacun adapté spécifiquement au rôle considéré? 

# 3. Choix d'architecture
## 3.1.  Zones et domaines
L'entreprise possède le nom de domaine woodytoys.be, et souhaite le conserver.  Il n'y a donc pas lieu de remettre ce choix en question. 

Notez ici l'utilisation des numéros [x], qui sont des références à la bibliographie, le numéro identifiant la source de l'information citée juste avant.  

Concernant la zone interne, les bonnes pratiques ne sont pas claires sur le sujet, comme présenté par S. Bortzmeyer dans son blog [1].  On pourrait utiliser un nom de domaine avec un TLD non enregistré, comme par exemple woodytoys.internal ou woodytoys.lab ou bien suivre la suggestion de Bortzmeyer [1] en définissant un sous-domaine interne.  

Nous prendrons donc cette seconde option : internal.woodytoys.be. 

## 3.2. Agencement des serveurs
Nous avons identifié différents rôles à assurer : un résolveur/cache, un rôle SOA pour la zone interne, et un rôle SOA Pour la zone publique.  

- Un seul serveur pour les trois rôles : cette solution permet de simplifier la gestion du service puisque tout est centralisé.  Par contre, au niveau sécurité, placer des informations liées à la zone interne sur un serveur accessible de l'extérieur n'est pas du tout une bonne idée [2].  
- Trois serveurs séparés sont envisageables et permettent de bien isoler chaque rôle, ce qui est intéressant pour la sécurité.  Cela nécessite par contre de maintenir trois configurations séparées.  Au niveau hardware, avec la virtualisation, ce choix n'est par contre pas problématique.  Dans cette solution, on place un serveur SOA responsable de la zone publique en DMZ [3], afin de répondre aux requêtes provenant d'Internet pour les services publics.  Les deux autres rôles (SOA interne et résolveurs) seront placés dans la zone interne sécurisée (Trusted Zone) avec les autres serveurs internes.  Le SOA interne se chargera de répondre aux requêtes concernant soit la zone interne, soit la zone publique, mais en répondant sur base de l'adressage IP interne afin de permettre aux postes internes d'accéder à ces services sans devoir sortir par l'Internet. 
- Une troisième possibilité consiste à regrouper le résolveur et le SOA interne sur le même serveur.  En effet, ces deux services répondent a priori aux mêmes clients, et sont localisés au même endroits. Ils ont donc des contraintes de sécurité identiques.  Ce regroupement permettra de simplifier la configuration.  C'est le choix que nous sélectionnerons ici.  

## 3.3.  Redondance des serveurs DNS
Un serveur autoritaire fournit un service critique, puisque la joignabilité de l'ensemble des services de l'entreprise dépend de lui.  Il est donc important, pour des raisons de robustesse, de fournir de la redondance, surtout pour les zones routables publiquement.  La présence d'au moins deux serveurs par zone est d'ailleurs requises par le RFC1035 [4].  

Au niveau des serveurs SOA, cela est possible par la configuration de serveurs primaires/secondaires [2] : Un serveur principal (maître) connaît la zone, et peut, via un transfert de zone, synchroniser le serveur secondaire (esclave). Idéalement, le serveur secondaire doit se trouver à un autre endroit physique que le serveur primaire, pour éviter les pannes conjointes.  Une bonne pratique est d'héberger le serveur secondaire dans un autre domaine que le domaine de l'entreprise [5]. 

Nous choisissons donc ici de prévoir un serveur SOA secondaire pour la zone publique dans une autre zone.  Cette zone sera celle d'une entreprise partenaire ayant accepté de jouer ce rôle.    

Pour la zone interne, un serveur secondaire pourrait également être intéressant.  On pourrait imaginer de l'héberger sur le SOA publique pour profiter d'un serveur DNS existant dans l'entreprise.  Cependant, comme mentionné plus haut, il est dangereux d'héberger es données DNS privées sur un serveur accessible publiquement [2].  Il faudrait donc déployer un second serveur SOA/résolveur dans la Trusted Zone, ou, encore mieux, dans un subnet séparé afin de maximiser la redondance.  

## 3.4 Schéma d'architecture de la solution
Le schéma réseau du service DNS de l'entreprise WoodyToys, présenté à la figure 1, s'organise autour de trois zones : Une zone DMZ, une zone Trusted (serveurs internes) et une zone "Utilisateurs", reprenant les postes clients. 

Dans la zone DMZ, nous plaçons un SOA primaire contenant les RRs de la zone publique.  Ce SOA servira à fournir la résolution de noms pour les services publics de l'entreprise aux utilisateurs Internet.  Ce SOA primaire sera renforcé par un SOA secondaire placé dans le réseau du partenaire de WoodyToys.  

Dans la zone Trusted, nous plaçons le serveur DNS interne (résolveur/SOA interne).  Il contiendra les RRs des serveurs et machines internes (zone internal.woodytoys.be), ainsi que les RRs "privés" des services publics (woodytoys.be).  Ce serveur n'acceptera de requête que depuis les postes utilisateurs de l'entreprise.  

Des serveurs secondaires ont été également ajoutés à cette architecture (en vert clair), pour apporter de la redondance aux serveurs primaires (vert plus foncé). Le SOA public secondaire est placé dans un autre domaine partenaire, tandis que le serveur DNS (SOA interne/résolveur) secondaire est placé dans un subnet séparé du serveur primaire (on a représenté ici une zone "Backup" générique). 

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