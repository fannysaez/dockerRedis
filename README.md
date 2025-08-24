# Guide Complet : Utiliser Redis avec Docker

![Docker](https://img.shields.io/badge/docker-ready-blue?logo=docker)
![Redis](https://img.shields.io/badge/redis-7.x-red?logo=redis)
![License](https://img.shields.io/badge/license-MIT-green)

## Table des matières

1. [Introduction](#introduction)
2. [Prérequis](#prérequis)
3. [Vocabulaire Redis & Docker](#vocabulaire-redis--docker)
4. [Installation de Docker](#installation-de-docker)
5. [Lancer Redis avec Docker](#lancer-redis-avec-docker)
6. [Utilisation de Docker Compose](#utilisation-de-docker-compose)
7. [Persistance des données](#persistance-des-données)
8. [Commandes utiles Redis](#commandes-utiles-redis)
9. [Sécurité & Configuration](#sécurité--configuration)
10. [Ressources complémentaires](#ressources-complémentaires)

---

## Introduction

Ce guide explique comment installer, configurer et utiliser Redis via Docker, de l'installation à l'utilisation avancée. Redis est une base de données NoSQL en mémoire, idéale pour le cache, la gestion de sessions et la messagerie.

## Prérequis

- Système d'exploitation : Windows, macOS ou Linux
- Docker installé ([Guide officiel](https://docs.docker.com/get-docker/))
- Accès à un terminal/console

## Vocabulaire Redis & Docker

- **Redis** : Base de données clé-valeur en mémoire, très rapide.
- **Docker** : Plateforme de conteneurisation pour exécuter des applications dans des environnements isolés.
- **Conteneur** : Instance d'une image Docker en cours d'exécution.
- **Image** : Modèle d'application ou de service (ici, Redis) prêt à être lancé.
- **Volume** : Espace de stockage persistant pour les données d'un conteneur.
- **Port** : Point d'accès réseau pour communiquer avec le service (par défaut, Redis utilise le port 6379).

## Installation de Docker

1. Rendez-vous sur [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/)
2. Téléchargez et installez Docker Desktop selon votre OS
3. Vérifiez l'installation :
   ```bash
   docker --version
   ```

## Lancer Redis avec Docker

Lancez un serveur Redis en une commande :

```bash
docker run --name my-redis -p 6379:6379 -d redis
```

- `--name my-redis` : nom du conteneur
- `-p 6379:6379` : expose le port 6379
- `-d redis` : lance l'image officielle Redis en mode détaché

Pour accéder au shell Redis :

```bash
docker exec -it my-redis redis-cli
```

## Utilisation de Docker Compose

Créez un fichier `docker-compose.yml` :

```yaml
version: "3.8"
services:
  redis:
    image: redis:7
    container_name: my-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
volumes:
  redis-data:
```

Lancez avec :

```bash
docker-compose up -d
```

## Persistance des données

Le volume `redis-data` permet de conserver les données même si le conteneur est supprimé. Les données sont stockées sur votre disque local.

## Commandes utiles Redis

- `SET clé valeur` : stocke une valeur
- `GET clé` : récupère une valeur
- `DEL clé` : supprime une clé
- `KEYS *` : liste toutes les clés
- `FLUSHALL` : supprime toutes les données

## Sécurité & Configuration

- Pour protéger Redis, modifiez le fichier de configuration (`redis.conf`) ou ajoutez un mot de passe :
  ```yaml
  command: ["redis-server", "--requirepass", "votre_mot_de_passe"]
  ```
- Limitez l'accès au port 6379 à votre réseau local
- Consultez la [documentation officielle](https://redis.io/docs/management/security/)

## Ressources complémentaires

- [Documentation Redis](https://redis.io/docs/)
- [Docker Hub Redis](https://hub.docker.com/_/redis)
- [Docker Compose](https://docs.docker.com/compose/)

---

N'hésitez pas à adapter ce guide selon vos besoins ou à consulter la documentation officielle pour des cas d'usage avancés.
# dockerRedis
