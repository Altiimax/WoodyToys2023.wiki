# 1. Identification des fonctionnalités depuis le CdC 

L'entreprise WoodyToys souhaite mettre en place un site web disponible publiquement visant à présenter leur différents produits. Ce site web devant être disponible à l'adresse [www.woodytoys.be](www.woodytoys.be), et sera dans un premier temps un simple prototype de site web statique développé en HTML/CSS/JS.
  
Le client désire également mettre en place un site de vente en ligne destiné à son réseau B2B. Ce site web devra quant à lui être dispoible à l'adresse [b2b.woodtoys.be](b2b.woodtoys.be). Celui-ci sera un site dynamique développé en PHP/MySQL.  

Enfin, Woodytoys veut disposer d'un logiciel de gestion interne (ERP) pour son entreprise uniquement disponible depuis son réseau intranet. Celui-ci sera également dynimique et construit sous PHP/MySQL. 

Le site B2B et l'intranet devront partager la même base de données. 

# 2. Identification des besoins techniques
Pour répondre aux besoins identifiés plus haut, il faudra mettre en place les éléments techniques suivants : 

Concernant le site vitrine 
  - Un serveur web pour l'hébergement avec les languages HTTP/CCS/JS supportés
  - Un certificat SSL pour la sécurisation
  - Un nom de domaine disponible à l'url suivante : [www.woodytoys.be](www.woodytoys.be)

Concernant le site de vente B2B
  - Un serveur web pour l'hébergement avec le language PHP supporté
  - Un certificat SSL pour la sécurisation
  - Un sous-domaine disponible à l'url suivante : [b2b.woodtoys.be](b2b.woodtoys.be)
  - Une base de donnée MySQL avec de l'espace de stockage en suffisance (non-spécifié)

Concernant l'ERP
  - Un serveur web pour l'hébergement avec le language PHP supporté
  - Une base de donnée MySQL avec de l'espace de stockage en suffisance (non-spécifié)
  - Un système d'authentification pour la gestion d'utilisateurs


# 3. Choix d'architecture
## 3.1.  Alternatives possibles
Pour le web : Positionnement et communication serveurs web / DB, utilisation éventuelle de proxy, ...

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
Notez le format de cette bibliographie :  
Chaque source comprend le nom du ou des auteurs (via éventuellement la mention et al. s'ils sont nombreux), l'affiliation, le titre du document, la date de rédaction et la date de consultation.  Chaque source est numérotée, et ce numéro est référencé dans le texte aux endroits dont le texte utilise des informations venant de cette source. 
