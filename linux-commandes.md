# FEX : Commandes Linux de base

> **En une phrase :** les commandes Linux du quotidien, rangées par ordre alphabétique, avec leurs options les plus utiles.

**Rappels utiles**
- `fichier` / `dossier` / `user` dans les exemples : à remplacer par tes propres noms.
- Toute commande qui modifie le système (utilisateurs, services, disques…) se lance avec `sudo` devant.
- Les options se combinent : `ls -l -a -h` = `ls -lah`.
- Aide sur une commande : `man commande` ou `commande --help`.

---

## Sommaire

[cat](#cat) · [cd](#cd) · [chmod](#chmod) · [chown](#chown) · [cp](#cp) · [curl](#curl) · [df](#df) · [du](#du) · [echo](#echo) · [find](#find) · [free](#free) · [grep](#grep) · [groupadd](#groupadd) · [groupdel](#groupdel) · [groupmod](#groupmod) · [gzip](#gzip) · [head](#head) · [id](#id) · [ip](#ip) · [journalctl](#journalctl) · [kill](#kill) · [less](#less) · [ln](#ln) · [ls](#ls) · [lsblk](#lsblk) · [man](#man) · [mkdir](#mkdir) · [mv](#mv) · [nano](#nano) · [passwd](#passwd) · [ping](#ping) · [ps](#ps) · [pwd](#pwd) · [rm](#rm) · [scp](#scp) · [ss](#ss) · [ssh](#ssh) · [sudo](#sudo) · [systemctl](#systemctl) · [tail](#tail) · [tar](#tar) · [top](#top) · [touch](#touch) · [unzip](#unzip) · [useradd](#useradd) · [userdel](#userdel) · [usermod](#usermod) · [wget](#wget) · [which](#which) · [zip](#zip)

---

## cat

Affiche le contenu d'un fichier.

```bash
cat fichier.txt
cat -n fichier.txt
```
- `-n` : numérote les lignes.

---

## cd

Change de dossier.

```bash
cd /var/log
cd ..
cd ~
cd -
```
- `..` : remonte d'un dossier.
- `~` : va dans ton dossier personnel (`cd` tout court fait pareil).
- `-` : revient au dossier précédent.

---

## chmod

Change les droits d'un fichier (lire, écrire, exécuter).

```bash
chmod +x script.sh
chmod 755 script.sh
chmod 644 fichier.txt
chmod -R 755 dossier/
```
- `+x` : rend le fichier exécutable.
- Les chiffres : propriétaire / groupe / autres. `4` = lire, `2` = écrire, `1` = exécuter, on les additionne.
  - `755` : le propriétaire fait tout, les autres lisent et exécutent (scripts, dossiers).
  - `644` : le propriétaire lit et écrit, les autres lisent seulement (fichiers classiques).
- `-R` : (*récursif*) applique à tout le contenu du dossier.

---

## chown

Change le propriétaire d'un fichier.

```bash
sudo chown alex fichier.txt
sudo chown alex:devs fichier.txt
sudo chown -R www-data:www-data /var/www
```
- `alex` : nouveau propriétaire.
- `alex:devs` : nouveau propriétaire **et** nouveau groupe.
- `-R` : applique à tout le contenu du dossier.

---

## cp

Copie des fichiers ou des dossiers.

```bash
cp fichier.txt copie.txt
cp -r dossier/ sauvegarde/
cp -i fichier.txt /tmp/
```
- `-r` : (*récursif*) obligatoire pour copier un dossier.
- `-i` : demande confirmation avant d'écraser un fichier.
- `-p` : garde les droits et les dates d'origine.

---

## curl

Envoie une requête vers une URL (tester un site, une API, télécharger).

```bash
curl https://exemple.com
curl -I https://exemple.com
curl -o page.html https://exemple.com
curl -L https://exemple.com
curl -X POST -H "Content-Type: application/json" -d '{"nom":"test"}' https://api.exemple.com
```
- `-I` : affiche seulement les en-têtes (pratique pour voir le code 200, 404…).
- `-o fichier` : enregistre le résultat dans un fichier. `-O` garde le nom d'origine.
- `-L` : suit les redirections.
- `-X POST` : choisit la méthode HTTP (GET par défaut).
- `-H` : ajoute un en-tête.
- `-d` : envoie des données.
- `-k` : ignore les erreurs de certificat SSL (pour tester seulement).

---

## df

Affiche la place libre sur les disques.

```bash
df -h
df -h /
```
- `-h` : (*human*) tailles lisibles (Go, Mo).
- `/` : affiche seulement le disque qui contient ce dossier.

---

## du

Affiche la place prise par un dossier.

```bash
du -sh /var/log
du -h --max-depth=1 /var
```
- `-s` : (*summary*) donne seulement le total.
- `-h` : tailles lisibles.
- `--max-depth=1` : détaille seulement le premier niveau de sous-dossiers (pratique pour trouver ce qui prend de la place).

---

## echo

Affiche un texte, ou l'écrit dans un fichier.

```bash
echo "Bonjour"
echo $HOME
echo "ligne" > fichier.txt
echo "ligne" >> fichier.txt
```
- `$HOME` : affiche la valeur d'une variable.
- `>` : écrit dans le fichier (**écrase** le contenu).
- `>>` : ajoute à la fin du fichier.

---

## find

Cherche des fichiers.

```bash
find /home -name "*.log"
find . -type d -name "config"
find /var -size +100M
find /tmp -mtime +7
```
- `/home`, `.` : où chercher (`.` = dossier courant).
- `-name` : par nom (`-iname` ignore les majuscules).
- `-type f` / `-type d` : seulement les fichiers / seulement les dossiers.
- `-size +100M` : plus gros que 100 Mo.
- `-mtime +7` : modifiés il y a plus de 7 jours.

---

## free

Affiche la mémoire vive (RAM) utilisée et libre.

```bash
free -h
```
- `-h` : tailles lisibles.
- Regarde la colonne **available** : c'est la mémoire vraiment disponible.

---

## grep

Cherche un mot dans un fichier ou dans le résultat d'une commande.

```bash
grep "error" /var/log/syslog
grep -i "error" fichier.log
grep -r "password" /etc/
ps aux | grep nginx
```
- `-i` : ignore les majuscules/minuscules.
- `-r` : cherche dans tous les fichiers d'un dossier.
- `-n` : affiche le numéro de ligne.
- `-v` : affiche les lignes qui **ne** contiennent **pas** le mot.
- `|` : (*pipe*) envoie le résultat de la commande de gauche à `grep`.

---

## groupadd

Crée un groupe.

```bash
sudo groupadd devs
```

---

## groupdel

Supprime un groupe.

```bash
sudo groupdel devs
```

---

## groupmod

Modifie un groupe.

```bash
sudo groupmod -n developpeurs devs
```
- `-n nouveau_nom` : renomme le groupe `devs` en `developpeurs`.

---

## gzip

Compresse un fichier (crée un `.gz`).

```bash
gzip fichier.log
gzip -d fichier.log.gz
gzip -k fichier.log
```
- Sans option : remplace `fichier.log` par `fichier.log.gz`.
- `-d` : (*decompress*) décompresse (comme `gunzip`).
- `-k` : (*keep*) garde aussi le fichier d'origine.

---

## head

Affiche le début d'un fichier.

```bash
head fichier.txt
head -n 20 fichier.txt
```
- Par défaut : les 10 premières lignes.
- `-n 20` : les 20 premières lignes.

---

## id

Affiche ton identifiant et tes groupes (ou ceux d'un autre utilisateur).

```bash
id
id alex
```

---

## ip

Affiche et règle le réseau.

```bash
ip a
ip r
ip link set eth0 up
```
- `a` : (*address*) les cartes réseau et leurs adresses IP.
- `r` : (*route*) les routes, dont la passerelle par défaut (`default via …`).
- `link set eth0 up` / `down` : active / désactive la carte `eth0`.

---

## journalctl

Lit les journaux (logs) du système et des services.

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -xe
journalctl --since "1 hour ago"
journalctl -b
```
- `-u nginx` : (*unit*) seulement les logs du service `nginx`.
- `-f` : (*follow*) affiche les nouveaux logs en direct (`Ctrl+C` pour quitter).
- `-x` : ajoute des explications. `-e` : va directement à la fin. `-xe` = réflexe après une erreur.
- `--since` : depuis une date ou une durée.
- `-b` : depuis le dernier démarrage.
- `-n 50` : les 50 dernières lignes.

---

## kill

Arrête un programme grâce à son numéro (PID, trouvé avec `ps`).

```bash
kill 1234
kill -9 1234
killall firefox
```
- Sans option : demande poliment au programme de s'arrêter.
- `-9` : force l'arrêt immédiat (si le programme ne répond plus).
- `killall nom` : arrête tous les programmes qui ont ce nom.

---

## less

Lit un long fichier page par page.

```bash
less /var/log/syslog
```
- `Espace` / `b` : page suivante / précédente.
- `/mot` : cherche un mot (`n` pour le suivant).
- `G` : va à la fin. `g` : revient au début.
- `q` : quitte.

---

## ln

Crée un lien (raccourci) vers un fichier ou un dossier.

```bash
ln -s /chemin/vers/original raccourci
```
- `-s` : (*symbolic*) crée un lien symbolique, le raccourci classique. On l'utilise presque toujours.

---

## ls

Liste le contenu d'un dossier.

```bash
ls
ls -l
ls -lah /etc
ls -lt
```
- `-l` : affichage détaillé (droits, propriétaire, taille, date).
- `-a` : (*all*) montre aussi les fichiers cachés (ceux qui commencent par `.`).
- `-h` : tailles lisibles (avec `-l`).
- `-t` : trie par date, le plus récent en premier.
- `-R` : affiche aussi le contenu des sous-dossiers.

---

## lsblk

Liste les disques et leurs partitions.

```bash
lsblk
lsblk -f
```
- `-f` : ajoute le système de fichiers (ext4, xfs…), l'UUID et le point de montage.

---

## man

Affiche le manuel d'une commande.

```bash
man ls
```
- Se lit comme `less` : `/mot` pour chercher, `q` pour quitter.

---

## mkdir

Crée un dossier.

```bash
mkdir projet
mkdir -p projet/src/images
```
- `-p` : crée aussi les dossiers parents s'ils n'existent pas (et pas d'erreur si le dossier existe déjà).

---

## mv

Déplace ou renomme un fichier ou un dossier.

```bash
mv ancien.txt nouveau.txt
mv fichier.txt /tmp/
mv -i fichier.txt /tmp/
```
- Même dossier : renomme. Autre dossier : déplace.
- `-i` : demande confirmation avant d'écraser.

---

## nano

Éditeur de texte simple dans le terminal.

```bash
nano fichier.txt
sudo nano /etc/hosts
```
- `Ctrl+O` puis `Entrée` : enregistre.
- `Ctrl+X` : quitte.
- `Ctrl+W` : cherche un mot.
- `Ctrl+K` / `Ctrl+U` : coupe / colle une ligne.

---

## passwd

Change un mot de passe.

```bash
passwd
sudo passwd alex
sudo passwd -l alex
```
- Sans nom : change **ton** mot de passe.
- `alex` : change le mot de passe de cet utilisateur.
- `-l` / `-u` : (*lock* / *unlock*) bloque / débloque le compte.

---

## ping

Teste si une machine répond sur le réseau.

```bash
ping 8.8.8.8
ping -c 4 google.com
```
- Sans option sous Linux : tourne sans fin (`Ctrl+C` pour arrêter).
- `-c 4` : (*count*) envoie seulement 4 paquets.

---

## ps

Liste les programmes (processus) en cours.

```bash
ps aux
ps aux | grep nginx
```
- `a` : les processus de tous les utilisateurs.
- `u` : affichage détaillé (utilisateur, CPU, mémoire).
- `x` : aussi ceux lancés hors d'un terminal (les services).
- La colonne **PID** donne le numéro à utiliser avec `kill`.

---

## pwd

Affiche le dossier où tu te trouves.

```bash
pwd
```

---

## rm

Supprime des fichiers ou des dossiers. **Pas de corbeille : c'est définitif.**

```bash
rm fichier.txt
rm -i fichier.txt
rm -r dossier/
rm -rf dossier/
```
- `-i` : demande confirmation pour chaque fichier.
- `-r` : (*récursif*) obligatoire pour supprimer un dossier.
- `-f` : (*force*) ne pose aucune question. À utiliser avec prudence.

---

## scp

Copie des fichiers entre deux machines via SSH.

```bash
scp fichier.txt alex@192.168.1.10:/home/alex/
scp alex@192.168.1.10:/var/log/syslog .
scp -r dossier/ alex@192.168.1.10:/tmp/
```
- `user@machine:/chemin` : l'emplacement sur la machine distante.
- `.` : le dossier courant.
- `-r` : copie un dossier entier.
- `-P 2222` : port SSH différent de 22 (`P` majuscule).

---

## ss

Affiche les connexions et les ports ouverts.

```bash
ss -tulpn
ss -tulpn | grep 80
```
- `-t` : connexions TCP. `-u` : connexions UDP.
- `-l` : (*listening*) seulement les ports en écoute.
- `-p` : affiche le programme qui utilise le port (avec `sudo`).
- `-n` : affiche les numéros de port (`80`) au lieu des noms (`http`).
- `-tulpn` = réflexe pour voir « qui écoute sur quel port ».

---

## ssh

Se connecte à une machine à distance.

```bash
ssh alex@192.168.1.10
ssh -p 2222 alex@192.168.1.10
ssh -i ~/.ssh/ma_cle alex@192.168.1.10
ssh-keygen -t ed25519
ssh-copy-id alex@192.168.1.10
```
- `-p 2222` : port différent de 22.
- `-i` : utilise une clé privée précise.
- `ssh-keygen -t ed25519` : crée une paire de clés SSH (type `ed25519`, recommandé).
- `ssh-copy-id` : envoie ta clé publique au serveur pour te connecter sans mot de passe.
- `exit` : quitte la machine distante.

---

## sudo

Lance une commande avec les droits administrateur (root).

```bash
sudo apt update
sudo -i
sudo -u www-data commande
```
- `sudo commande` : lance cette commande en tant que root.
- `-i` : ouvre un terminal root (`exit` pour en sortir).
- `-u user` : lance la commande en tant qu'un autre utilisateur.
- `sudo !!` : relance la commande précédente avec `sudo`.

---

## systemctl

Gère les services (démarrer, arrêter, activer au démarrage).

```bash
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable --now nginx
sudo systemctl disable nginx
systemctl list-units --type=service
```
- `status` : état du service (actif ou non, dernières lignes de log).
- `start` / `stop` / `restart` : démarre / arrête / redémarre.
- `reload` : relit la configuration sans couper le service.
- `enable` / `disable` : lance / ne lance plus le service au démarrage de la machine.
- `--now` : avec `enable`, démarre aussi le service tout de suite.
- `list-units --type=service` : liste les services.

---

## tail

Affiche la fin d'un fichier.

```bash
tail fichier.log
tail -n 50 fichier.log
tail -f /var/log/syslog
```
- Par défaut : les 10 dernières lignes.
- `-n 50` : les 50 dernières lignes.
- `-f` : (*follow*) suit le fichier en direct (`Ctrl+C` pour quitter). Idéal pour les logs.

---

## tar

Regroupe plusieurs fichiers en une archive (souvent compressée en `.tar.gz`).

```bash
tar -czvf sauvegarde.tar.gz dossier/
tar -xzvf sauvegarde.tar.gz
tar -xzvf sauvegarde.tar.gz -C /tmp/
tar -tzvf sauvegarde.tar.gz
```
- `-c` : (*create*) crée une archive.
- `-x` : (*extract*) extrait une archive.
- `-t` : liste le contenu sans extraire.
- `-z` : compresse / décompresse avec gzip (`.gz`).
- `-v` : (*verbose*) affiche les fichiers traités.
- `-f` : indique le nom de l'archive. **Toujours en dernier** avant le nom.
- `-C dossier` : extrait dans ce dossier.
- Astuce : **c**rée = `czvf`, e**x**trait = `xzvf`.

---

## top

Affiche en direct les programmes qui consomment le plus (CPU, mémoire).

```bash
top
```
- `M` : trie par mémoire. `P` : trie par CPU.
- `k` : tue un processus (demande son PID).
- `q` : quitte.
- `htop` : version plus lisible et colorée (à installer).

---

## touch

Crée un fichier vide (ou met à jour sa date s'il existe).

```bash
touch fichier.txt
```

---

## unzip

Extrait une archive `.zip`.

```bash
unzip archive.zip
unzip archive.zip -d /tmp/dossier
unzip -l archive.zip
```
- `-d dossier` : extrait dans ce dossier.
- `-l` : liste le contenu sans extraire.

---

## useradd

Crée un utilisateur.

```bash
sudo useradd -m -s /bin/bash alex
sudo useradd -m -G sudo,devs alex
```
- `-m` : crée son dossier personnel (`/home/alex`). **À toujours mettre.**
- `-s /bin/bash` : choisit son terminal (shell).
- `-G sudo,devs` : l'ajoute à ces groupes.
- Ensuite : `sudo passwd alex` pour lui donner un mot de passe.
- Sur Debian/Ubuntu, `sudo adduser alex` fait tout ça en posant des questions.

---

## userdel

Supprime un utilisateur.

```bash
sudo userdel alex
sudo userdel -r alex
```
- `-r` : supprime aussi son dossier personnel.

---

## usermod

Modifie un utilisateur.

```bash
sudo usermod -aG docker alex
sudo usermod -s /bin/bash alex
sudo usermod -L alex
```
- `-aG docker` : **ajoute** l'utilisateur au groupe `docker`.
  - `-a` (*append*) est **obligatoire** : sans lui, l'utilisateur est retiré de tous ses autres groupes.
  - Il faut se déconnecter / reconnecter pour que ça marche.
- `-s` : change son shell.
- `-L` / `-U` : (*lock* / *unlock*) bloque / débloque le compte.

---

## wget

Télécharge un fichier depuis une URL.

```bash
wget https://exemple.com/fichier.zip
wget -O nom.zip https://exemple.com/fichier.zip
```
- `-O nom` : choisit le nom du fichier téléchargé.
- `-c` : reprend un téléchargement interrompu.

---

## which

Indique où se trouve le programme d'une commande (et donc s'il est installé).

```bash
which python3
```
- Rien ne s'affiche : la commande n'est pas installée (ou pas dans le `PATH`).

---

## zip

Crée une archive `.zip`.

```bash
zip archive.zip fichier1 fichier2
zip -r archive.zip dossier/
```
- `-r` : (*récursif*) obligatoire pour mettre un dossier dans l'archive.

---

<!--
POUR AJOUTER UNE COMMANDE :
1. Copier le bloc modèle ci-dessous à sa place dans l'ordre alphabétique.
2. Ajouter le lien dans le Sommaire (en haut), lui aussi dans l'ordre.

## nom

Ce que fait la commande, en une phrase.

```bash
nom exemple
nom -o exemple
```
- `-o` : (*mot anglais*) ce que fait l'option.

---
-->
