# FEX : Docker

> **En une phrase :** Docker fait tourner des applications dans des **conteneurs** : des boîtes isolées qui contiennent l'application et tout ce dont elle a besoin. Elle tourne de la même façon sur n'importe quelle machine.

---

## 1. Petite présentation

Le problème que Docker résout : *« Ça marche sur mon PC mais pas sur le serveur. »*
Avec Docker, on livre l'application **avec son environnement**.

```
Dockerfile  ──docker build──▶  image  ──docker run──▶  conteneur qui tourne
                                 ▲
             Docker Hub  ──docker pull──┘
```

**Vocabulaire**
- **Image** : le modèle (comme un fichier ISO). Elle ne tourne pas, elle sert à créer des conteneurs.
- **Conteneur** : une image lancée, l'application qui tourne.
- **Docker Hub** : le site où on télécharge les images toutes prêtes (nginx, mysql, ubuntu…).
- **Client** (`docker`) : la commande qu'on tape. Elle envoie les ordres au **daemon**.
- **Daemon** (`dockerd`) : le service qui fait le vrai travail (lancer, arrêter, télécharger…).

**Conteneur ou VM ?**

| | Conteneur | VM |
|---|---|---|
| Contient | L'application seulement | Un OS complet |
| Démarrage | Quelques secondes | Quelques minutes |
| Taille | Quelques Mo | Plusieurs Go |
| Isolation | Bonne | Très forte |

Le conteneur utilise le système (le noyau Linux) de la machine hôte, c'est pour ça qu'il est léger.

**Exemples d'usage pour un technicien**
- Monter vite un service : un serveur web, une base de données, un outil (Uptime Kuma, Portainer, GLPI…).
- Tester un logiciel sans l'installer sur la machine.
- Avoir plusieurs versions d'un même logiciel côte à côte (MySQL 5.7 et MySQL 8).

---

## 2. Installation

Sur Debian / Ubuntu (marche aussi sur Rocky, CentOS, Fedora), avec le script officiel :

```bash
curl -fsSL https://get.docker.com | sudo sh
```
Télécharge le script d'installation de Docker et l'exécute en administrateur. Il installe aussi Docker Compose.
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

> ⚠️ Être dans le groupe `docker` revient à être administrateur de la machine. À ne donner qu'aux personnes de confiance.

```bash
sudo systemctl enable --now docker
```
Démarre Docker et le lance automatiquement au démarrage de la machine.
- `enable` : démarrage automatique au boot.
- `--now` : le démarre aussi tout de suite.

**Vérifier que tout marche**

```bash
docker version
docker compose version
docker run hello-world
```
- `docker version` : affiche la version du client et du daemon. Si la partie *Server* manque, le service n'est pas démarré ou tu n'as pas les droits.
- `docker compose version` : vérifie que Compose est installé.
- `docker run hello-world` : lance un petit conteneur de test qui affiche un message si tout marche.

```bash
docker info
```
Affiche l'état général : nombre de conteneurs et d'images, dossier de stockage, configuration du daemon. Pratique pour vérifier un réglage.

```bash
sudo systemctl status docker
sudo journalctl -u docker -n 50
```
Si Docker ne démarre pas :
- `systemctl status docker` : dit si le service tourne et affiche les dernières lignes d'erreur.
- `journalctl -u docker` : affiche les logs du service Docker. `-u` (*unit*) choisit le service, `-n 50` les 50 dernières lignes.

> 💡 Sur Windows ou Mac : installer **Docker Desktop** depuis docker.com.

---

## 3. Fichier de conf (daemon.json)

**Vocabulaire**
- **Daemon** (`dockerd`) : le service Docker qui tourne en fond et gère les conteneurs.
- **daemon.json** : son fichier de configuration, dans `/etc/docker/daemon.json` (à créer s'il n'existe pas).
- **Registry** : un serveur qui stocke des images (Docker Hub, ou un registry interne à l'entreprise).

Exemple courant :

```json
{
  "data-root": "/data/docker",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "dns": ["192.168.1.1", "1.1.1.1"],
  "live-restore": true,
  "default-address-pools": [
    { "base": "10.200.0.0/16", "size": 24 }
  ],
  "insecure-registries": ["registry.local:5000"]
}
```
- `data-root` : où Docker range ses images, conteneurs et volumes (par défaut `/var/lib/docker`). Utile pour les mettre sur un disque plus grand.
- `log-opts` : limite la taille des logs. Ici 3 fichiers de 10 Mo max par conteneur, pour éviter de remplir le disque.
- `dns` : serveurs DNS utilisés par les conteneurs (utile si les conteneurs n'arrivent pas à résoudre les noms internes).
- `live-restore` : les conteneurs **continuent de tourner** quand on redémarre le service Docker.
- `default-address-pools` : plage d'adresses IP utilisée par les réseaux Docker. À changer si Docker prend des adresses (`172.17.x.x`, `172.18.x.x`…) qui entrent en conflit avec le réseau de l'entreprise. Ici chaque réseau aura un `/24` pris dans `10.200.0.0/16`.
- `insecure-registries` : autorise un registry interne en HTTP (sans certificat).

```bash
sudo systemctl restart docker
```
Redémarre le service Docker pour appliquer les changements du fichier.
⚠️ Sans `live-restore`, ça arrête les conteneurs en cours. Une erreur de syntaxe dans le JSON empêche Docker de démarrer.

```bash
python3 -m json.tool /etc/docker/daemon.json
```
Vérifie que le JSON est valide **avant** de redémarrer. S'il est correct, le fichier s'affiche bien mis en forme. Sinon, la ligne de l'erreur est indiquée.
- `-m json.tool` : utilise l'outil JSON intégré à Python.

```bash
docker info | grep -i "root dir"
```
Vérifie qu'un réglage est bien appliqué (ici le dossier de stockage).
- `grep -i` : cherche le texte sans tenir compte des majuscules.

**Cas pratique : serveur derrière un proxy**

Docker ne lit pas les variables proxy du shell pour télécharger les images. On les donne au service :

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo nano /etc/systemd/system/docker.service.d/proxy.conf
```
- `mkdir -p` : crée le dossier (et ses parents) s'il n'existe pas.

Contenu du fichier :
```ini
[Service]
Environment="HTTP_PROXY=http://proxy.entreprise.local:3128"
Environment="HTTPS_PROXY=http://proxy.entreprise.local:3128"
Environment="NO_PROXY=localhost,127.0.0.1,.entreprise.local"
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```
- `daemon-reload` : fait relire à systemd ses fichiers de configuration.
- `restart docker` : redémarre Docker avec le proxy.

---

## 4. Conteneur

**Vocabulaire**
- **Conteneur** : une application qui tourne à partir d'une image. On peut en lancer plusieurs depuis la même image.
- **Port** : le conteneur est isolé, il faut « ouvrir une porte » entre la machine et le conteneur pour y accéder.
- **Variable d'environnement** : un réglage passé au conteneur au lancement (mot de passe, nom de base…). Chaque image documente les siennes sur Docker Hub.
- Un conteneur est **jetable** : si on le supprime, ce qui a été écrit dedans est perdu (sauf dans un volume, voir partie 6).

### Lancer un conteneur

```bash
docker run -d --name web -p 8080:80 nginx
```
Crée et démarre un conteneur à partir de l'image `nginx`.
- `-d` : (*detached*) en arrière-plan, rend la main au terminal.
- `--name web` : nomme le conteneur `web`.
- `-p 8080:80` : le port **8080 de la machine** renvoie vers le port **80 du conteneur**. Le site est sur `http://IP_DU_SERVEUR:8080`.

Options utiles de `docker run` :

| Option | Rôle | Exemple |
|---|---|---|
| `-e VAR=valeur` | Variable d'environnement | `-e TZ=Europe/Paris` |
| `--restart unless-stopped` | Redémarre tout seul (après un reboot, un crash), sauf si arrêté à la main | |
| `--rm` | Supprime le conteneur dès qu'il s'arrête (pour un test) | |
| `-v volume:/chemin` | Monte un volume (voir partie 6) | `-v donnees:/var/lib/mysql` |
| `--network nom` | Choisit le réseau (voir partie 7) | `--network monreseau` |
| `--memory 512m` | Limite la RAM | |
| `--cpus 1.5` | Limite le processeur (ici 1,5 cœur) | |
| `-p 127.0.0.1:8080:80` | Port accessible **seulement depuis la machine** elle-même | |

**Exemples concrets**

```bash
docker run --rm -it ubuntu:24.04 bash
```
Ouvre un shell Ubuntu jetable pour tester une commande. Tout disparaît quand on tape `exit`.
- `-it` : mode interactif avec un vrai terminal (`-i` garde le clavier branché, `-t` crée un terminal).
- `bash` : la commande lancée dans le conteneur à la place de celle prévue par l'image.

```bash
docker run -d --name mariadb --restart unless-stopped \
  -e MARIADB_ROOT_PASSWORD=MotDePasse \
  -e MARIADB_DATABASE=appli \
  -e TZ=Europe/Paris \
  -p 3306:3306 \
  -v mariadb-data:/var/lib/mysql \
  mariadb:11
```
Monte un serveur MariaDB prêt à l'emploi, avec une base `appli` déjà créée et des données conservées dans le volume `mariadb-data`.
- `\` en fin de ligne : continue la commande sur la ligne suivante (plus lisible).
- `MARIADB_ROOT_PASSWORD`, `MARIADB_DATABASE` : variables prévues par l'image MariaDB.

```bash
docker run -d --name portainer --restart unless-stopped \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer-data:/data \
  portainer/portainer-ce
```
Lance **Portainer**, une interface web pour gérer Docker à la souris (`https://IP_DU_SERVEUR:9443`).
- `-v /var/run/docker.sock:...` : donne à Portainer l'accès au daemon Docker pour qu'il puisse piloter les conteneurs.

### Gérer les conteneurs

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
Arrête, démarre ou redémarre le conteneur `web`. On peut en mettre plusieurs : `docker stop web db`.

```bash
docker rm web
```
Supprime le conteneur `web` (il doit être arrêté).
- `-f` : (*force*) l'arrête et le supprime d'un coup.

```bash
docker update --restart unless-stopped web
```
Change un réglage d'un conteneur déjà créé, sans le recréer (ici la politique de redémarrage).

```bash
docker container prune
```
Supprime **tous** les conteneurs arrêtés. Docker demande confirmation.

### Dépanner un conteneur

```bash
docker logs -f --tail 100 web
```
Affiche ce que l'application écrit (ses logs). **Premier réflexe** quand ça ne marche pas.
- `-f` : (*follow*) suit les logs en direct. `Ctrl+C` pour quitter.
- `--tail 100` : seulement les 100 dernières lignes.
- `--since 10m` : seulement les 10 dernières minutes (marche aussi avec `1h`, `2d`…).

```bash
docker exec -it web bash
```
Ouvre un terminal **dans** le conteneur qui tourne, pour aller voir dedans. `exit` pour en sortir.
- `-it` : mode interactif avec un vrai terminal.
- `bash` : le programme lancé. Si l'image ne l'a pas, mettre `sh`.

```bash
docker exec web cat /etc/nginx/nginx.conf
docker exec mariadb mariadb -uroot -pMotDePasse -e "SHOW DATABASES;"
```
Lance une seule commande dans le conteneur et affiche le résultat, sans ouvrir de terminal.
- 2e exemple : liste les bases MariaDB. `-uroot` utilisateur, `-p` mot de passe (collé, sans espace), `-e` requête à exécuter. Ces options sont celles du client `mariadb`, pas de Docker.

```bash
docker cp web:/etc/nginx/nginx.conf ./nginx.conf
docker cp ./index.html web:/usr/share/nginx/html/
```
Copie un fichier **du conteneur vers la machine**, ou **de la machine vers le conteneur**. Format : `conteneur:chemin`.

```bash
docker stats
docker stats --no-stream
```
Affiche la consommation CPU, RAM, réseau et disque de chaque conteneur, en direct.
- `--no-stream` : affiche une seule fois et rend la main.

```bash
docker inspect web
docker inspect -f '{{.State.Status}} {{.RestartCount}}' web
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
```
`inspect` affiche toute la configuration du conteneur en JSON (ports, volumes, variables, IP…).
- `-f` : (*format*) n'affiche qu'une info précise. Ici l'état et le nombre de redémarrages, puis l'adresse IP.

```bash
docker top web
docker port web
```
- `top` : liste les processus qui tournent dans le conteneur.
- `port` : montre quels ports de la machine sont reliés au conteneur.

**Un conteneur redémarre en boucle ou s'arrête tout de suite ?**
1. `docker ps -a` : regarder la colonne *STATUS* (`Exited (1)`, `Restarting`…).
2. `docker logs web` : lire l'erreur (mot de passe manquant, port déjà pris, fichier de conf faux…).
3. `docker inspect -f '{{.State.ExitCode}}' web` : le code de sortie. `137` = tué par manque de mémoire ou par `docker kill`.

---

## 5. Image

**Vocabulaire**
- **Image** : le modèle qui sert à créer les conteneurs.
- **Tag** : la version de l'image, après les `:` (ex : `nginx:1.27`). Sans tag, c'est `latest` (la dernière).
- **Registry** : le serveur qui stocke les images (Docker Hub par défaut).
- **Dockerfile** : le fichier qui décrit comment fabriquer sa propre image.
- **Couche** (*layer*) : chaque ligne du Dockerfile ajoute une couche à l'image. Docker garde les couches en cache pour aller plus vite.

> 💡 En production, toujours préciser un tag (`nginx:1.27`) plutôt que `latest`, pour savoir exactement quelle version tourne.

### Gérer les images

```bash
docker pull nginx:1.27
```
Télécharge l'image `nginx` en version `1.27` depuis Docker Hub.

```bash
docker search grafana
```
Cherche une image sur Docker Hub. Préférer les images marquées **OFFICIAL** ou d'un éditeur connu.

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

### Créer sa propre image

Exemple : un site web statique avec nginx.

```
monsite/
├── Dockerfile
├── .dockerignore
└── site/
    └── index.html
```

`Dockerfile` :
```dockerfile
FROM nginx:1.27
LABEL maintainer="equipe-it@entreprise.local"
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
COPY site/ /usr/share/nginx/html/
EXPOSE 80
HEALTHCHECK CMD curl -f http://localhost/ || exit 1
```

| Instruction | Rôle |
|---|---|
| `FROM` | L'image de départ. Toujours en premier. |
| `LABEL` | Ajoute une info (auteur, version…). |
| `RUN` | Lance une commande **pendant la fabrication** de l'image (ici installer `curl`). |
| `COPY` | Copie des fichiers de la machine dans l'image. |
| `WORKDIR` | Change le dossier courant dans l'image (comme un `cd`). |
| `ENV` | Définit une variable d'environnement par défaut. |
| `EXPOSE` | Indique le port utilisé (pour info, c'est `-p` qui l'ouvre vraiment). |
| `HEALTHCHECK` | Commande qui vérifie que l'application répond. `docker ps` affiche alors `healthy` ou `unhealthy`. |
| `CMD` | Commande lancée **au démarrage** du conteneur. |

`.dockerignore` (comme un `.gitignore`) : ce qu'il ne faut pas copier dans l'image.
```
.git
*.log
.env
```

```bash
docker build -t monsite:1.0 .
```
Fabrique l'image à partir du Dockerfile.
- `-t monsite:1.0` : (*tag*) nom et version de l'image.
- `.` : le dossier où se trouve le Dockerfile (ici le dossier courant).
- `--no-cache` : refait tout sans utiliser le cache (si une mise à jour n'est pas prise en compte).

```bash
docker run -d --name monsite -p 8080:80 monsite:1.0
```
Lance un conteneur avec ta nouvelle image.

```bash
docker history monsite:1.0
```
Affiche les couches de l'image et la taille de chacune. Utile pour voir ce qui la rend lourde.

### Partager une image

```bash
docker login registry.entreprise.local
docker tag monsite:1.0 registry.entreprise.local/it/monsite:1.0
docker push registry.entreprise.local/it/monsite:1.0
```
Envoie l'image sur un registry pour l'utiliser sur d'autres serveurs.
- `login` : se connecter au registry (demande identifiant et mot de passe). Sans adresse, c'est Docker Hub.
- `tag` : donne à l'image un deuxième nom qui commence par l'adresse du registry.
- `push` : envoie l'image.

**Cas pratique : serveur sans accès Internet**

```bash
docker save -o nginx.tar nginx:1.27
```
Sur une machine qui a Internet : enregistre l'image dans un fichier.
- `-o nginx.tar` : (*output*) le fichier créé.

```bash
docker load -i nginx.tar
```
Sur le serveur isolé (après avoir copié le fichier avec `scp` ou une clé USB) : importe l'image.
- `-i nginx.tar` : (*input*) le fichier à lire.

### Faire de la place

```bash
docker system df
docker system prune
```
- `system df` : montre la place prise par les images, conteneurs, volumes et le cache.
- `system prune` : supprime les conteneurs arrêtés, les réseaux inutilisés, les images sans nom et le cache. Les volumes sont gardés.
- `-a` : supprime aussi toutes les images non utilisées.

---

## 6. Volume

**Vocabulaire**
- **Volume** : un espace de stockage géré par Docker, qui **survit** à la suppression du conteneur. Indispensable pour les bases de données.
- **Bind mount** : on monte directement un dossier de la machine dans le conteneur.

| | Volume | Bind mount |
|---|---|---|
| Où sont les fichiers | Rangés par Docker (`/var/lib/docker/volumes/`) | Dans le dossier que tu choisis |
| Écriture dans `-v` | `nom:/chemin` | `/chemin/machine:/chemin` |
| Pour quoi | Données d'application (bases…) | Fichiers de conf, site web à modifier à la main |

### Gérer les volumes

```bash
docker volume create donnees
docker volume ls
docker volume rm donnees
```
- `create` : crée le volume `donnees`. Pas obligatoire : `docker run -v donnees:...` le crée tout seul.
- `ls` : liste les volumes.
- `rm` : supprime le volume. ⚠️ Les données sont perdues.

```bash
docker volume inspect donnees
```
Affiche les infos du volume, dont **Mountpoint** : le dossier réel sur la machine.

```bash
docker volume prune
```
Supprime les volumes qui ne sont utilisés par aucun conteneur. ⚠️ Vérifier avant avec `docker volume ls`.

### Utiliser un volume

```bash
docker run -d --name db -e MYSQL_ROOT_PASSWORD=secret -v donnees:/var/lib/mysql mysql:8
```
Lance MySQL en gardant la base dans le volume `donnees`.
- `-e MYSQL_ROOT_PASSWORD=secret` : mot de passe root demandé par l'image MySQL.
- `-v donnees:/var/lib/mysql` : met le volume `donnees` à l'endroit où MySQL range sa base. Format : `volume:chemin_dans_le_conteneur`.

On peut supprimer et recréer le conteneur (pour changer de version par exemple) : la base est toujours là.

```bash
docker run -d -p 8080:80 -v /home/moi/site:/usr/share/nginx/html:ro nginx
```
Bind mount : le dossier `/home/moi/site` de la machine est visible dans le conteneur. On modifie les fichiers sur la machine, nginx les affiche directement.
- `:ro` : (*read only*) le conteneur peut lire mais pas modifier les fichiers. Plus sûr.

```bash
docker run -d --name web -p 8080:80 \
  -v /srv/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro \
  nginx
```
On peut aussi monter **un seul fichier**, ici pour remplacer la conf nginx par la sienne.

### Sauvegarder et restaurer un volume

```bash
docker run --rm -v donnees:/data -v $(pwd):/backup alpine \
  tar czf /backup/donnees.tar.gz -C /data .
```
Sauvegarde le volume `donnees` dans le fichier `donnees.tar.gz` du dossier courant.
- `--rm` : le conteneur `alpine` (Linux très léger) est supprimé à la fin.
- `-v donnees:/data` : monte le volume à sauvegarder dans `/data`.
- `-v $(pwd):/backup` : monte le dossier courant de la machine dans `/backup`.
- `tar czf` : crée (`c`) une archive compressée (`z`) dans le fichier (`f`) indiqué.
- `-C /data .` : se place dans `/data` et prend tout son contenu.

```bash
docker run --rm -v donnees:/data -v $(pwd):/backup alpine \
  tar xzf /backup/donnees.tar.gz -C /data
```
Restaure l'archive dans le volume `donnees`.
- `tar xzf` : extrait (`x`) l'archive compressée.

> 💡 Pour une base de données, arrêter le conteneur avant la sauvegarde (`docker stop db`), ou faire un dump (`mysqldump`) pour avoir des données cohérentes.

---

## 7. Réseau

**Vocabulaire**
- **Réseau Docker** : un réseau virtuel qui relie des conteneurs entre eux.
- Sur un même réseau créé par nous, les conteneurs se joignent **par leur nom** (pas besoin de l'IP, qui peut changer).
- **Publier un port** (`-p`) : rendre un conteneur accessible depuis l'extérieur. Entre conteneurs du même réseau, pas besoin de `-p`.

Les types de réseau :

| Type | Ce que ça fait | Quand l'utiliser |
|---|---|---|
| `bridge` (par défaut) | Réseau privé interne. Accès Internet OK. | Cas normal |
| Bridge créé par nous | Pareil, **plus** les conteneurs se joignent par leur nom | Plusieurs conteneurs qui se parlent |
| `host` | Le conteneur utilise directement le réseau de la machine. `-p` ne sert plus. | Besoin de performances, beaucoup de ports |
| `none` | Aucun réseau | Conteneur isolé |

### Gérer les réseaux

```bash
docker network create monreseau
docker network ls
docker network rm monreseau
```
- `create` : crée le réseau `monreseau` (de type bridge).
- `ls` : liste les réseaux.
- `rm` : supprime le réseau (aucun conteneur ne doit être dessus).

```bash
docker network create --subnet 10.50.0.0/24 monreseau
```
Crée un réseau avec une plage d'adresses choisie (pour éviter un conflit avec le réseau de l'entreprise).
- `--subnet` : la plage d'adresses IP du réseau.

```bash
docker network inspect monreseau
```
Affiche le détail du réseau : sa plage d'adresses, quels conteneurs sont dessus et leurs IP.

### Relier des conteneurs

```bash
docker run -d --name db  --network monreseau -e MYSQL_ROOT_PASSWORD=secret mysql:8
docker run -d --name app --network monreseau -e DB_HOST=db -p 8080:80 monapp
```
Branche les deux conteneurs sur `monreseau`.
- `--network monreseau` : le réseau à utiliser.
- Depuis `app`, la base est joignable à l'adresse `db:3306`.
- Seul `app` publie un port : la base n'est **pas** accessible depuis l'extérieur, c'est plus sûr.

```bash
docker network connect monreseau web
docker network disconnect monreseau web
```
Branche ou débranche un conteneur **déjà lancé** sur un réseau. Un conteneur peut être sur plusieurs réseaux.

```bash
docker exec app ping -c 2 db
```
Teste que `app` arrive à joindre `db`. `-c 2` envoie 2 paquets. (Si `ping` n'existe pas dans l'image : `docker exec app getent hosts db` vérifie au moins que le nom est résolu.)

```bash
docker run -d --name web --network host nginx
```
Mode `host` : nginx écoute directement sur le port 80 de la machine. Pas de `-p`. (Linux uniquement.)

**Le site n'est pas accessible de l'extérieur ?**
1. `docker ps` : la colonne *PORTS* doit afficher `0.0.0.0:8080->80/tcp`. Sinon le `-p` a été oublié.
2. `curl http://localhost:8080` sur le serveur : si ça répond, le problème est le pare-feu ou le réseau.
3. Vérifier le pare-feu de la machine et que le port n'est pas déjà pris (`ss -tlnp | grep 8080`).

---

## 8. Compose

**Vocabulaire**
- **Docker Compose** : permet de décrire **plusieurs conteneurs** dans un seul fichier et de tout lancer en une commande.
- **compose.yaml** (ou `docker-compose.yml`) : ce fichier.
- **Service** : un conteneur décrit dans le fichier.
- **Projet** : l'ensemble des services d'un fichier. Son nom est par défaut celui du dossier.
- **.env** : fichier à côté du `compose.yaml` qui contient les variables (mots de passe…). Compose le lit tout seul.

> 💡 `docker compose` (avec un espace) est la version actuelle. L'ancienne commande `docker-compose` (avec un tiret) fait la même chose mais n'est plus maintenue.

### Exemple 1 : WordPress + sa base

Organisation :
```
wordpress/
├── compose.yaml
└── .env
```

`.env` :
```ini
DB_PASSWORD=MotDePasseSolide
DB_ROOT_PASSWORD=AutreMotDePasse
```

`compose.yaml` :
```yaml
services:
  db:
    image: mariadb:11
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wp
      MARIADB_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      retries: 5
    restart: unless-stopped

  wordpress:
    image: wordpress:6
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp-data:/var/www/html
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

volumes:
  db-data:
  wp-data:
```
- `image` : l'image à utiliser.
- `ports`, `environment`, `volumes`, `restart` : les mêmes options que `-p`, `-e`, `-v`, `--restart` de `docker run`.
- `${DB_PASSWORD}` : remplacé par la valeur du fichier `.env`. Les mots de passe ne sont pas en dur dans le fichier.
- `healthcheck` : vérifie toutes les 10 s que la base répond vraiment.
- `depends_on` + `condition: service_healthy` : WordPress attend que la base soit **prête** (pas seulement démarrée).
- Compose crée tout seul un réseau commun : WordPress joint la base avec le nom `db`. La base ne publie pas de port, elle n'est pas accessible de l'extérieur.
- `volumes:` en bas : déclare les volumes `db-data` et `wp-data`.

> ⚠️ Ajouter `.env` au `.gitignore` : les mots de passe ne vont jamais sur Git.

### Exemple 2 : construire sa propre image avec Compose

```yaml
services:
  monsite:
    build: .
    image: monsite:1.0
    ports:
      - "8080:80"
    volumes:
      - ./conf/default.conf:/etc/nginx/conf.d/default.conf:ro
    restart: unless-stopped
```
- `build: .` : fabrique l'image à partir du Dockerfile du dossier courant (voir partie 5).
- `image: monsite:1.0` : nom donné à l'image fabriquée.
- `./conf/...` : un chemin qui commence par `./` est un bind mount (dossier de la machine, relatif au `compose.yaml`).

### Les commandes

À lancer **dans le dossier du fichier** :

```bash
docker compose up -d
```
Crée et démarre tous les services. Si on modifie le fichier et qu'on relance, seuls les services modifiés sont recréés.
- `-d` : en arrière-plan.
- `--build` : refabrique les images avant de démarrer (après une modif du Dockerfile).

```bash
docker compose ps
```
Liste les conteneurs du projet et leur état (`running`, `healthy`…).

```bash
docker compose logs -f
docker compose logs -f --tail 50 db
```
Affiche les logs de tous les services en direct, ou d'un seul (`db`).
- `--tail 50` : seulement les 50 dernières lignes.

```bash
docker compose exec db bash
```
Ouvre un terminal dans le service `db` (comme `docker exec`, mais avec le nom du service).

```bash
docker compose stop
docker compose start
docker compose restart wordpress
```
Arrête, démarre ou redémarre les services **sans les supprimer**. On peut viser un seul service.

```bash
docker compose config
```
Vérifie le fichier et affiche la version finale, avec les variables du `.env` remplacées. À faire après une modification pour repérer une erreur.

```bash
docker compose pull
docker compose up -d
```
**Mettre à jour** : télécharge les nouvelles versions des images, puis recrée les conteneurs qui ont changé. Les données dans les volumes sont gardées.

```bash
docker compose down
```
Arrête et supprime les conteneurs et le réseau du projet. Les volumes sont gardés.
- `-v` : supprime aussi les volumes. ⚠️ La base est effacée.

```bash
docker compose -f /srv/wordpress/compose.yaml ps
```
Lance une commande Compose sans être dans le dossier.
- `-f` : (*file*) le chemin du fichier Compose.

---

## 9. Aide-mémoire

| Je veux… | Commande |
|---|---|
| Vérifier l'installation | `docker version` / `docker info` |
| Lancer un conteneur | `docker run -d --name nom -p 8080:80 image` |
| Lancer un test jetable | `docker run --rm -it ubuntu bash` |
| Voir les conteneurs | `docker ps -a` |
| Voir les logs | `docker logs -f --tail 100 nom` |
| Entrer dans un conteneur | `docker exec -it nom bash` |
| Copier un fichier | `docker cp nom:/chemin ./` |
| Voir la conso CPU / RAM | `docker stats` |
| Voir la config / l'IP | `docker inspect nom` |
| Arrêter / supprimer | `docker stop nom` / `docker rm nom` |
| Télécharger une image | `docker pull image:tag` |
| Fabriquer une image | `docker build -t nom:tag .` |
| Exporter / importer une image | `docker save -o f.tar image` / `docker load -i f.tar` |
| Lister les volumes | `docker volume ls` |
| Sauvegarder un volume | `docker run --rm -v vol:/data -v $(pwd):/backup alpine tar czf /backup/vol.tar.gz -C /data .` |
| Créer un réseau | `docker network create nom` |
| Lancer un projet Compose | `docker compose up -d` |
| Mettre à jour un projet Compose | `docker compose pull && docker compose up -d` |
| Arrêter un projet Compose | `docker compose down` |
| Voir la place utilisée | `docker system df` |
| Faire le ménage | `docker system prune` |
