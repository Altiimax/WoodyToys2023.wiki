# Identification des besoins

- Résolution DNS complète non dépendante d'un fournisseur
- Gestion de la zone DNS privée (intranet et services internes)
- Gestion de la zone DNS publique 
  => woodytoys.be

## Techniques
- Serveur pouvant tenir le rôle de résolveur
- Serveur pouvant tenir le rôle de SOA
- Location de nom de domaine auprès d'un registar

## Choix de l'architecture
- Lister les possibilitées
- Argumenter les avantages inconvénients 
- Documenter le choix effectué
  => 3 serveurs séparés, SOA publique en DMz, SOA privé et résolveur en DMZ
  => Le résolveur et le SOA interner en Trusted Zone ont le même rôle, ils peuvent donc être regroupé sur le même serveur

## Choix du logiciel
### Critères de choix (se reférer à Wikipedia)
- Sait faire la résolution et la gestion de zone
- Qualité de la documentation
- Open Source
- IPv6
- Avoir DNSSEC sur le serveur

# Bibliographie