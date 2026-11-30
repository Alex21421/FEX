# FEX : Docker

> **En une phrase :** Docker fait tourner des applications dans des **conteneurs** : des boîtes isolées qui contiennent l'application et tout ce dont elle a besoin. Elle tourne de la même façon sur n'importe quelle machine.

---

## 1. Petite présentation

Le problème que Docker résout : *« Ça marche sur mon PC mais pas sur le serveur. »*
Avec Docker, on livre l'application **avec son environnement**.

```
image  ──docker run──▶  conteneur qui tourne
```

**Vocabulaire**
- **Image** : le modèle (comme un fichier ISO). Elle ne tourne pas, elle sert à créer des conteneurs.
- **Conteneur** : une image lancée, l'application qui tourne.
- **Docker Hub** : le site où on télécharge les images toutes prêtes (nginx, mysql, ubuntu…).

**Conteneur ou VM ?**

| | Conteneur | VM |
|---|---|---|
| Contient | L'application seulement | Un OS complet |
| Démarrage | Quelques secondes | Quelques minutes |
| Taille | Quelques Mo | Plusieurs Go |

Le conteneur utilise le système (le noyau Linux) de la machine hôte, c'est pour ça qu'il est léger.

---

## 2. Installation

Sur Debian / Ubuntu, avec le script officiel :

```bash
curl -fsSL https://get.docker.com | sudo sh
```
Télécharge le script d'installation de Docker et l'exécute en administrateur.
- `curl` : télécharge le contenu d'une adresse web.
- `-fsSL` : `-f` échoue proprement en cas d'erreur, `-s` silencieux, `-S` affiche quand même les erreurs, `-L` suit les redirections.
- `| sudo sh` : envoie le script téléchargé à `sh`, qui l'exécute avec les droits admin (`sudo`).

```bash
sudo usermod -aG docker $USER
```
Ajoute ton utilisateur au groupe `docker`, pour ne plus devoir taper `sudo` devant chaque commande Docker.
- `-aG docker` : `-a` (*append*) ajoute sans retirer tes autres groupes, `-G` indique le groupe.
- `$USER` : ton nom d'utilisateur.
- Il faut **se déconnecter et se reconnecter** pour que ce soit pris en compte.

```bash
sudo systemctl enable --now docker
```
Démarre Docker et le lance automatiquement au démarrage de la machine.
- `enable` : démarrage automatique au boot.
- `--now` : le démarre aussi tout de suite.

```bash
docker version
docker run hello-world
```
- `docker version` : vérifie que Docker est installé et que le service répond.
- `docker run hello-world` : lance un petit conteneur de test qui affiche un message si tout marche.

> 💡 Sur Windows ou Mac : installer **Docker Desktop** depuis docker.com.

---

## 3. Fichier de conf (daemon.json)

**Vocabulaire**
- **Daemon** (`dockerd`) : le service Docker qui tourne en fond et gère les conteneurs.
- **daemon.json** : son fichier de configuration, dans `/etc/docker/daemon.json` (à créer s'il n'existe pas).

Exemple courant :

```json
{
  "data-root": "/data/docker",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "dns": ["8.8.8.8", "1.1.1.1"]
}
```
- `data-root` : où Docker range ses images, conteneurs et volumes (par défaut `/var/lib/docker`). Utile pour les mettre sur un disque plus grand.
- `log-opts` : limite la taille des logs. Ici 3 fichiers de 10 Mo max par conteneur, pour éviter de remplir le disque.
- `dns` : serveurs DNS utilisés par les conteneurs.

```bash
sudo systemctl restart docker
```
Redémarre le service Docker pour appliquer les changements du fichier.
⚠️ Ça arrête les conteneurs en cours. Une erreur de syntaxe dans le JSON empêche Docker de démarrer.

---

## 4. Conteneur

**Vocabulaire**
- **Conteneur** : une application qui tourne à partir d'une image. On peut en lancer plusieurs depuis la même image.
- **Port** : le conteneur est isolé, il faut « ouvrir une porte » entre la machine et le conteneur pour y accéder.
- Un conteneur est **jetable** : si on le supprime, ce qui a été écrit dedans est perdu (sauf dans un volume, voir partie 6).

```bash
docker run -d --name web -p 8080:80 nginx
```
Crée et démarre un conteneur à partir de l'image `nginx`.
- `-d` : (*detached*) en arrière-plan, rend la main au terminal.
- `--name web` : nomme le conteneur `web`.
- `-p 8080:80` : le port **8080 de la machine** renvoie vers le port **80 du conteneur**. Le site est sur `http://localhost:8080`.

Autres options utiles :
- `-e VAR=valeur` : définit une variable d'environnement (ex : un mot de passe de base).
- `--restart unless-stopped` : redémarre le conteneur tout seul (après un reboot par exemple), sauf si on l'a arrêté à la main.
- `--rm` : supprime le conteneur dès qu'il s'arrête (pour un test).

```bash
docker ps
docker ps -a
```
Liste les conteneurs qui tournent.
- `-a` : (*all*) montre aussi les conteneurs arrêtés.

```bash
docker stop web
docker start web
docker restart web
```
Arrête, démarre ou redémarre le conteneur `web`.

```bash
docker rm web
```
Supprime le conteneur `web` (il doit être arrêté).
- `-f` : (*force*) l'arrête et le supprime d'un coup.

```bash
docker logs -f web
```
Affiche ce que l'application écrit (ses logs). Premier réflexe quand ça ne marche pas.
- `-f` : (*follow*) suit les logs en direct. `Ctrl+C` pour quitter.

```bash
docker exec -it web bash
```
Ouvre un terminal **dans** le conteneur qui tourne, pour aller voir dedans. `exit` pour en sortir.
- `-it` : mode interactif avec un vrai terminal.
- `bash` : le programme lancé. Si l'image ne l'a pas, mettre `sh`.

---

## 5. Image

**Vocabulaire**
- **Image** : le modèle qui sert à créer les conteneurs.
- **Tag** : la version de l'image, après les `:` (ex : `nginx:1.27`). Sans tag, c'est `latest` (la dernière).
- **Registry** : le serveur qui stocke les images (Docker Hub par défaut).
- **Dockerfile** : le fichier qui décrit comment fabriquer sa propre image.

```bash
docker pull nginx:1.27
```
Télécharge l'image `nginx` en version `1.27` depuis Docker Hub.

```bash
docker images
```
Liste les images présentes sur la machine (nom, tag, taille).

```bash
docker rmi nginx:1.27
```
(*remove image*) Supprime l'image. Impossible si un conteneur l'utilise encore.

```bash
docker image prune -a
```
Supprime toutes les images qui ne servent à aucun conteneur, pour libérer de la place. Docker demande confirmation.
- `-a` : (*all*) toutes les images inutilisées, pas seulement celles sans nom.

**Créer sa propre image** avec un fichier `Dockerfile` :

```dockerfile
FROM nginx:1.27
COPY site/ /usr/share/nginx/html/
```
- `FROM` : l'image de départ.
- `COPY` : copie le dossier `site` de la machine dans l'image.

```bash
docker build -t monsite:1.0 .
```
Fabrique l'image à partir du Dockerfile.
- `-t monsite:1.0` : (*tag*) nom et version de l'image.
- `.` : le dossier où se trouve le Dockerfile (ici le dossier courant).

---

## 6. Volume

**Vocabulaire**
- **Volume** : un espace de stockage géré par Docker, qui **survit** à la suppression du conteneur. Indispensable pour les bases de données.
- **Bind mount** : on monte directement un dossier de la machine dans le conteneur.

```bash
docker volume create donnees
docker volume ls
docker volume rm donnees
```
- `create` : crée le volume `donnees`.
- `ls` : liste les volumes.
- `rm` : supprime le volume. ⚠️ Les données sont perdues.

```bash
docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -v donnees:/var/lib/mysql mysql:8
```
Lance MySQL en gardant la base dans le volume `donnees`.
- `-e MYSQL_ROOT_PASSWORD=secret` : mot de passe root demandé par l'image MySQL.
- `-v donnees:/var/lib/mysql` : met le volume `donnees` à l'endroit où MySQL range sa base. Format : `volume:chemin_dans_le_conteneur`.

```bash
docker run -d -p 8080:80 -v /home/moi/site:/usr/share/nginx/html nginx
```
Bind mount : le dossier `/home/moi/site` de la machine est visible dans le conteneur. On modifie les fichiers sur la machine, nginx les affiche directement.

---

## 7. Réseau

**Vocabulaire**
- **Réseau Docker** : un réseau virtuel qui relie des conteneurs entre eux.
- Sur un même réseau créé par nous, les conteneurs se joignent **par leur nom** (pas besoin de l'IP).
- Par défaut, un conteneur est sur le réseau `bridge` : il a accès à Internet mais ne peut pas joindre les autres par leur nom.

```bash
docker network create monreseau
docker network ls
```
- `create` : crée le réseau `monreseau`.
- `ls` : liste les réseaux.

```bash
docker run -d --name db  --network monreseau -e MYSQL_ROOT_PASSWORD=secret mysql:8
docker run -d --name app --network monreseau monapp
```
Branche les deux conteneurs sur `monreseau`.
- `--network monreseau` : le réseau à utiliser.
- Depuis `app`, la base est joignable à l'adresse `db:3306`.

```bash
docker network inspect monreseau
```
Affiche le détail du réseau : quels conteneurs sont dessus et leurs adresses IP.

---

## 8. Compose

**Vocabulaire**
- **Docker Compose** : permet de décrire **plusieurs conteneurs** dans un seul fichier et de tout lancer en une commande.
- **compose.yaml** (ou `docker-compose.yml`) : ce fichier.
- **Service** : un conteneur décrit dans le fichier.

Exemple : un site WordPress + sa base.

```yaml
services:
  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: wordpress
    volumes:
      - db-data:/var/lib/mysql
    restart: unless-stopped

  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: secret
    depends_on:
      - db
    restart: unless-stopped

volumes:
  db-data:
```
- `image` : l'image à utiliser.
- `ports`, `environment`, `volumes`, `restart` : les mêmes options que `-p`, `-e`, `-v`, `--restart` de `docker run`.
- `depends_on` : démarre `db` avant `wordpress`.
- Compose crée tout seul un réseau commun : WordPress joint la base avec le nom `db`.
- `volumes:` en bas : déclare le volume `db-data`.

Commandes à lancer **dans le dossier du fichier** :

```bash
docker compose up -d
```
Crée et démarre tous les services.
- `-d` : en arrière-plan.

```bash
docker compose ps
```
Liste les conteneurs du projet et leur état.

```bash
docker compose logs -f
```
Affiche les logs de tous les services en direct. Ajouter un nom pour un seul service (`docker compose logs -f db`).

```bash
docker compose pull
docker compose up -d
```
Met à jour : télécharge les nouvelles versions des images, puis recrée les conteneurs qui ont changé.

```bash
docker compose down
```
Arrête et supprime les conteneurs et le réseau du projet. Les volumes sont gardés.
- `-v` : supprime aussi les volumes. ⚠️ La base est effacée.

---

## 9. Aide-mémoire

| Je veux… | Commande |
|---|---|
| Lancer un conteneur | `docker run -d --name nom -p 8080:80 image` |
| Voir les conteneurs | `docker ps -a` |
| Voir les logs | `docker logs -f nom` |
| Entrer dans un conteneur | `docker exec -it nom bash` |
| Arrêter / supprimer | `docker stop nom` / `docker rm nom` |
| Télécharger une image | `docker pull image:tag` |
| Voir les images | `docker images` |
| Lister les volumes | `docker volume ls` |
| Créer un réseau | `docker network create nom` |
| Lancer un projet Compose | `docker compose up -d` |
| Arrêter un projet Compose | `docker compose down` |
