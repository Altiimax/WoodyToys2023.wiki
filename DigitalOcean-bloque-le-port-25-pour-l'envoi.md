## Logs Postfix
Lorsqu'un mail est envoyé vers un domaine externe:
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/866daf6f-d77b-4776-a66a-1dd619945b3f)  
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/bbd9986a-6c15-455f-a2e6-fd7675583b66)
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/4d408456-a146-4077-b9ad-3dd05aeee515)  
Les messages "cannot assign requested address" et "connection timed out" sont systématiques.  

Par contre la réception de mails externe vers notre domaine fonctionne bien:
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/943297aa-4f3d-408f-9bc1-c5e988ac420f)

Dans la boite de réception:  
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/e1471497-ec26-4197-a05c-9bc06672edf1)

## Pare-feu
Le pare-feu est pourtant activé et les ports suivants autorisés:  
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/e26cc189-706e-479d-a512-815780437ae4)

## Container docker
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/970e5f1b-d2a3-489e-9b34-b1dc03b32a52)
Notre container est ouvert sur les ports nécessaires.

## Différents telnet:
### Le port 25 de gmail pour tester l'accès depuis notre VPS
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/85e9561b-26e8-498b-97d6-7752d250707b)
### Accès au port 25 du VPS en localhost 
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/c5b44a3e-b7ce-457c-8d69-b98d2c7af66a)
### Accès au port 25 du VPS depuis l'extérieur
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/30740bcb-f775-4a9d-896b-587b5325858a)

### Les ports SSL et TLS
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/b6f33e39-c211-4be3-a100-7dbc8c35cd93)
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/bc4bf978-cd88-42d8-abc3-5b78cd74cd29)  
Ils fonctionnent en interne comme en externe, seul le port 25 est problématique.
