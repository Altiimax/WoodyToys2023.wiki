# Mail

Pour utiliser un serveur de mail permettant l'envoi et la réception de messages, nous avons installé postfix et dovecot sur un seul container.

## Description du service dans docker compose
```
  mail:
    dns: 192.168.1.3
    build:
      context: ./Intranet/mail
      dockerfile: Dockerfile
    networks:
      intranet:
        ipv4_address: 192.168.1.4
    container_name: mail
```
