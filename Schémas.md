# 1. Schéma Entreprise
![Schéma Admin Réseaux II - Entreprise](https://github.com/Altiimax/WoodyToys2023/assets/49154360/bcf15eee-2005-43c7-8a5f-e3619758e743)
## Commentaires : 
Le réseau présenté ci-dessus est séquencé en sous-réseaux de masque /24 à partir du pool de base étant 192.168.0.0. Le séquençage est le suivant : 
- VLAN EMPLOYES : 192.168.0.0 /24
- TRUSTED ZONE : 192.168.2.0 /24
- DMZ : 192.168.1.0 /24
- DMZ 2 : 192.168.3.0 /24

Les 2 zones DMZ étant accessible depuis l'extérieur via internet, elles sont sensibles à des potentielles attaques informatiques. C'est pour cela que nous allons disposer les services publics dans celles-ci (web, mail et SOA). 
Le nom de domaine pour les services publics est : "l2-2.ephec-ti.be"

Pour ce qui est des services internes (donc le soa, résolveur, mail et erp internes), ils seront placés dans la trusted zone car considérés comme "dignes de confiance". 
Le nom de domaine pour la partie services internes est le suivant : "woodytoys.lab".

La base de données sera placée dans une DMZ 2 qui ne contiendra rien d'autre, car elle contient des données sensibles, confidentielles et qui ne doivent être accessibles que par les services y faisant référence (dans notre cas : l'erp interne et le web public.

Dernièrement, pour la partie VLAN EMPLOYES, elle regroupera les sous-réseaux crées pour les différents employés et utilisateurs du réseau interne ainsi qu'externes de l'entreprise.

# 2. Schéma Prototype
![Schéma Admin Réseaux II - Prototype](https://github.com/Altiimax/WoodyToys2023/assets/49154360/c36ec445-6cf2-4f79-8871-e47faede0218)

Pour ce qui est de l'utilisation de Docker dans le cadre du développement de l'entreprise, on part sur le principe qu'une seule machine peut faire tourner tous les services internes et publics a parti d'un seul docker compose regroupant les différents containers crées à cet effet. 

Le Docker compose est sous-divisé en 3 réseaux, comme montré ci-dessus : 
- la DMZ
- la trusted zone
- la database

Les services externes composant la DMZ seront configurés de sorte à ouvrir les ports car ils devront être accessibles depuis l'extérieur. L'inverse sera d'application pour les services internes de la trusted zone car ses services ne doivent être accessibles que depuis l'interne. 
La database sera, comme dans le schéma réseau plus haut, complètement isolée pour garantir un accès sécurisé aux données sensibles. 