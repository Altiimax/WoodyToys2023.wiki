## Logs Postfix
Lorsqu'un mail est envoyé vers un domaine externe:
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/866daf6f-d77b-4776-a66a-1dd619945b3f)  
Le port 25 est inaccessible depuis notre VPS.  
Par contre la réception de mails externe vers notre domaine fonctionne bien:
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/943297aa-4f3d-408f-9bc1-c5e988ac420f)

## Pare-feu
Le pare-feu est pourtant activé et les ports suivants autorisés:  
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/e26cc189-706e-479d-a512-815780437ae4)

## Différents telnet:
### Le port 25 de gmail pour tester l'accès
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/85e9561b-26e8-498b-97d6-7752d250707b)
### Depuis le VPS
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/c5b44a3e-b7ce-457c-8d69-b98d2c7af66a)
### Depuis l'extérieur
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/30740bcb-f775-4a9d-896b-587b5325858a)

### Les ports SSL et TLS
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/b6f33e39-c211-4be3-a100-7dbc8c35cd93)
![image](https://github.com/Altiimax/WoodyToys2023/assets/64019350/bc4bf978-cd88-42d8-abc3-5b78cd74cd29)  
Ils fonctionnent en interne comme en externe, seul le port 25 est problématique.
