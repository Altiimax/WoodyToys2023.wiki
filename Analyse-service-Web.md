# 1. Identification des fonctionnalités depuis le CdC 

L'entreprise WoodyToys souhaite mettre en place un site web disponible publiquement visant à présenter leur différents produits. Ce site web devant être disponible à l'adresse [www.woodytoys.be](www.woodytoys.be), et sera dans un premier temps un simple prototype de site web statique développé en HTML/CSS/JS.
  
Le client désire également mettre en place un site de vente en ligne destiné à son réseau B2B. Ce site web devra quant à lui être dispoible à l'adresse [b2b.woodtoys.be](b2b.woodtoys.be). Celui-ci sera un site dynamique développé en PHP/MySQL.  

Enfin, Woodytoys veut disposer d'un logiciel de gestion interne (ERP) pour son entreprise uniquement disponible depuis son réseau intranet. Celui-ci sera également dynimique et construit sous PHP/MySQL. 

Le site B2B et l'intranet devront partager la même base de données. 

# 2. Identification des besoins techniques
Pour répondre aux besoins identifiés plus haut, il faudra mettre en place les éléments techniques suivants : 

Concernant le site vitrine 
  - Un serveur web pour l'hébergement avec les languages HTTP/CCS/JS supportés
  - Un certificat SSL/TLS pour la sécurisation
  - Un nom de domaine disponible à l'url suivante : [www.woodytoys.be](www.woodytoys.be)

Concernant le site de vente B2B et l'ERP
  - Un serveur web pour l'hébergement avec les languages PHP/MySQL supportés
  - Un certificat SSL/TLS pour la sécurisation
  - Un sous-domaine disponible à l'url suivante : [b2b.woodtoys.be](b2b.woodtoys.be)
  - Un sous-domaine disponible à l'url suivante : [erp.woodtoys.be](erp.woodtoys.be)
  - Un serveur MySQL avec de l'espace de stockage en suffisance (non-spécifié). Peut-être héberger sur le serveur web ou un serveur distinct
  - Utiliser PHP comme langage de programmation


# 3. Choix d'architecture
## 3.1.  Alternatives possibles
Il existe plusieurs solutions concernant l'architecture réseau :  

**Architecture centralisée**  
Les 3 sites et la base de données sont hébegés sur un seul et même serveur. Simple à mettre en place, mais peut causer des problèmes de performances et de disponibilité en cas de fortes demandes.  

**Archtitecture client/serveur**  
Les sites sont hébergés sur un serveur et la base de données sur un autre. Les serveurs communiquent entre eux afin de récupérer les données nécessaires. Approche qui est donc plus évolutive et offrant une meilleure résilience en cas de panne.

**Architecture à haute disponibilité**  
Chaque (site web statique, site B2B, ERP) est hébergé sur un serveur dédié et redondant, ainsi que la base de données. Cette approche offre une haute disponibilité et une tolérance de panne, mais peut être plus coûteuse en raison de la nécessité de serveurs supplémentaires et de la complexité de la configuration.

## 3.2. Justification du choix posé


## 3.3 Schéma d'architecture de la solution


# 4. Choix des solutions logicielles
## 4.1. Identification des critères de sélection
Sur base des besoins identifiés et des choix architecturaux posés, il faut identifier les critères sur lesquels le choix du logiciel serveur va être basé.  

  
## 4.2. Identification des solutions possibles
Les logiciels DNS sont nombreux [7], mais certains se démarquent sensiblement : 


## 4.3. Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
Les données de ce tableau sont principalement extraites de la page Wikipedia fournissant un comparatif complet des serveurs DNS [7].  Nous n'avons gardé que les critères pertinents dans le cadre de la demande du client.  

Pour le critère de maintenance, un "Oui" signifie qu'il y a au moins une release récente (dans les 2-3 derniers mois), et que les releases mineures se succèdent à un rythme régulier (tous les quelques mois), avec des bug fixes éventuels entre deux releases.  


  | Rôle résolveur | Rôle SOA | Maintenu? | Sécurité (DNSSec) | Support IPv6 | Open Source
-- | -- | -- | -- | -- | -- | --
Bind | Ok | Ok | Oui | Ok | Ok | Ok
Unbound | Ok | Partiel | Oui | Ok | Ok | Ok
DNSMasq | Non | Partiel | Oui | Ok | Ok | Ok
CoreDNS | Partiel | Ok | Oui | Ok | Ok | Ok
PowerDNS | Séparé | Ok | Oui | Ok | Ok | Ok

Remarque : Idéalement, chaque case du tableau devrait proposer au moins une source pour remonter l'information. Par exemple, pour le critère concernant les releases, un lien vers la liste des versions avec leurs dates de sortie est nécessaire.    

## 4.4. Présentation du choix et justification de la solution sélectionnée


# 5. Indications pour la configuration
Lors de la configuration des services conformément à la solution choisie, les étapes suivantes devront être implémentées : 



# Bibliographie
https://wikimemoires.net/2019/12/le-systeme-client-serveur-et-types-darchitectures-reseaux/
[1] [Conception et réalisation d’un système d’information de gestion des clients d’un laboratoire provincial de la sante publique](https://wikimemoires.net/tag/conception-et-realisation-dun-systeme-dinformation-de-gestion-des-clients-dun-laboratoire-provincial-de-la-sante-publique/)](https://wikimemoires.net/2019/12/le-systeme-client-serveur-et-types-darchitectures-reseaux/), 21 dec. 2019