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


## 3.2. Agencement des serveurs


## 3.3.  Redondance des serveurs DNS


## 3.4 Schéma d'architecture de la solution


# 4. Sélection du logiciel serveur DNS 
## 4.1. Identification des critères de sélection
Sur base des besoins identifiés et des choix architecturaux posés, il faut identifier les critères sur lesquels le choix du logiciel serveur va être basé.  

  
## 4.2. Identification de candidats
Les logiciels DNS sont nombreux [7], mais certains se démarquent sensiblement : 


## 4.3. Comparatif des logiciels serveurs DNS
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

## 4.4. Choix du logiciel répondant au besoin client


# 5. Indications pour la configuration
Lors de la configuration des services conformément à la solution choisie, les étapes suivantes devront être implémentées : 



# Bibliographie
Notez le format de cette bibliographie :  
Chaque source comprend le nom du ou des auteurs (via éventuellement la mention et al. s'ils sont nombreux), l'affiliation, le titre du document, la date de rédaction et la date de consultation.  Chaque source est numérotée, et ce numéro est référencé dans le texte aux endroits dont le texte utilise des informations venant de cette source. 
