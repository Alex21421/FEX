# FEX : Docker

> **Thème :** Conteneurisation
> **En une phrase :** Docker permet d'empaqueter une application avec tout ce dont elle a besoin (code, librairies, config) dans un **conteneur** qui tourne de la même façon partout.

---

## 1. C'est quoi Docker ?

Docker est un outil qui crée et exécute des **conteneurs** : des environnements isolés et légers dans lesquels tourne une application.

Le problème qu'il résout : *« Ça marche sur ma machine mais pas sur le serveur. »*
Avec Docker, on livre l'application **avec son environnement**, donc elle se comporte pareil en dev, en test et en prod.

---

## 2. Les notions clés

| Notion | Explication simple | Analogie |
|---|---|---|
| **Image** | Modèle en lecture seule qui contient l'application et son environnement. | Une recette / un moule |
| **Conteneur** | Une instance en cours d'exécution d'une image. On peut en lancer plusieurs à partir de la même image. | Le gâteau sorti du moule |
| **Dockerfile** | Fichier texte qui décrit, étape par étape, comment construire une image. | La recette écrite |
| **Registry** | Serveur qui stocke et partage des images (ex : Docker Hub, GitLab Registry, GHCR). | Une bibliothèque d'images |
| **Volume** | Espace de stockage persistant, géré par Docker, qui survit à la suppression du conteneur. | Un disque dur externe |
| **Réseau** | Réseau virtuel qui permet aux conteneurs de communiquer entre eux (par leur nom). | Un switch virtuel |
| **Docker Compose** | Outil qui décrit et lance **plusieurs conteneurs** ensemble via un fichier YAML. | Un chef d'orchestre |

> ⚠️ Un conteneur est **éphémère** : tout ce qui est écrit dedans (hors volume) est perdu quand on le supprime.

---

## 3. Conteneur vs Machine virtuelle

| | Conteneur (Docker) | Machine virtuelle (VM) |
|---|---|---|
| **Ce qu'il embarque** | L'application + ses dépendances | Un OS complet + l'application |
| **Noyau (kernel)** | Partage celui de la machine hôte | A son propre noyau |
| **Taille** | Quelques Mo à quelques centaines de Mo | Plusieurs Go |
| **Démarrage** | En secondes (voire moins) | En minutes |
| **Isolation** | Bonne (processus isolés) | Très forte (matériel virtualisé) |
| **Outil qui gère** | Moteur Docker | Hyperviseur (VMware, VirtualBox, Hyper-V…) |

**À retenir :** une VM virtualise **la machine**, un conteneur virtualise **l'OS**. Le conteneur est plus léger et plus rapide, la VM est plus isolée.

```
   VM                          Conteneurs
┌───────┐ ┌───────┐        ┌──────┐ ┌──────┐ ┌──────┐
│ App A │ │ App B │        │App A │ │App B │ │App C │
│ OS    │ │ OS    │        └──────┘ └──────┘ └──────┘
└───────┘ └───────┘        ┌──────────────────────────┐
┌─────────────────┐        │      Moteur Docker       │
│   Hyperviseur   │        ├──────────────────────────┤
├─────────────────┤        │        OS hôte           │
│   Matériel      │        ├──────────────────────────┤
└─────────────────┘        │        Matériel          │
                           └──────────────────────────┘
```

---

## 4. Les commandes essentielles

### 4.1 Images

```bash
docker pull nginx:latest
```
Télécharge l'image `nginx` depuis le registry (Docker Hub par défaut).
- `nginx` : nom de l'image.
- `:latest` : le **tag**, c'est-à-dire la version. Si on ne met rien, c'est `latest` par défaut.

```bash
docker images
```
Liste les images présentes sur la machine (nom, tag, ID, taille).

```bash
docker build -t monapp:1.0 .
```
Construit une image à partir d'un Dockerfile.
- `-t monapp:1.0` : (*tag*) donne un nom (`monapp`) et une version (`1.0`) à l'image.
- `.` : le **contexte de build**, c'est le dossier envoyé à Docker. Il doit contenir le Dockerfile (ici le dossier courant).
- Option utile : `-f chemin/Dockerfile` pour utiliser un Dockerfile qui ne s'appelle pas `Dockerfile` ou qui est ailleurs.

```bash
docker rmi monapp:1.0
```
(*remove image*) Supprime une image locale. Échoue si un conteneur l'utilise encore.

```bash
docker tag monapp:1.0 monregistry.com/equipe/monapp:1.0
docker push monregistry.com/equipe/monapp:1.0
```
- `docker tag` : crée un deuxième nom pour la même image, ici avec l'adresse du registry devant.
- `docker push` : envoie l'image vers le registry (il faut s'être connecté avant avec `docker login monregistry.com`).

### 4.2 Conteneurs

```bash
docker run -d --name web -p 8080:80 nginx
```
Crée **et** démarre un conteneur à partir de l'image `nginx`.
- `-d` : (*detached*) lance le conteneur en arrière-plan et rend la main au terminal.
- `--name web` : donne le nom `web` au conteneur (sinon Docker invente un nom aléatoire).
- `-p 8080:80` : (*publish*) relie le port **8080 de la machine hôte** au port **80 du conteneur**. On accède donc au site via `http://localhost:8080`. Format : `hôte:conteneur`.

Autres options très courantes de `docker run` :
- `-e VAR=valeur` : (*env*) définit une variable d'environnement dans le conteneur.
- `-v monvolume:/chemin` : (*volume*) monte un volume (ou un dossier de l'hôte) dans le conteneur.
- `--rm` : supprime automatiquement le conteneur quand il s'arrête (pratique pour les tests).
- `-it` : combinaison de `-i` (*interactive*, garde l'entrée clavier ouverte) et `-t` (*tty*, simule un vrai terminal). Sert à avoir un shell interactif.
- `--network monreseau` : branche le conteneur sur un réseau Docker précis.

Exemple : ouvrir un shell Ubuntu jetable
```bash
docker run --rm -it ubuntu bash
```
Lance un conteneur Ubuntu, ouvre `bash` dedans en interactif, et le supprime quand on tape `exit`.

```bash
docker ps
docker ps -a
```
- `docker ps` : liste les conteneurs **en cours d'exécution**.
- `-a` : (*all*) affiche aussi les conteneurs arrêtés.

```bash
docker stop web
docker start web
docker restart web
```
Arrête, redémarre ou relance le conteneur nommé `web` (on peut aussi utiliser son ID).

```bash
docker rm web
docker rm -f web
```
Supprime le conteneur `web`.
- `-f` : (*force*) l'arrête d'abord s'il tourne encore, puis le supprime.

```bash
docker logs -f --tail 100 web
```
Affiche les logs (sortie de l'application) du conteneur.
- `-f` : (*follow*) suit les logs en direct, comme `tail -f`. `Ctrl+C` pour quitter.
- `--tail 100` : n'affiche que les 100 dernières lignes.

```bash
docker exec -it web sh
```
Exécute une commande **dans un conteneur déjà lancé**, ici on ouvre un shell `sh` pour aller voir dedans.
- `-it` : mode interactif avec terminal (voir plus haut).
- `sh` : la commande lancée (on peut mettre `bash` si l'image le contient).

```bash
docker inspect web
```
Affiche toutes les infos détaillées du conteneur en JSON (IP, volumes, variables, état…).

### 4.3 Volumes

```bash
docker volume create donnees
docker volume ls
docker volume rm donnees
```
- `create` : crée un volume nommé `donnees`.
- `ls` : liste les volumes.
- `rm` : supprime le volume (⚠️ les données sont perdues).

Utilisation :
```bash
docker run -d -v donnees:/var/lib/postgresql/data postgres:16
```
- `-v donnees:/var/lib/postgresql/data` : monte le volume `donnees` dans le dossier où PostgreSQL range ses fichiers. Si on supprime le conteneur, la base reste dans le volume.

Variante, monter un dossier de l'hôte (*bind mount*) :
```bash
docker run -d -p 8080:80 -v "$(pwd)/site:/usr/share/nginx/html" nginx
```
- `$(pwd)` : est remplacé par le chemin du dossier courant.
- Le dossier `site` de la machine est visible dans le conteneur : on modifie les fichiers en local, nginx les sert directement.

### 4.4 Réseaux

```bash
docker network create monreseau
docker network ls
docker run -d --name api --network monreseau monapi
docker run -d --name db  --network monreseau postgres:16
```
- `network create` : crée un réseau virtuel `monreseau`.
- `network ls` : liste les réseaux.
- `--network monreseau` : branche le conteneur sur ce réseau.

Sur un même réseau, les conteneurs se joignent **par leur nom** : depuis `api`, la base est accessible à l'adresse `db:5432`.

### 4.5 Ménage

```bash
docker system df
docker system prune
docker system prune -a --volumes
```
- `system df` : montre la place disque utilisée par Docker (images, conteneurs, volumes).
- `system prune` : supprime les conteneurs arrêtés, les réseaux inutilisés et les images « orphelines » (sans nom). Docker demande confirmation.
- `-a` : (*all*) supprime aussi **toutes** les images non utilisées par un conteneur.
- `--volumes` : supprime aussi les volumes non utilisés. ⚠️ À utiliser en connaissance de cause, les données partent avec.

---

## 5. Exemple de Dockerfile

Application Node.js simple :

```dockerfile
# 1. Image de base : Node 20 sur Alpine (Linux très léger)
FROM node:20-alpine

# 2. Dossier de travail dans le conteneur (créé s'il n'existe pas)
WORKDIR /app

# 3. Copier d'abord les fichiers de dépendances (meilleur cache)
COPY package*.json ./

# 4. Installer les dépendances
RUN npm ci --omit=dev

# 5. Copier le reste du code
COPY . .

# 6. Variable d'environnement par défaut
ENV PORT=3000

# 7. Documenter le port écouté par l'application
EXPOSE 3000

# 8. Commande lancée au démarrage du conteneur
CMD ["node", "server.js"]
```

| Instruction | Rôle |
|---|---|
| `FROM` | Image de départ. Toujours la première ligne. |
| `WORKDIR` | Dossier courant pour les instructions suivantes. |
| `COPY` | Copie des fichiers de l'hôte vers l'image. |
| `RUN` | Exécute une commande **pendant la construction** de l'image. |
| `ENV` | Définit une variable d'environnement. |
| `EXPOSE` | Indique le port utilisé (documentation, ne publie rien tout seul : c'est `-p` qui publie). |
| `CMD` | Commande exécutée **au démarrage** du conteneur. |

**Bonnes pratiques :**
- Copier `package.json` avant le code : si seul le code change, Docker réutilise le cache de `npm ci` et le build est beaucoup plus rapide.
- Utiliser des images légères (`alpine`, `slim`) et un tag précis (`node:20-alpine` plutôt que `node:latest`).
- Ajouter un fichier `.dockerignore` (comme un `.gitignore`) pour ne pas copier `node_modules`, `.git`, `.env`…
- Ne jamais mettre de mot de passe ou de secret dans le Dockerfile.

Construire et lancer :
```bash
docker build -t monapp:1.0 .
docker run -d --name monapp -p 3000:3000 monapp:1.0
```

---

## 6. Exemple de Docker Compose

Fichier `compose.yaml` (ou `docker-compose.yml`) : une application web + une base PostgreSQL.

```yaml
services:
  app:
    build: .                     # construit l'image depuis le Dockerfile du dossier
    ports:
      - "3000:3000"              # hôte:conteneur
    environment:
      DATABASE_URL: postgres://admin:secret@db:5432/mabase
    depends_on:
      - db                       # démarre db avant app
    restart: unless-stopped      # redémarre auto sauf si arrêté à la main

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mabase
    volumes:
      - db-data:/var/lib/postgresql/data   # données persistantes

volumes:
  db-data:                       # déclaration du volume nommé
```

Points à noter :
- Compose crée **automatiquement un réseau** commun : `app` joint la base avec le nom d'hôte `db`.
- `depends_on` gère l'ordre de démarrage, pas le fait que la base soit réellement prête.
- En vrai projet, les mots de passe vont dans un fichier `.env`, pas en dur dans le YAML.

Commandes Compose (à lancer dans le dossier du fichier) :

```bash
docker compose up -d --build
```
Crée et démarre tous les services du fichier.
- `-d` : en arrière-plan.
- `--build` : reconstruit les images avant de démarrer (utile après une modif du code ou du Dockerfile).

```bash
docker compose ps
```
Liste les conteneurs du projet Compose et leur état.

```bash
docker compose logs -f app
```
Suit en direct (`-f`) les logs du service `app`. Sans nom de service, affiche les logs de tous.

```bash
docker compose exec db psql -U admin mabase
```
Exécute une commande dans le service `db` : ici on ouvre la console PostgreSQL.
- `-U admin` : option de `psql` (pas de Docker), elle indique l'utilisateur de connexion.

```bash
docker compose down
docker compose down -v
```
- `down` : arrête et supprime les conteneurs et le réseau du projet.
- `-v` : supprime aussi les volumes. ⚠️ La base de données est effacée.

> 💡 `docker compose` (avec un espace) est la version actuelle intégrée à Docker. L'ancienne commande `docker-compose` (avec un tiret) fonctionne pareil mais n'est plus maintenue.

---

## 7. Usages courants

- **Environnement de dev identique pour toute l'équipe** : un `compose.yaml` dans le projet et `docker compose up` suffit pour tout lancer (app, base, cache…).
- **Tester un outil sans l'installer** : `docker run --rm -it python:3.12` pour avoir Python, sans rien installer sur sa machine.
- **Lancer des services d'appui** : base de données, Redis, RabbitMQ… en une commande.
- **CI/CD** : les pipelines (GitLab CI, GitHub Actions) construisent l'image, lancent les tests dedans, puis la poussent vers un registry.
- **Déploiement** : la même image testée est déployée en prod (sur un serveur, Kubernetes, un service cloud…).
- **Microservices** : chaque service dans son conteneur, avec sa propre version de langage et de dépendances.

---

## 8. Aide-mémoire

| Je veux… | Commande |
|---|---|
| Télécharger une image | `docker pull image:tag` |
| Construire une image | `docker build -t nom:tag .` |
| Lancer un conteneur | `docker run -d --name nom -p hôte:conteneur image` |
| Voir les conteneurs | `docker ps -a` |
| Voir les logs | `docker logs -f nom` |
| Entrer dans un conteneur | `docker exec -it nom sh` |
| Arrêter / supprimer | `docker stop nom` / `docker rm nom` |
| Lancer un projet Compose | `docker compose up -d` |
| Arrêter un projet Compose | `docker compose down` |
| Faire le ménage | `docker system prune` |
