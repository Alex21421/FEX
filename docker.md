# FEX : Docker

> **En une phrase :** Docker fait tourner des applications dans des **conteneurs** : des boîtes isolées qui contiennent l'application et tout ce dont elle a besoin. Elle tourne de la même façon sur n'importe quelle machine Linux.

---

## 1. Petite présentation

Docker permet de faire tourner plusieurs services (serveur web, base de données…) dans des conteneurs **indépendants**, qui peuvent communiquer entre eux si on le veut.

```
Dockerfile  ──docker build──▶  image  ──docker run──▶  conteneur(s)
                                 ▲
             Docker Hub  ──docker pull──┘
```

**Vocabulaire**
- **Image** : le modèle, en lecture seule (comme un ISO). On peut lancer **plusieurs conteneurs** à partir d'une seule image, ce qui économise disque et mémoire.
- **Conteneur** : une image lancée, l'application qui tourne.
- **Docker Hub** : le site où on récupère les images toutes prêtes (nginx, mariadb, ubuntu…).
- **Dockerfile** : fichier (sans extension) qui décrit comment fabriquer sa propre image.
- **compose.yaml** : fichier qui décrit plusieurs conteneurs pour les lancer ensemble.
- **Namespaces** : fonction du noyau Linux qui **isole** chaque conteneur (ses processus, son réseau, ses fichiers, son nom d'hôte…).
- **Cgroups** : fonction du noyau Linux qui **limite** les ressources d'un conteneur (CPU, RAM).

**Conteneur ou VM ?**

| | Conteneur | VM |
|---|---|---|
| Contient | L'application seulement | Un OS complet |
| Noyau | Partage celui de l'hôte | A le sien |
| Démarrage | Quelques secondes | Quelques minutes |
| Taille | Quelques Mo | Plusieurs Go |
| Isolation | Bonne | Très forte |

**Usages courants** : tester un logiciel sans polluer le serveur, héberger des services (Nginx, MariaDB, Redis…), monter un labo, avoir le même environnement en dev et en prod.

Exemple : tester Nginx puis tout effacer.
```bash
docker run -d --name mon_nginx -p 8080:80 nginx
docker rm -f mon_nginx
```
La 1re commande lance un serveur web accessible sur le port 8080. La 2e l'arrête et le supprime (`-f` = force). Le détail des options est dans la partie 4.

---

## 2. Installation

**Vocabulaire**
- **Docker Engine** (`docker-ce`) : Docker lui-même (le service + la commande).
- **containerd** : le moteur bas niveau qui lance réellement les conteneurs.
- **Plugins** : `docker-compose-plugin` (la commande `docker compose`) et `docker-buildx-plugin` (fabrication d'images).
- **Clé GPG** : permet à `apt` / `dnf` de vérifier que les paquets viennent bien de Docker.

### Debian / Ubuntu (dépôt officiel)

```bash
sudo apt update
sudo apt install -y ca-certificates curl
```
Met à jour la liste des paquets et installe les outils nécessaires.
- `-y` : répond « oui » automatiquement.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```
Crée le dossier des clés et y télécharge la clé GPG de Docker.
- `install -m 0755 -d` : crée le dossier (`-d`) avec les droits `0755` (`-m`).
- `curl -fsSL` : `-f` échoue proprement en cas d'erreur, `-s` silencieux, `-S` affiche quand même les erreurs, `-L` suit les redirections. `-o` enregistre dans le fichier indiqué.
- Sur Ubuntu : remplacer `debian` par `ubuntu` dans l'adresse (ici et dans la commande suivante).

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Ajoute le dépôt Docker à la liste des sources de `apt`.
- `$(dpkg --print-architecture)` : met l'architecture de la machine (`amd64`, `arm64`…).
- `signed-by=` : la clé utilisée pour vérifier ce dépôt.
- `$(. /etc/os-release && echo $VERSION_CODENAME)` : met le nom de la version (`trixie` pour Debian 13, `bookworm` pour Debian 12…).
- `| sudo tee fichier > /dev/null` : écrit le texte dans le fichier en admin, sans l'afficher à l'écran.

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Installe Docker et ses plugins (dont Compose).

### AlmaLinux / Rocky / RHEL

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
- 1re ligne : installe l'outil qui gère les dépôts.
- 2e ligne : ajoute le dépôt officiel de Docker (`--add-repo`).
- 3e ligne : installe Docker et ses plugins.

### Après l'installation (toutes distributions)

```bash
sudo systemctl enable --now docker
```
Démarre Docker et le lance automatiquement au démarrage de la machine.
- `enable` : démarrage automatique au boot.
- `--now` : le démarre aussi tout de suite.

```bash
sudo usermod -aG docker $USER
newgrp docker
```
Permet d'utiliser Docker sans taper `sudo`.
- `-aG docker` : ajoute (`-a`) ton utilisateur au groupe (`-G`) `docker` sans retirer tes autres groupes.
- `newgrp docker` : applique le nouveau groupe tout de suite dans le terminal (sinon, se déconnecter / reconnecter).

> ⚠️ Être dans le groupe `docker` revient à être administrateur de la machine. À ne donner qu'aux personnes de confiance.

**Vérifier**

```bash
sudo systemctl status docker
docker --version
docker compose version
docker run hello-world
```
- `systemctl status docker` : le service doit être `active (running)`.
- `docker --version` / `docker compose version` : affichent les versions installées.
- `docker run hello-world` : télécharge une petite image de test, crée un conteneur qui affiche « Hello from Docker! » puis s'arrête tout seul.

---

## 3. Fichier de conf (daemon.json)

**Vocabulaire**
- **Daemon** (`dockerd`) : le service Docker qui tourne en fond et gère les conteneurs.
- **daemon.json** : son fichier de configuration, `/etc/docker/daemon.json`. Il n'existe pas par défaut, on le crée.
- **docker0** : le pont réseau (bridge) par défaut créé par Docker sur l'hôte.

```bash
sudo nano /etc/docker/daemon.json
```

Exemple :

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "bip": "10.199.0.1/24",
  "default-address-pools": [
    { "base": "10.200.0.0/16", "size": 24 }
  ],
  "live-restore": true,
  "storage-driver": "overlay2",
  "icc": true,
  "no-new-privileges": true,
  "insecure-registries": [],
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 65536, "Soft": 65536 }
  }
}
```

| Option | Rôle |
|---|---|
| `log-driver` | Où vont les logs des conteneurs. `json-file` (par défaut) = fichiers sur le disque. Autres : `journald`, `syslog`… |
| `log-opts` | Limite les logs : fichiers de 10 Mo max (`max-size`), 3 fichiers max (`max-file`). Évite de remplir le disque. |
| `bip` | Adresse IP du pont `docker0`. Les conteneurs du réseau par défaut auront une IP dans cette plage. |
| `default-address-pools` | Plage d'IP où Docker pioche pour les **réseaux qu'on crée**. Ici un `/24` par réseau, pris dans `10.200.0.0/16`. À changer si Docker entre en conflit avec le réseau de l'entreprise. |
| `live-restore` | Les conteneurs **continuent de tourner** pendant un redémarrage du service Docker. |
| `storage-driver` | Façon de stocker les couches des images. `overlay2` est le défaut et le bon choix. |
| `icc` | Communication entre conteneurs sur le réseau par défaut. `false` la bloque (plus sûr, mais les conteneurs ne se parlent plus sur `docker0`). |
| `no-new-privileges` | Empêche un processus d'un conteneur de gagner des droits (ex : via `sudo`). Sécurité. |
| `insecure-registries` | Registries internes autorisés en HTTP (sans certificat). Ex : `["registry.local:5000"]`. |
| `default-ulimits` | Limites système par défaut des conteneurs. `nofile` = nombre de fichiers ouverts max (utile pour les bases de données, serveurs web). |

> ⚠️ `bip` et `default-address-pools` doivent utiliser **deux plages différentes**, et ne pas chevaucher le réseau de l'entreprise.

```bash
python3 -m json.tool /etc/docker/daemon.json
```
Vérifie que le JSON est valide **avant** de redémarrer. S'il y a une erreur, la ligne est indiquée.
- `-m json.tool` : utilise l'outil JSON intégré à Python.

```bash
sudo systemctl restart docker
```
Redémarre Docker pour appliquer la configuration.
⚠️ Une option inconnue ou une erreur de syntaxe empêche Docker de démarrer. Dans ce cas : `sudo journalctl -u docker -n 30` pour lire l'erreur (`-u` le service, `-n 30` les 30 dernières lignes).

```bash
docker info
```
Affiche la configuration active (dossier de stockage, storage driver, live restore…) pour vérifier que les réglages sont pris en compte.

---

## 4. Conteneur

**Vocabulaire**
- **Conteneur** : une application qui tourne à partir d'une image. Il est **éphémère** : ce qui est écrit dedans est perdu quand on le supprime (sauf dans un volume, voir partie 6).
- **ID** : identifiant unique du conteneur. On peut n'en taper que le début (`docker rm 29` pour `298d56840e26`).
- **Port** : le conteneur est isolé, il faut « ouvrir une porte » entre l'hôte et lui pour y accéder.

### Lancer

```bash
docker run -d --name web -p 8080:80 nginx
```
Crée et démarre un conteneur à partir de l'image `nginx` (téléchargée automatiquement si absente).
- `-d` : (*detached*) en arrière-plan, rend la main au terminal.
- `--name web` : nomme le conteneur. Sinon Docker invente un nom au hasard.
- `-p 8080:80` : le port **8080 de l'hôte** renvoie vers le port **80 du conteneur**. Site sur `http://IP_DU_SERVEUR:8080`.

```bash
docker run -it --rm ubuntu:24.04 bash
```
Ouvre un shell dans un Ubuntu jetable. `exit` pour sortir : le conteneur est alors supprimé.
- `-i` : (*interactive*) garde le clavier branché sur le conteneur.
- `-t` : (*tty*) crée un vrai terminal.
- `--rm` : supprime le conteneur quand on le quitte.
- `bash` : la commande lancée dans le conteneur.

Autres options utiles de `docker run` :

| Option | Rôle |
|---|---|
| `-e VAR=valeur` | Passe une variable d'environnement (mot de passe, fuseau horaire…) |
| `-v volume:/chemin` | Monte un volume (partie 6) |
| `--network nom` | Choisit le réseau (partie 7) |
| `--restart unless-stopped` | Redémarre tout seul (reboot, crash), sauf si arrêté à la main |
| `--memory 512m` / `--cpus 1` | Limite la RAM / le processeur |

### Gérer

```bash
docker ps
docker ps -a
```
Liste les conteneurs qui tournent. `-a` (*all*) ajoute les conteneurs arrêtés.
Colonnes : `CONTAINER ID`, `IMAGE` (image d'origine), `COMMAND` (commande lancée), `CREATED`, `STATUS` (`Up` = tourne, `Exited` = arrêté), `PORTS`, `NAMES`.

```bash
docker stop web
docker start web
docker restart web
```
Arrête, démarre ou redémarre un conteneur (par son nom ou son ID).

```bash
docker start -ai mon_ubuntu
```
Redémarre un conteneur interactif **et** s'y rattache.
- `-a` : (*attach*) affiche sa sortie dans le terminal.
- `-i` : (*interactive*) branche le clavier.

```bash
docker exec -it web bash
```
Ouvre un terminal **dans** un conteneur qui tourne déjà. `exit` pour sortir (le conteneur continue de tourner). Si `bash` n'existe pas dans l'image, mettre `sh`.

```bash
docker rm web
docker rm -f web
docker container prune
```
- `rm` : supprime un conteneur arrêté. On peut en mettre plusieurs : `docker rm 2 6`.
- `-f` : (*force*) l'arrête et le supprime d'un coup.
- `container prune` : supprime **tous** les conteneurs arrêtés (demande confirmation).

```bash
docker cp ./fichier.txt web:/tmp/
docker cp web:/etc/nginx/nginx.conf ./
```
Copie un fichier de l'hôte **vers** le conteneur, ou du conteneur **vers** l'hôte. Format : `conteneur:chemin`.

### Surveiller et dépanner

```bash
docker logs -f --tail 100 web
```
Affiche les logs de l'application. **Premier réflexe** quand ça ne marche pas.
- `-f` : (*follow*) suit en direct. `Ctrl+C` pour quitter.
- `--tail 100` : seulement les 100 dernières lignes.

```bash
docker stats
docker stats --no-stream
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```
Affiche en direct CPU, RAM, réseau et disque de chaque conteneur.
- `--no-stream` : affiche une fois et rend la main.
- `--format` : choisit les colonnes. Disponibles : `{{.Name}}`, `{{.CPUPerc}}`, `{{.MemUsage}}`, `{{.MemPerc}}`, `{{.NetIO}}`, `{{.BlockIO}}`, `{{.PIDs}}`.

```bash
docker update --memory 1g --memory-swap 1g --cpus 2 web
```
Change les limites d'un conteneur **qui tourne**, sans le recréer. `--memory-swap` doit être au moins égal à `--memory`.

```bash
docker inspect web
```
Affiche toute la configuration du conteneur en JSON (IP, ports, volumes, variables…).

> 💡 `docker stats` ne garde pas d'historique et ne fait pas d'alertes. Pour ça : **cAdvisor + Prometheus + Grafana**. Pour gérer Docker à la souris : **Portainer** (partie 6).

### Sécurité au lancement

```bash
docker run -d --read-only --cap-drop ALL --cap-add NET_BIND_SERVICE --memory 512m --cpus 1 mon_image
```
- `--read-only` : le conteneur ne peut pas modifier ses propres fichiers.
- `--cap-drop ALL` : retire tous les droits spéciaux Linux (*capabilities*) au conteneur…
- `--cap-add NET_BIND_SERVICE` : …puis rend seulement celui qui est utile (ici écouter sur un port < 1024).
- Ne monter `/`, `/etc` ou `/var/run/docker.sock` que si c'est vraiment nécessaire.

---

## 5. Image

**Vocabulaire**
- **Image** : le modèle des conteneurs.
- **Repository** : le nom de l'image (`nginx`, `mariadb`…).
- **Tag** : la version, après les `:` (`ubuntu:24.04`). Sans tag, c'est `latest`.
- **Couche** (*layer*) : chaque instruction du Dockerfile ajoute une couche. Les couches sont partagées entre images et gardées en cache.
- **Registry** : serveur qui stocke les images (Docker Hub par défaut).

> 💡 Préférer les **images officielles** et légères (`-slim`, `-alpine`), et toujours préciser un tag (`nginx:1.27`) plutôt que `latest`.

### Gérer les images

```bash
docker pull ubuntu:24.04
```
Télécharge l'image `ubuntu` en version `24.04`.

```bash
docker images
```
Liste les images (même chose que `docker image ls`). Colonnes : `REPOSITORY`, `TAG`, `IMAGE ID`, `CREATED`, `SIZE`.

```bash
docker rmi ubuntu:24.04
docker image prune -a
```
- `rmi` : supprime une image (par nom ou début d'ID). Impossible si un conteneur l'utilise encore.
- `image prune -a` : supprime toutes les images qui ne servent à aucun conteneur. `-a` (*all*) inclut les images qui ont un nom.

### Créer une image avec un Dockerfile

Exemple : une Ubuntu avec les outils `ping`, `ip` et `nano`.

`Dockerfile` (nom exact, sans extension) :
```dockerfile
FROM ubuntu:24.04
LABEL auteur="equipe-it"
RUN apt-get update \
 && apt-get install -y iputils-ping iproute2 nano \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /root
CMD ["bash"]
```

```bash
docker build -t ubuntu-outils:1.0 .
docker run -it --rm ubuntu-outils:1.0
```
- `build` : fabrique l'image.
- `-t ubuntu-outils:1.0` : (*tag*) nom et version de l'image.
- `.` : le dossier qui contient le Dockerfile.
- `--build-arg VAR=valeur` : donne une valeur à un `ARG` (voir tableau).

| Instruction | Rôle |
|---|---|
| `FROM` | Image de départ. Toujours en premier. |
| `RUN` | Commande lancée **pendant la fabrication** (installer des paquets…). Enchaîner avec `&&` pour faire moins de couches. |
| `COPY` | Copie des fichiers de l'hôte dans l'image. |
| `ADD` | Comme `COPY`, mais sait aussi décompresser une archive `.tar` ou télécharger une URL. Préférer `COPY`. |
| `WORKDIR` | Dossier courant pour les instructions suivantes et à l'ouverture du conteneur. |
| `ENV` | Variable d'environnement, présente **dans le conteneur**. |
| `ARG` | Variable utilisée **seulement pendant la fabrication**. Modifiable avec `--build-arg`. |
| `LABEL` | Information sur l'image (auteur, version…). |
| `EXPOSE` | Indique le port de l'application (pour info, c'est `-p` qui l'ouvre). |
| `VOLUME` | Déclare un dossier à stocker dans un volume (créé automatiquement, sans nom). |
| `USER` | Utilisateur qui lance l'application. Éviter `root`. |
| `CMD` | Commande lancée au démarrage. Remplaçable à la fin de `docker run`. |
| `ENTRYPOINT` | Commande principale, toujours lancée. `CMD` sert alors de paramètres par défaut. |

**Ne pas tourner en root** (sécurité) :
```dockerfile
FROM nginx:alpine
RUN adduser -D appuser && chown -R appuser /var/cache/nginx
USER appuser
```

> 💡 `docker commit conteneur nouvelle_image` crée aussi une image à partir d'un conteneur modifié à la main. Pratique pour un test, mais préférer un Dockerfile : on sait ce qu'il y a dedans et on peut le refaire.

### Publier une image sur Docker Hub

```bash
docker login
docker tag ubuntu-outils:1.0 moncompte/ubuntu-outils:1.0
docker push moncompte/ubuntu-outils:1.0
```
- `login` : se connecter à Docker Hub (sans connexion, le `push` échoue).
- `tag` : donne à l'image un nom qui commence par ton compte Docker Hub.
- `push` : envoie l'image. Elle peut ensuite être récupérée avec `docker pull` sur n'importe quel serveur.

### Scanner les failles

```bash
docker scout quickview ubuntu-outils:1.0
docker scout cves ubuntu-outils:1.0
```
Cherche les vulnérabilités connues (CVE) dans l'image (nécessite d'être connecté avec `docker login`).
- `quickview` : résumé du nombre de failles par gravité.
- `cves` : liste détaillée des failles.
- Alternative gratuite et sans compte : `trivy image ubuntu-outils:1.0`.

---

## 6. Volume

**Vocabulaire**
- **Volume managé** (ou *nommé*) : stockage géré par Docker, rangé dans `/var/lib/docker/volumes/`. Il **survit** à la suppression du conteneur.
- **Volume mappé** (*bind mount*) : un dossier de l'hôte monté dans le conteneur. Ce qu'on modifie d'un côté se voit de l'autre.

| | Volume managé | Volume mappé |
|---|---|---|
| Écriture dans `-v` | `nom:/chemin` | `/chemin/hote:/chemin` |
| Où sont les fichiers | Rangés par Docker | Dans le dossier choisi |
| Pour quoi | Données d'application (bases…) | Fichiers de conf, site web, partage |

### Volume managé

```bash
docker volume create mon_volume
docker volume ls
docker volume inspect mon_volume
docker volume rm mon_volume
```
- `create` : crée le volume (pas obligatoire : `docker run -v mon_volume:...` le crée tout seul).
- `ls` : liste les volumes.
- `inspect` : affiche les infos, dont **Mountpoint** (le vrai dossier sur l'hôte).
- `rm` : supprime le volume. ⚠️ Les données sont perdues.

```bash
docker run -it --rm -v mon_volume:/test ubuntu:24.04
```
Monte `mon_volume` dans le dossier `/test` du conteneur (créé s'il n'existe pas). Ce qui est écrit dans `/test` reste dans le volume, même après la suppression du conteneur.

### Volume mappé

```bash
docker run -it --rm -v "$(pwd)/partage:/partage" ubuntu:24.04
```
Monte le dossier `partage` du dossier courant dans `/partage` du conteneur.
- `$(pwd)` : remplacé par le chemin du dossier courant. Le chemin côté hôte doit être **absolu**.
- Guillemets : obligatoires si le chemin contient des espaces.
- `:ro` à la fin (`-v ...:/partage:ro`) : lecture seule pour le conteneur.

**Problèmes courants avec les volumes mappés**

| Problème | Solution |
|---|---|
| Chemin relatif refusé | Chemin absolu : `-v $(pwd)/test:/test` |
| Permission refusée | Vérifier les droits du dossier sur l'hôte (`ls -l`, `chown`, `chmod`) |
| SELinux (Alma, Rocky) bloque | Ajouter `:z` à la fin : `-v /data:/data:z` |
| Lien symbolique | Utiliser le vrai chemin : `-v $(realpath ~/test):/test` |

### Exemple : Portainer (interface web pour Docker)

```bash
docker volume create portainer_data
docker run -d --name portainer --restart=always \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:lts
```
Interface accessible sur `https://IP_DU_SERVEUR:9443`.
- `\` en fin de ligne : la commande continue sur la ligne suivante.
- `--restart=always` : redémarre toujours le conteneur (au boot, après un crash).
- `-v /var/run/docker.sock:...` : volume mappé qui donne à Portainer le contrôle de Docker.
- `-v portainer_data:/data` : volume managé pour garder ses réglages.

### Sauvegarder un volume

```bash
docker run --rm -v mon_volume:/data -v $(pwd):/backup ubuntu:24.04 \
  tar czf /backup/mon_volume.tar.gz -C /data .
```
Crée l'archive `mon_volume.tar.gz` dans le dossier courant de l'hôte.
- Un conteneur jetable (`--rm`) monte le volume dans `/data` et le dossier courant dans `/backup`.
- `tar czf` : crée (`c`) une archive compressée (`z`) dans le fichier (`f`). `-C /data .` prend tout le contenu de `/data`.
- Pour restaurer : même commande avec `tar xzf /backup/mon_volume.tar.gz -C /data` (`x` = extraire).

---

## 7. Réseau

**Vocabulaire**
- **Réseau Docker** : réseau virtuel qui relie des conteneurs.
- **Mappage de port** (`-p hôte:conteneur`) : rend un conteneur joignable depuis l'extérieur. Pas besoin entre conteneurs d'un même réseau.
- Sur un réseau **créé par nous**, les conteneurs se joignent **par leur nom**. Sur le `bridge` par défaut, seulement par IP.

| Type (*driver*) | Ce que ça fait | Quand l'utiliser |
|---|---|---|
| `bridge` | Réseau privé interne à l'hôte (par défaut) | Cas normal |
| `host` | Le conteneur utilise directement le réseau de l'hôte. `-p` ne sert plus. | Performances réseau |
| `none` | Aucun réseau | Conteneur isolé |
| `macvlan` | Le conteneur a sa propre adresse MAC et apparaît comme une machine du réseau physique | Conteneur avec une IP du LAN |
| `ipvlan` | Comme macvlan, mais partage l'adresse MAC de l'hôte | Quand le réseau limite les adresses MAC |
| `overlay` | Réseau entre plusieurs hôtes Docker | Clusters (Swarm) |

### Gérer les réseaux

```bash
docker network ls
```
Liste les réseaux. Il y en a toujours trois au départ : `bridge`, `host` et `none`.

```bash
docker network create --driver bridge --subnet 192.168.100.0/24 --gateway 192.168.100.1 lan1
```
Crée le réseau `lan1`.
- `--driver bridge` : le type de réseau (`bridge` par défaut si on ne met rien).
- `--subnet` : la plage d'adresses IP.
- `--gateway` : l'adresse de la passerelle.

```bash
docker network inspect lan1
```
Affiche le détail du réseau, dont la liste des conteneurs branchés dessus et leurs IP.

```bash
docker network rm lan1 lan2
```
Supprime un ou plusieurs réseaux. Il faut d'abord débrancher ou supprimer les conteneurs qui l'utilisent.

### Brancher des conteneurs

```bash
docker run -dit --name lan1-a --network lan1 ubuntu-outils:1.0
docker run -dit --name lan1-b --network lan1 ubuntu-outils:1.0
```
Crée deux conteneurs directement sur `lan1` (avec l'image `ubuntu-outils` fabriquée en partie 5, qui contient `ping`).
- `-dit` : `-d` en arrière-plan + `-it` terminal interactif (le conteneur reste allumé avec son shell).
- `--network lan1` : le réseau à utiliser.

```bash
docker exec lan1-a ping -c 2 lan1-b
```
Teste la connexion : `lan1-a` joint `lan1-b` **par son nom**. `-c 2` envoie 2 paquets.

```bash
docker network connect lan2 lan1-b
docker network disconnect lan1 lan1-b
```
Branche ou débranche un conteneur **déjà lancé**. Un conteneur peut être sur plusieurs réseaux en même temps.

```bash
docker run -it --rm --network none ubuntu:24.04
```
Conteneur totalement isolé du réseau.

**Le service n'est pas accessible de l'extérieur ?**
1. `docker ps` : la colonne `PORTS` doit afficher `0.0.0.0:8080->80/tcp`. Sinon le `-p` a été oublié.
2. `curl http://localhost:8080` sur le serveur : si ça répond, le problème est le pare-feu ou le réseau.
3. Ne publier que les ports utiles : une base de données n'a en général pas besoin de `-p`.

---

## 8. Compose

**Vocabulaire**
- **Docker Compose** : décrit **plusieurs conteneurs** dans un seul fichier YAML et les lance en une commande.
- **compose.yaml** : le nom recommandé du fichier (`docker-compose.yml` marche encore).
- **Service** : un conteneur décrit dans le fichier.
- **Projet** : l'ensemble des services du fichier. Son nom = le nom du dossier. Il est ajouté devant les volumes et réseaux créés (ex : dossier `tp_compose`, volume `data` → `tp_compose_data`).
- **.env** : fichier à côté du `compose.yaml` qui contient les variables (mots de passe…). Compose le lit tout seul.

> 💡 La commande est **`docker compose`** (avec un espace). L'ancienne `docker-compose` (avec un tiret) n'est plus maintenue. La ligne `version: "3.8"` en haut du fichier est **obsolète** : on ne la met plus.

Si Compose est absent : `sudo apt install docker-compose-plugin` (ou `dnf` sur Alma/Rocky).

### Structure du fichier

```yaml
services:     # les conteneurs (obligatoire)
  ...
volumes:      # les volumes managés (facultatif)
  ...
networks:     # les réseaux (facultatif)
  ...
```

### Exemple : site web + base de données (LAMP)

```
mon_site/
├── compose.yaml
├── .env
└── html/
    └── index.php
```

`.env` :
```ini
DB_ROOT_PASSWORD=MotDePasseRoot
DB_PASSWORD=MotDePasseAppli
```

`compose.yaml` :
```yaml
services:
  web:
    image: php:8.3-apache
    container_name: web
    ports:
      - "8080:80"
    volumes:
      - ./html:/var/www/html        # volume mappé : le site
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: mariadb:11
    container_name: db
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: appli
      MARIADB_USER: appli
      MARIADB_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql      # volume managé : la base
    restart: unless-stopped

volumes:
  db_data:
```
- `image` : l'image à utiliser. `build: .` à la place pour fabriquer l'image depuis un Dockerfile.
- `container_name` : nom fixe du conteneur.
- `ports`, `environment`, `volumes`, `restart` : équivalents de `-p`, `-e`, `-v`, `--restart`.
- `${DB_PASSWORD}` : remplacé par la valeur du fichier `.env`. Les mots de passe ne sont pas écrits en dur.
- `depends_on` : démarre `db` avant `web`.
- Compose crée tout seul un réseau commun : le site joint la base avec le nom d'hôte `db`.

> ⚠️ Ne jamais mettre le fichier `.env` sur Git.

### Exemple : réseaux et IP fixes

```yaml
services:
  linux1:
    image: ubuntu:24.04
    container_name: Linux1
    stdin_open: true          # = -i
    tty: true                 # = -t  (le conteneur reste allumé)
    volumes:
      - ./Partage-A:/Partage-A
    networks:
      LAN-A:
        ipv4_address: 192.168.20.50

  linux2:
    image: ubuntu:24.04
    container_name: Linux2
    stdin_open: true
    tty: true
    networks:
      LAN-A:
        ipv4_address: 192.168.20.51

networks:
  LAN-A:
    driver: bridge
    ipam:
      config:
        - subnet: 192.168.20.0/24
          gateway: 192.168.20.1
```
- `networks:` dans un service : le(s) réseau(x) où le brancher, avec une IP fixe (`ipv4_address`).
- `networks:` en bas : crée le réseau. `ipam` / `config` définit sa plage (`subnet`) et sa passerelle (`gateway`).

### Les commandes

À lancer **dans le dossier du fichier** :

```bash
docker compose up -d
```
Crée et démarre tous les services.
- `-d` : en arrière-plan.
- `--build` : refabrique les images (si le fichier utilise `build:`).

```bash
docker compose ps
docker compose logs -f db
```
- `ps` : liste les conteneurs du projet et leur état.
- `logs -f` : suit les logs en direct (de tous les services, ou d'un seul si on le nomme).

```bash
docker compose exec db bash
```
Ouvre un terminal dans le service `db`.

```bash
docker compose stop
docker compose start
docker compose rm
```
- `stop` / `start` : arrête ou démarre les services **sans les supprimer**.
- `rm` : supprime les conteneurs arrêtés du projet.

```bash
docker compose pull
docker compose up -d
```
**Mettre à jour** : télécharge les nouvelles versions des images puis recrée les conteneurs concernés. Les données des volumes sont gardées.

```bash
docker compose down
docker compose down -v
```
- `down` : arrête et supprime les conteneurs et les réseaux du projet. Les volumes sont gardés.
- `-v` : supprime aussi les volumes. ⚠️ La base est effacée.

```bash
docker compose config
```
Vérifie le fichier et l'affiche avec les variables du `.env` remplacées. À lancer quand Compose refuse de démarrer.

---

## 9. Aide-mémoire

| Je veux… | Commande |
|---|---|
| Vérifier l'installation | `docker --version` / `docker info` |
| Lancer un conteneur | `docker run -d --name nom -p 8080:80 image` |
| Lancer un conteneur jetable | `docker run -it --rm ubuntu:24.04 bash` |
| Voir les conteneurs | `docker ps -a` |
| Entrer dans un conteneur | `docker exec -it nom bash` |
| Voir les logs | `docker logs -f nom` |
| Voir CPU / RAM | `docker stats` |
| Copier un fichier | `docker cp fichier nom:/chemin` |
| Arrêter / supprimer | `docker stop nom` / `docker rm -f nom` |
| Lister / supprimer une image | `docker images` / `docker rmi image` |
| Fabriquer une image | `docker build -t nom:tag .` |
| Publier une image | `docker login` puis `docker tag` puis `docker push` |
| Scanner une image | `docker scout cves image` |
| Gérer les volumes | `docker volume ls` / `create` / `inspect` / `rm` |
| Gérer les réseaux | `docker network ls` / `create` / `connect` / `inspect` |
| Lancer un projet Compose | `docker compose up -d` |
| Mettre à jour un projet Compose | `docker compose pull && docker compose up -d` |
| Arrêter un projet Compose | `docker compose down` |
| Faire le ménage | `docker system prune` (`docker system df` pour voir la place) |

---

## 10. Ce qui a changé par rapport au support

| Dans le support | Aujourd'hui |
|---|---|
| `docker-compose` (avec tiret) | `docker compose` (avec espace) |
| `version: "3.x"` en haut du fichier Compose | Obsolète, on ne la met plus |
| `docker-compose.yml` | `compose.yaml` (l'ancien nom marche encore) |
| `docker scan` | Supprimé, remplacé par `docker scout` (ou Trivy) |
| Images `ubuntu:18.04` | Plus maintenue, utiliser `ubuntu:24.04` |
| Paquets `apt-transport-https`, `gnupg`, `lsb-release` à l'install | Inutiles. Clé rangée dans `/etc/apt/keyrings/` |
| Install sans `docker-compose-plugin` ni `docker-buildx-plugin` | Les installer avec Docker |
| Dépôt `linux/centos` pour AlmaLinux | Utiliser `linux/rhel` |
| `"iccc": false` dans daemon.json | L'option s'appelle `"icc"`. `iccc` empêche Docker de démarrer |
| `"disable-legacy-registry"` dans daemon.json | Option supprimée, empêche Docker de démarrer |
| `bip` et `default-address-pools` dans la même plage | Mettre deux plages différentes |
| Portainer sur le port 9000 (HTTP) | Port 9443 (HTTPS), image `portainer/portainer-ce:lts` |
| `VOLUME` dans un Dockerfile : supprimé avec le conteneur | Le volume reste, sauf avec `--rm` ou `docker rm -v` |
