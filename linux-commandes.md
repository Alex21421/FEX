# FEX : Commandes Linux de base

> **En une phrase :** les commandes Linux du quotidien, rangées par ordre alphabétique, avec leurs options les plus utiles.

**Rappels utiles**
- `fichier` / `dossier` / `user` dans les exemples : à remplacer par tes propres noms.
- Toute commande qui modifie le système (utilisateurs, services, disques…) se lance avec `sudo` devant.
- Les options se combinent : `ls -l -a -h` = `ls -lah`.
- Aide sur une commande : `man commande` ou `commande --help`.
- `|` (*pipe*) envoie le résultat d'une commande à la suivante : `ps aux | grep nginx`.
- `>` écrit le résultat dans un fichier (écrase), `>>` l'ajoute à la fin.
- `2>/dev/null` cache les messages d'erreur.

---

## Sommaire par thème

> Les fiches plus bas sont rangées par ordre alphabétique.

**Fichiers et dossiers** : [cat](#cat) · [cd](#cd) · [cp](#cp) · [diff](#diff) · [find](#find) · [head](#head) · [less](#less) · [ln](#ln) · [ls](#ls) · [mkdir](#mkdir) · [mv](#mv) · [pwd](#pwd) · [rm](#rm) · [tail](#tail) · [touch](#touch) · [which](#which)  
**Éditeurs de texte** : [nano](#nano) · [vim](#vim)  
**Traitement du texte** : [awk](#awk) · [echo](#echo) · [grep](#grep) · [sed](#sed) · [sort](#sort) · [tee](#tee) · [uniq](#uniq) · [wc](#wc) · [xargs](#xargs)  
**Archives et compression** : [gzip](#gzip) · [tar](#tar) · [unzip](#unzip) · [zip](#zip)  
**Utilisateurs, groupes et droits** : [chmod](#chmod) · [chown](#chown) · [groupadd](#groupadd) · [groupdel](#groupdel) · [groupmod](#groupmod) · [id](#id) · [passwd](#passwd) · [sudo](#sudo) · [useradd](#useradd) · [userdel](#userdel) · [usermod](#usermod) · [visudo](#visudo)  
**Paquets** : [apt](#apt) · [dnf](#dnf) · [dpkg](#dpkg)  
**Disques et stockage** : [blkid](#blkid) · [df](#df) · [du](#du) · [fdisk](#fdisk) · [lsblk](#lsblk) · [lvm](#lvm) · [mkfs](#mkfs) · [mount](#mount) · [umount](#umount)  
**Réseau** : [curl](#curl) · [dig](#dig) · [hostnamectl](#hostnamectl) · [ip](#ip) · [nc](#nc) · [nmcli](#nmcli) · [nslookup](#nslookup) · [ping](#ping) · [ss](#ss) · [traceroute](#traceroute) · [wget](#wget)  
**Accès à distance et transfert** : [rsync](#rsync) · [scp](#scp) · [ssh](#ssh) · [ssh-copy-id](#ssh-copy-id) · [ssh-keygen](#ssh-keygen)  
**Processus et ressources** : [free](#free) · [htop](#htop) · [kill](#kill) · [lsof](#lsof) · [nohup](#nohup) · [pkill](#pkill) · [ps](#ps) · [top](#top) · [uptime](#uptime)  
**Services, logs, démarrage et système** : [crontab](#crontab) · [dmesg](#dmesg) · [grub](#grub) · [journalctl](#journalctl) · [reboot](#reboot) · [shutdown](#shutdown) · [systemctl](#systemctl) · [timedatectl](#timedatectl) · [uname](#uname)  
**Sécurité et pare-feu** : [firewall-cmd](#firewall-cmd) · [ufw](#ufw)  
**Aide** : [man](#man)  

---

## apt

Installe, met à jour et supprime des logiciels (Debian, Ubuntu).

```bash
sudo apt update
sudo apt upgrade
sudo apt full-upgrade
sudo apt install nginx
sudo apt install -y nginx curl
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove
apt search nginx
apt show nginx
apt list --installed
apt list --upgradable
```
- `update` : récupère la liste des nouvelles versions. **À faire avant `install` ou `upgrade`.**
- `upgrade` : installe les mises à jour.
- `full-upgrade` : mises à jour qui peuvent aussi ajouter ou retirer des paquets.
- `install` : installe un ou plusieurs paquets.
- `-y` : (*yes*) répond « oui » tout seul aux questions.
- `remove` : désinstalle le logiciel (garde sa configuration).
- `purge` : désinstalle **et** supprime sa configuration.
- `autoremove` : supprime les paquets qui ne servent plus.
- `search` : cherche un paquet par mot-clé.
- `show` : description et version d'un paquet.
- `list --installed` / `--upgradable` : paquets installés / qui ont une mise à jour.
- `sudo apt clean` : vide le cache des paquets téléchargés.

---

## awk

Découpe chaque ligne en colonnes et en affiche certaines.

```bash
awk '{print $1}' fichier.txt
ps aux | awk '{print $2, $11}'
awk -F: '{print $1}' /etc/passwd
awk -F: '$3 >= 1000 {print $1}' /etc/passwd
df -h | awk 'NR>1 {print $5, $6}'
awk '{total += $1} END {print total}' nombres.txt
```
- `$1`, `$2`… : la 1re, 2e… colonne. `$0` : toute la ligne. `$NF` : la dernière colonne.
- Par défaut, les colonnes sont séparées par des espaces.
- `-F:` : (*field separator*) les colonnes sont séparées par `:` (ici les champs de `/etc/passwd`).
- `$3 >= 1000 {…}` : n'agit que sur les lignes où la condition est vraie (ici : les vrais utilisateurs).
- `NR>1` : (*number of record*) saute la première ligne (l'en-tête).
- `END {…}` : s'exécute à la fin, pratique pour afficher un total.

---

## blkid

Affiche l'UUID et le type des partitions.

```bash
sudo blkid
sudo blkid /dev/sdb1
```
- L'**UUID** est l'identifiant unique d'une partition. On l'utilise dans `/etc/fstab` car il ne change pas, contrairement à `/dev/sdb1`.
- `TYPE` : le système de fichiers (ext4, xfs, vfat…).

---

## cat

Affiche le contenu d'un fichier.

```bash
cat fichier.txt
cat -n fichier.txt
cat fichier1.txt fichier2.txt > tout.txt
```
- `-n` : numérote toutes les lignes.
- `-b` : numérote seulement les lignes non vides.
- `-A` : montre les caractères invisibles (fins de ligne `$`, tabulations `^I`). Utile pour trouver un espace en trop dans un fichier de config.
- Plusieurs fichiers + `>` : les colle bout à bout dans un nouveau fichier.

---

## cd

Change de dossier.

```bash
cd /var/log
cd ..
cd ../..
cd ~
cd -
```
- `/var/log` : chemin **absolu** (part de la racine `/`).
- `..` : remonte d'un dossier. `../..` : remonte de deux.
- `~` : va dans ton dossier personnel (`cd` tout court fait pareil).
- `-` : revient au dossier précédent.

---

## chmod

Change les droits d'un fichier (lire, écrire, exécuter).

```bash
chmod +x script.sh
chmod u+x,g-w,o-r fichier
chmod 755 script.sh
chmod 644 fichier.txt
chmod 600 ~/.ssh/id_ed25519
chmod -R 755 dossier/
```
- Avec des lettres :
  - `u` = propriétaire (*user*), `g` = groupe, `o` = les autres (*others*), `a` = tout le monde (*all*).
  - `+` ajoute un droit, `-` l'enlève, `=` le fixe exactement.
  - `r` = lire, `w` = écrire, `x` = exécuter.
  - `+x` tout seul : rend le fichier exécutable pour tout le monde.
- Avec des chiffres : propriétaire / groupe / autres. `4` = lire, `2` = écrire, `1` = exécuter, on les additionne.
  - `755` : le propriétaire fait tout, les autres lisent et exécutent (scripts, dossiers).
  - `644` : le propriétaire lit et écrit, les autres lisent seulement (fichiers classiques).
  - `600` : seul le propriétaire lit et écrit (clés SSH, fichiers de mots de passe).
- `-R` : (*récursif*) applique à tout le contenu du dossier.
- `-v` : (*verbose*) affiche chaque fichier modifié.

---

## chown

Change le propriétaire d'un fichier.

```bash
sudo chown alex fichier.txt
sudo chown alex:devs fichier.txt
sudo chown :devs fichier.txt
sudo chown -R www-data:www-data /var/www
```
- `alex` : nouveau propriétaire.
- `alex:devs` : nouveau propriétaire **et** nouveau groupe.
- `:devs` : change seulement le groupe.
- `-R` : applique à tout le contenu du dossier.
- `-v` : affiche chaque fichier modifié.

---

## cp

Copie des fichiers ou des dossiers.

```bash
cp fichier.txt copie.txt
cp fichier.txt /tmp/
cp -r dossier/ sauvegarde/
cp -i fichier.txt /tmp/
cp -a /etc/nginx /root/nginx-backup
```
- `-r` : (*récursif*) obligatoire pour copier un dossier.
- `-i` : (*interactive*) demande confirmation avant d'écraser un fichier.
- `-n` : (*no-clobber*) n'écrase jamais un fichier existant.
- `-u` : (*update*) copie seulement si la source est plus récente.
- `-p` : garde les droits, le propriétaire et les dates d'origine.
- `-a` : (*archive*) = `-r` + `-p` + liens gardés. Le meilleur choix pour une sauvegarde.
- `-v` : affiche chaque fichier copié.

---

## crontab

Programme des tâches automatiques (tous les jours, toutes les heures…).

```bash
crontab -e
crontab -l
crontab -r
sudo crontab -u alex -l
```
- `-e` : (*edit*) modifie tes tâches programmées.
- `-l` : (*list*) affiche tes tâches.
- `-r` : (*remove*) supprime **toutes** tes tâches. Attention, pas de confirmation.
- `-u alex` : agit sur les tâches d'un autre utilisateur.
- Format d'une ligne : `minute heure jour mois jour_semaine commande`

```
# min heure jour mois jour_sem  commande
30   2     *    *    *         /home/alex/sauvegarde.sh
*/5  *     *    *    *         /usr/local/bin/check.sh
0    8     *    *    1-5       echo "bonjour" >> /tmp/log.txt
@reboot                        /home/alex/demarrage.sh
```
- `*` : tous (toutes les heures, tous les jours…).
- `*/5` : toutes les 5 unités (ici toutes les 5 minutes).
- `1-5` : du lundi au vendredi (`0` ou `7` = dimanche).
- `@reboot` : à chaque démarrage. Aussi `@daily`, `@hourly`, `@weekly`.
- Mets toujours des **chemins complets** dans les commandes.
- Site pratique pour vérifier une ligne : crontab.guru.

---

## curl

Envoie une requête vers une URL (tester un site, une API, télécharger).

```bash
curl https://exemple.com
curl -I https://exemple.com
curl -o page.html https://exemple.com
curl -O https://exemple.com/fichier.zip
curl -L https://exemple.com
curl -X POST -H "Content-Type: application/json" -d '{"nom":"test"}' https://api.exemple.com
curl -u admin:motdepasse https://exemple.com/api
curl -s -w "%{http_code}\n" -o /dev/null https://exemple.com
```
- `-I` : affiche seulement les en-têtes (pratique pour voir le code 200, 404…).
- `-i` : affiche les en-têtes **et** le contenu.
- `-o fichier` : enregistre le résultat dans ce fichier.
- `-O` : enregistre avec le nom d'origine du fichier.
- `-L` : suit les redirections (sinon tu restes sur une page « 301 Moved »).
- `-X POST` : choisit la méthode HTTP (`GET` par défaut, aussi `PUT`, `DELETE`…).
- `-H "..."` : ajoute un en-tête (type de contenu, jeton d'accès…).
- `-d '...'` : envoie des données (passe automatiquement en `POST`).
- `-u user:mdp` : se connecte avec un identifiant et un mot de passe.
- `-s` : (*silent*) n'affiche pas la barre de progression.
- `-v` : (*verbose*) affiche tout l'échange. Idéal pour déboguer.
- `-w "%{http_code}"` : affiche seulement le code de réponse. Avec `-o /dev/null`, le contenu est jeté.
- `-k` : ignore les erreurs de certificat SSL (pour tester seulement).
- `--max-time 10` : abandonne après 10 secondes.

---

## df

Affiche la place libre sur les disques.

```bash
df -h
df -h /
df -hT
df -i
```
- `-h` : (*human*) tailles lisibles (Go, Mo).
- `/` : affiche seulement le disque qui contient ce dossier.
- `-T` : ajoute le type de système de fichiers (ext4, xfs…).
- `-i` : affiche les **inodes** (nombre de fichiers possibles). Un disque peut être « plein » à cause de trop de petits fichiers alors qu'il reste de la place.
- Regarde la colonne **Use%** : au-dessus de 90 %, il faut faire de la place.

---

## diff

Compare deux fichiers et montre les différences.

```bash
diff fichier1.txt fichier2.txt
diff -u ancien.conf nouveau.conf
diff -y fichier1.txt fichier2.txt
diff -r dossier1/ dossier2/
diff -q fichier1.txt fichier2.txt
```
- Sans option : `<` = ligne du 1er fichier, `>` = ligne du 2e.
- `-u` : (*unified*) format le plus lisible, `-` = ligne enlevée, `+` = ligne ajoutée.
- `-y` : affiche les deux fichiers côte à côte.
- `-r` : compare deux dossiers entiers.
- `-q` : (*quiet*) dit seulement si les fichiers sont différents.
- `-i` : ignore les majuscules. `-w` : ignore les espaces.

---

## dig

Interroge un serveur DNS (quelle IP pour quel nom).

```bash
dig google.com
dig +short google.com
dig google.com MX
dig @8.8.8.8 google.com
dig -x 8.8.8.8
```
- `+short` : affiche seulement la réponse (l'adresse IP).
- `MX` : type d'enregistrement voulu (`A` = IPv4 par défaut, `AAAA` = IPv6, `MX` = mail, `NS` = serveurs DNS, `TXT`, `CNAME`).
- `@8.8.8.8` : interroge ce serveur DNS précis au lieu de celui de la machine.
- `-x` : recherche inverse, le nom qui correspond à une IP.
- Installer : paquet `dnsutils` (Debian/Ubuntu) ou `bind-utils` (Red Hat).

---

## dmesg

Affiche les messages du noyau (matériel, disques, USB, pilotes).

```bash
sudo dmesg
sudo dmesg -T
sudo dmesg -T | tail -n 20
sudo dmesg -w
sudo dmesg -l err,warn
```
- `-T` : affiche l'heure lisible au lieu d'un compteur en secondes.
- `-w` : (*wait*) suit les nouveaux messages en direct (brancher une clé USB pour voir).
- `-l err,warn` : (*level*) seulement les erreurs et les avertissements.
- `-H` : affichage lisible et coloré, page par page.
- Utile quand un disque, une carte réseau ou une clé USB ne marche pas.

---

## dnf

Installe, met à jour et supprime des logiciels (Red Hat, Rocky, Alma, Fedora).

```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf install nginx
sudo dnf install -y nginx curl
sudo dnf remove nginx
sudo dnf autoremove
dnf search nginx
dnf info nginx
dnf list installed
dnf provides /usr/bin/dig
sudo dnf history
```
- `check-update` : liste les mises à jour disponibles.
- `upgrade` : installe les mises à jour (`update` fait pareil).
- `install` / `remove` : installe / désinstalle.
- `-y` : répond « oui » tout seul.
- `autoremove` : supprime les paquets qui ne servent plus.
- `search` / `info` : cherche un paquet / affiche sa description.
- `list installed` : paquets installés.
- `provides` : quel paquet fournit ce fichier ou cette commande.
- `history` : historique des installations (`dnf history undo 5` annule l'opération n° 5).
- `yum` : l'ancien nom, les options sont les mêmes.

---

## dpkg

Installe et gère les paquets `.deb` un par un (Debian, Ubuntu). C'est l'outil sur lequel `apt` s'appuie.

```bash
sudo dpkg -i paquet.deb
sudo apt install -f
sudo dpkg -r nginx
sudo dpkg -P nginx
dpkg -l
dpkg -l | grep nginx
dpkg -L nginx
dpkg -S /usr/sbin/nginx
dpkg -s nginx
sudo dpkg --configure -a
```
- `-i` : (*install*) installe un fichier `.deb` téléchargé.
- `apt install -f` : (*fix*) installe les dépendances qui manquent après un `dpkg -i` en erreur.
- `-r` : (*remove*) désinstalle le paquet (garde sa configuration).
- `-P` : (*purge*) désinstalle **et** supprime sa configuration.
- `-l` : (*list*) liste les paquets installés. `ii` au début de la ligne = bien installé.
- `-L nom` : liste les fichiers installés par ce paquet.
- `-S /chemin` : (*search*) quel paquet a installé ce fichier.
- `-s nom` : (*status*) état et version du paquet.
- `--configure -a` : termine les installations interrompues. Le réflexe quand `apt` dit « dpkg was interrupted ».

---

## du

Affiche la place prise par un dossier.

```bash
du -sh /var/log
du -h --max-depth=1 /var
du -sh * | sort -h
du -ah /var/log | sort -rh | head -n 10
```
- `-s` : (*summary*) donne seulement le total.
- `-h` : tailles lisibles.
- `-a` : (*all*) affiche aussi les fichiers, pas seulement les dossiers.
- `--max-depth=1` (ou `-d 1`) : détaille seulement le premier niveau de sous-dossiers.
- `--exclude="*.log"` : ne compte pas ces fichiers.
- `| sort -h` : trie du plus petit au plus gros (`-rh` : du plus gros au plus petit).
- `| head -n 10` : garde les 10 premiers. La dernière ligne d'exemple donne donc les 10 plus gros éléments.

---

## echo

Affiche un texte, ou l'écrit dans un fichier.

```bash
echo "Bonjour"
echo $HOME
echo "ligne" > fichier.txt
echo "ligne" >> fichier.txt
echo -e "ligne 1\nligne 2"
echo $?
```
- `$HOME` : affiche la valeur d'une variable.
- `>` : écrit dans le fichier (**écrase** le contenu).
- `>>` : ajoute à la fin du fichier.
- `-e` : comprend les caractères spéciaux (`\n` = retour à la ligne, `\t` = tabulation).
- `-n` : ne va pas à la ligne à la fin.
- `$?` : affiche le code de retour de la dernière commande (`0` = tout s'est bien passé).

---

## fdisk

Crée, supprime et affiche les partitions d'un disque.

```bash
sudo fdisk -l
sudo fdisk -l /dev/sdb
sudo fdisk /dev/sdb
```
- `-l` : (*list*) affiche les disques et leurs partitions.
- `fdisk /dev/sdb` : ouvre le menu pour modifier le disque. Touches du menu :
  - `p` : affiche les partitions.
  - `n` : crée une nouvelle partition.
  - `d` : supprime une partition.
  - `t` : change le type de partition.
  - `g` : crée une table de partitions GPT (disque neuf).
  - `w` : (*write*) enregistre et quitte. **Rien n'est modifié avant `w`.**
  - `q` : quitte sans rien enregistrer.
- **Vérifie bien le nom du disque** avec `lsblk` avant : une erreur efface des données.
- Ensuite : formater avec `mkfs`, puis monter avec `mount`.

---

## find

Cherche des fichiers.

```bash
find /home -name "*.log"
find . -iname "readme*"
find . -type d -name "config"
find /var -size +100M
find /tmp -mtime +7
find / -user alex
find /var/log -name "*.log" -mtime +30 -delete
find . -name "*.sh" -exec chmod +x {} \;
```
- `/home`, `.` : où chercher (`.` = dossier courant).
- `-name` : par nom (les `*` remplacent n'importe quels caractères, mets des guillemets).
- `-iname` : par nom, en ignorant les majuscules.
- `-type f` / `-type d` / `-type l` : seulement les fichiers / les dossiers / les liens.
- `-size +100M` : plus gros que 100 Mo (`-size -1k` : plus petit que 1 Ko ; unités `k`, `M`, `G`).
- `-mtime +7` : modifiés il y a plus de 7 jours (`-7` : il y a moins de 7 jours).
- `-mmin -30` : modifiés il y a moins de 30 minutes.
- `-user alex` : appartenant à cet utilisateur.
- `-perm 777` : avec exactement ces droits.
- `-maxdepth 2` : ne descend pas à plus de 2 niveaux de dossiers.
- `-empty` : fichiers ou dossiers vides.
- `-delete` : supprime ce qui est trouvé. **Teste d'abord sans `-delete`.**
- `-exec commande {} \;` : lance une commande sur chaque résultat (`{}` = le fichier trouvé).
- `2>/dev/null` à la fin : cache les messages « Permission non accordée ».

---

## firewall-cmd

Gère le pare-feu firewalld (Red Hat, Rocky, Alma, Fedora).

```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --get-services
```
- `--state` : le pare-feu tourne-t-il ?
- `--list-all` : affiche les règles actives (services et ports ouverts).
- `--add-service=http` : ouvre un service connu (`http`, `https`, `ssh`…).
- `--add-port=8080/tcp` : ouvre un port précis.
- `--remove-service` / `--remove-port` : referme.
- `--permanent` : garde la règle après redémarrage. **Sans lui, la règle disparaît au prochain reboot.**
- `--reload` : applique les règles `--permanent`. **À faire après chaque modification permanente.**
- `--zone=public` : agit sur une zone précise (`public` par défaut).
- `--get-services` : liste les noms de services connus.

---

## free

Affiche la mémoire vive (RAM) utilisée et libre.

```bash
free -h
free -h -s 2
```
- `-h` : tailles lisibles.
- `-m` / `-g` : affiche en Mo / en Go.
- `-s 2` : rafraîchit toutes les 2 secondes (`Ctrl+C` pour arrêter).
- Regarde la colonne **available** : c'est la mémoire vraiment disponible.
- La ligne **Swap** : mémoire de secours sur le disque. Si elle est très utilisée, la machine manque de RAM.

---

## grep

Cherche un mot dans un fichier ou dans le résultat d'une commande.

```bash
grep "error" /var/log/syslog
grep -i "error" fichier.log
grep -rn "password" /etc/
grep -v "^#" /etc/ssh/sshd_config
grep -c "404" access.log
grep -l "listen 80" /etc/nginx/sites-enabled/*
grep -w "root" /etc/passwd
grep -E "error|warning" fichier.log
grep -C 3 "error" fichier.log
ps aux | grep nginx
cat /etc/passwd | grep -c "/bin/bash"
```
- `-i` : ignore les majuscules/minuscules.
- `-r` : cherche dans tous les fichiers d'un dossier.
- `-n` : affiche le numéro de ligne.
- `-v` : affiche les lignes qui **ne** contiennent **pas** le mot. Avec `"^#"`, cache les lignes de commentaire.
- `-c` : (*count*) compte les lignes trouvées au lieu de les afficher.
- `-l` : affiche seulement le nom des fichiers qui contiennent le mot.
- `-w` : cherche le mot entier (`grep -w "art"` ne trouve pas « partie »).
- `-E` : permet plusieurs mots avec `|` (« error **ou** warning »).
- `-A 3` / `-B 3` / `-C 3` : affiche aussi 3 lignes après / avant / autour de chaque résultat.
- `-o` : affiche seulement le morceau trouvé, pas toute la ligne.
- `--color` : surligne le mot trouvé.
- `^mot` : lignes qui **commencent** par mot. `mot$` : lignes qui **finissent** par mot.
- `| grep` : filtre le résultat d'une autre commande (`ps aux | grep nginx` : seulement les lignes sur nginx).

---

## groupadd

Crée un groupe.

```bash
sudo groupadd devs
sudo groupadd -g 1500 devs
sudo groupadd -r monservice
```
- `-g 1500` : choisit le numéro (GID) du groupe.
- `-r` : crée un groupe système (pour un service, pas pour des personnes).
- Les groupes sont listés dans `/etc/group`.

---

## groupdel

Supprime un groupe.

```bash
sudo groupdel devs
```
- Impossible si c'est le groupe principal d'un utilisateur : change d'abord son groupe avec `usermod -g`.

---

## groupmod

Modifie un groupe.

```bash
sudo groupmod -n developpeurs devs
sudo groupmod -g 1600 devs
```
- `-n nouveau_nom` : renomme le groupe `devs` en `developpeurs`.
- `-g 1600` : change le numéro (GID) du groupe.
- Pour ajouter quelqu'un dans un groupe, c'est `usermod -aG` (ou `gpasswd -a alex devs`).
- Pour retirer quelqu'un d'un groupe : `sudo gpasswd -d alex devs`.

---

## grub

GRUB est le programme qui démarre Linux : c'est lui qui affiche le menu au démarrage et qui lance le système.

**Le fichier à modifier : `/etc/default/grub`**

```bash
sudo nano /etc/default/grub
```
```
GRUB_TIMEOUT=5
GRUB_DEFAULT=0
GRUB_CMDLINE_LINUX="quiet"
```
- `GRUB_TIMEOUT=5` : le menu reste affiché 5 secondes (`0` : démarre tout de suite, `-1` : attend sans fin).
- `GRUB_DEFAULT=0` : système lancé par défaut (`0` = la 1re ligne du menu). `saved` : reprend le dernier choix (avec `GRUB_SAVEDEFAULT=true`).
- `GRUB_CMDLINE_LINUX="..."` : options données au noyau Linux à chaque démarrage (`quiet` : moins de messages).
- `GRUB_TIMEOUT_STYLE=menu` : force l'affichage du menu (`hidden` : le cache).
- **Ne jamais modifier `/boot/grub/grub.cfg` à la main** : il est régénéré par les commandes ci-dessous.

**Appliquer les changements** (obligatoire après chaque modification)

| Action | Debian / Ubuntu | Red Hat / Rocky / Alma |
|---|---|---|
| Régénérer la config | `sudo update-grub` | `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` |
| Même chose (forme longue) | `sudo grub-mkconfig -o /boot/grub/grub.cfg` | ‑ |
| Réinstaller GRUB sur un disque | `sudo grub-install /dev/sda` | `sudo grub2-install /dev/sda` |

- `update-grub` : raccourci de `grub-mkconfig -o /boot/grub/grub.cfg`.
- `-o fichier` : (*output*) fichier de configuration à écrire.
- `grub-install /dev/sda` : remet GRUB sur le **disque** (pas une partition : `sda`, pas `sda1`). Utile après une réparation ou un changement de disque.
- Sur Red Hat, `sudo grubby --default-kernel` affiche le noyau lancé par défaut, et `sudo grubby --update-kernel=ALL --args="option"` ajoute une option au noyau.

---

## gzip

Compresse un fichier (crée un `.gz`).

```bash
gzip fichier.log
gzip -d fichier.log.gz
gzip -k fichier.log
gzip -9 fichier.log
gzip -l fichier.log.gz
zcat fichier.log.gz
```
- Sans option : remplace `fichier.log` par `fichier.log.gz`.
- `-d` : (*decompress*) décompresse (comme `gunzip`).
- `-k` : (*keep*) garde aussi le fichier d'origine.
- `-r` : compresse chaque fichier d'un dossier (un `.gz` par fichier ; pour un seul fichier d'archive, utilise `tar`).
- `-1` à `-9` : niveau de compression (`-1` rapide, `-9` plus petit mais plus lent).
- `-l` : affiche la taille avant / après compression.
- `-v` : affiche le pourcentage gagné.
- `zcat` / `zgrep` / `zless` : lisent ou cherchent dans un `.gz` sans le décompresser.

---

## head

Affiche le début d'un fichier.

```bash
head fichier.txt
head -n 20 fichier.txt
head -n -5 fichier.txt
head -c 100 fichier.txt
```
- Par défaut : les 10 premières lignes.
- `-n 20` : les 20 premières lignes (aussi `head -20`).
- `-n -5` : tout **sauf** les 5 dernières lignes.
- `-c 100` : les 100 premiers caractères (octets).

---

## hostnamectl

Affiche ou change le nom de la machine.

```bash
hostnamectl
sudo hostnamectl set-hostname serveur-web01
```
- Sans option : nom, système, version du noyau, machine virtuelle ou non.
- `set-hostname nom` : change le nom de la machine (définitif).
- Pense à mettre aussi le nouveau nom dans `/etc/hosts`.
- `hostname -I` : affiche juste les adresses IP de la machine.

---

## htop

Comme `top`, en plus lisible et en couleurs (CPU, mémoire, processus en direct).

```bash
htop
htop -u alex
htop -p 1234
```
- `-u alex` : seulement les processus de cet utilisateur.
- `-p 1234` : seulement ce processus.
- Touches :
  - `F3` ou `/` : chercher un processus.
  - `F4` ou `\` : filtrer.
  - `F5` ou `t` : vue en arbre (qui a lancé qui).
  - `F6` : choisir la colonne de tri.
  - `F9` ou `k` : tuer le processus sélectionné.
  - `Espace` : sélectionner plusieurs processus.
  - `F10` ou `q` : quitter.
- Installer : `sudo apt install htop` ou `sudo dnf install htop`.

---

## id

Affiche ton identifiant et tes groupes (ou ceux d'un autre utilisateur).

```bash
id
id alex
id -u
id -Gn alex
```
- `uid` = numéro de l'utilisateur (`0` = root), `gid` = son groupe principal, `groups` = tous ses groupes.
- `-u` : affiche seulement le numéro de l'utilisateur.
- `-g` : seulement le numéro du groupe principal.
- `-G` : les numéros de tous ses groupes. Avec `-n` (`-Gn`) : leurs noms.
- `whoami` : affiche juste ton nom d'utilisateur.

---

## ip

Affiche et règle le réseau.

```bash
ip a
ip -br a
ip -4 a
ip r
ip link
sudo ip link set eth0 up
sudo ip addr add 192.168.1.50/24 dev eth0
sudo ip addr del 192.168.1.50/24 dev eth0
sudo ip route add default via 192.168.1.1
ip neigh
```
- `a` : (*address*) les cartes réseau et leurs adresses IP.
- `-br` : (*brief*) affichage court, une ligne par carte. Le plus lisible.
- `-4` / `-6` : seulement les adresses IPv4 / IPv6.
- `r` : (*route*) les routes, dont la passerelle par défaut (`default via …`).
- `link` : les cartes réseau, leur état (UP/DOWN) et leur adresse MAC.
- `link set eth0 up` / `down` : active / désactive la carte `eth0`.
- `addr add` / `addr del` : ajoute / retire une adresse IP (temporaire : perdue au redémarrage).
- `route add default via` : définit la passerelle par défaut (temporaire aussi).
- `neigh` : (*neighbour*) la table ARP, les machines vues sur le réseau local.

---

## journalctl

Lit les journaux (logs) du système et des services.

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -xe
journalctl -u nginx -n 50 --no-pager
journalctl --since "1 hour ago"
journalctl --since "2026-11-30 08:00" --until "2026-11-30 12:00"
journalctl -b
journalctl -b -1
journalctl -p err
journalctl -k
journalctl --disk-usage
sudo journalctl --vacuum-time=7d
```
- `-u nginx` : (*unit*) seulement les logs du service `nginx`.
- `-f` : (*follow*) affiche les nouveaux logs en direct (`Ctrl+C` pour quitter).
- `-x` : ajoute des explications. `-e` : va directement à la fin. `-xe` = réflexe après une erreur.
- `-n 50` : les 50 dernières lignes.
- `--no-pager` : affiche tout d'un coup, sans passer par `less`.
- `-r` : (*reverse*) les plus récents en premier.
- `--since` / `--until` : depuis / jusqu'à une date ou une durée (`"yesterday"`, `"10 min ago"`…).
- `-b` : depuis le dernier démarrage. `-b -1` : le démarrage d'avant (utile après un plantage).
- `-p err` : (*priority*) seulement les erreurs et pire (`warning`, `crit`… existent aussi).
- `-k` : seulement les messages du noyau (matériel, disques, pilotes).
- `--disk-usage` : place prise par les logs.
- `--vacuum-time=7d` : supprime les logs de plus de 7 jours (`--vacuum-size=500M` : garde 500 Mo maximum).

---

## kill

Arrête un programme grâce à son numéro (PID, trouvé avec `ps`).

```bash
kill 1234
kill -9 1234
kill -HUP 1234
kill -l
killall firefox
```
- Sans option : envoie le signal `15` (TERM), qui demande poliment au programme de s'arrêter.
- `-9` (KILL) : force l'arrêt immédiat. À utiliser seulement si le programme ne répond plus.
- `-HUP` (ou `-1`) : demande au programme de relire sa configuration.
- `-l` : liste tous les signaux.
- `killall nom` : arrête tous les programmes qui ont ce nom exact.
- Pour arrêter par nom sans connaître le PID : voir `pkill`.

---

## less

Lit un long fichier page par page.

```bash
less /var/log/syslog
less -N fichier.txt
less +F /var/log/syslog
journalctl | less
```
- `-N` : affiche les numéros de ligne.
- `-S` : ne coupe pas les longues lignes (on défile à droite avec les flèches).
- `+F` : suit le fichier en direct comme `tail -f` (`Ctrl+C` pour revenir au mode normal).
- Dans `less` :
  - `Espace` / `b` : page suivante / précédente.
  - `/mot` : cherche vers le bas (`n` : suivant, `N` : précédent). `?mot` : cherche vers le haut.
  - `G` : va à la fin. `g` : revient au début.
  - `q` : quitte.

---

## ln

Crée un lien (raccourci) vers un fichier ou un dossier.

```bash
ln -s /chemin/vers/original raccourci
ln -sf /nouvelle/cible raccourci
sudo ln -s /etc/nginx/sites-available/monsite /etc/nginx/sites-enabled/
ln original lien_dur
```
- `-s` : (*symbolic*) crée un lien symbolique, le raccourci classique. On l'utilise presque toujours.
- `-f` : (*force*) remplace le lien s'il existe déjà.
- Sans `-s` : lien « dur », une deuxième entrée vers le même fichier (rare).
- `ls -l` montre la cible d'un lien : `raccourci -> /chemin/vers/original`.
- `unlink raccourci` (ou `rm raccourci`) : supprime le lien, pas l'original.

---

## ls

Liste le contenu d'un dossier.

```bash
ls
ls -l
ls -lah /etc
ls -lt
ls -ltr
ls -lS
ls -d */
ls -1
```
- `-l` : affichage détaillé (droits, propriétaire, taille, date).
- `-a` : (*all*) montre aussi les fichiers cachés (ceux qui commencent par `.`).
- `-A` : comme `-a`, sans `.` et `..`.
- `-h` : tailles lisibles (avec `-l`).
- `-t` : trie par date, le plus récent en premier.
- `-r` : (*reverse*) inverse le tri. `-ltr` : le plus récent **en bas**, pratique pour les logs.
- `-S` : trie par taille, le plus gros en premier.
- `-R` : affiche aussi le contenu des sous-dossiers.
- `-d */` : liste seulement les dossiers.
- `-1` : un nom par ligne.
- `-i` : affiche le numéro d'inode.
- `--color=auto` : couleurs (dossiers en bleu, exécutables en vert…).

---

## lsblk

Liste les disques et leurs partitions.

```bash
lsblk
lsblk -f
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
lsblk -d
```
- `-f` : ajoute le système de fichiers (ext4, xfs…), l'UUID et le point de montage.
- `-o` : choisit les colonnes à afficher.
- `-d` : seulement les disques, sans les partitions.
- `-p` : affiche le chemin complet (`/dev/sda1` au lieu de `sda1`).
- Colonne **TYPE** : `disk` = disque, `part` = partition, `lvm` = volume logique.

---

## lsof

Liste les fichiers ouverts, et par qui (*list open files*).

```bash
sudo lsof -i :80
sudo lsof -i -P -n
sudo lsof -u alex
sudo lsof /var/log/syslog
sudo lsof +D /mnt/usb
sudo lsof -p 1234
```
- `-i :80` : quel programme utilise le port 80.
- `-i` : toutes les connexions réseau. `-P` : numéros de port, `-n` : adresses IP (plus rapide).
- `-u alex` : fichiers ouverts par cet utilisateur.
- `/chemin/fichier` : qui utilise ce fichier.
- `+D dossier` : qui utilise quelque chose dans ce dossier. Pratique quand `umount` dit « target is busy ».
- `-p 1234` : fichiers ouverts par ce processus.

---

## lvm

Les commandes `pv*`, `vg*` et `lv*` gèrent LVM : on regroupe des disques et on y découpe des volumes qu'on peut agrandir sans arrêter la machine.

**Les 3 étages**
- **PV** (*Physical Volume*) : un disque ou une partition préparé pour LVM (`/dev/sdb`).
- **VG** (*Volume Group*) : un « réservoir » qui regroupe un ou plusieurs PV (`vg_data`).
- **LV** (*Logical Volume*) : un morceau du VG, qu'on formate et qu'on monte comme une partition (`/dev/vg_data/lv_web`).

```
disques (PV)  ──▶  réservoir (VG)  ──▶  volumes (LV)  ──▶  mkfs + mount
```

**Les mêmes verbes pour les 3** : on met `pv`, `vg` ou `lv` devant.

| Verbe | Ce qu'il fait | pv | vg | lv |
|---|---|---|---|---|
| `create` | crée | `pvcreate` | `vgcreate` | `lvcreate` |
| `s` | liste courte (un par ligne) | `pvs` | `vgs` | `lvs` |
| `display` | détails complets | `pvdisplay` | `vgdisplay` | `lvdisplay` |
| `extend` | agrandit | ‑ | `vgextend` (ajoute un PV) | `lvextend` |
| `reduce` | réduit | ‑ | `vgreduce` (retire un PV) | `lvreduce` |
| `resize` | change la taille | `pvresize` (disque agrandi) | ‑ | `lvresize` |
| `remove` | supprime | `pvremove` | `vgremove` | `lvremove` |

**Déroulé type : nouveau disque `/dev/sdb` → dossier `/data`**

```bash
sudo pvcreate /dev/sdb
sudo vgcreate vg_data /dev/sdb
sudo lvcreate -n lv_web -L 20G vg_data
sudo mkfs.ext4 /dev/vg_data/lv_web
sudo mkdir /data
sudo mount /dev/vg_data/lv_web /data
```
- `vgcreate vg_data /dev/sdb` : crée le VG `vg_data` avec ce disque (on peut en mettre plusieurs).
- `-n lv_web` : (*name*) nom du LV.
- `-L 20G` : taille fixe. `-l 100%FREE` : toute la place libre du VG.
- Pour le monter au démarrage : l'ajouter dans `/etc/fstab` (voir `mount`).

**Agrandir un volume**

```bash
sudo vgs
sudo lvextend -r -L +10G /dev/vg_data/lv_web
sudo lvextend -r -l +100%FREE /dev/vg_data/lv_web
```
- `vgs` : vérifie d'abord la place libre dans le VG (colonne `VFree`).
- `-L +10G` : ajoute 10 Go (sans `+` : taille finale).
- `-r` : (*resizefs*) agrandit aussi le système de fichiers. **Sans lui, la place ajoutée n'est pas visible dans `df -h`.**
- Plus de place dans le VG ? Ajoute un disque : `sudo pvcreate /dev/sdc` puis `sudo vgextend vg_data /dev/sdc`.
- Réduire un LV est risqué (perte de données possible, impossible en xfs) : sauvegarde avant.

---

## man

Affiche le manuel d'une commande.

```bash
man ls
man 5 passwd
man -k disque
```
- Se lit comme `less` : `/mot` pour chercher, `q` pour quitter.
- `5` : choisit la section du manuel (`1` = commandes, `5` = fichiers de config, `8` = commandes admin). `man 5 passwd` explique le fichier `/etc/passwd`, pas la commande.
- `-k mot` : cherche les commandes qui parlent de ce mot (comme `apropos`).
- `-f commande` : donne la description en une ligne (comme `whatis`).

---

## mkdir

Crée un dossier.

```bash
mkdir projet
mkdir dossier1 dossier2 dossier3
mkdir -p projet/src/images
mkdir -m 700 prive
mkdir -p projet/{src,docs,tests}
```
- Plusieurs noms : crée plusieurs dossiers d'un coup.
- `-p` : crée aussi les dossiers parents s'ils n'existent pas (et pas d'erreur si le dossier existe déjà).
- `-m 700` : crée le dossier avec ces droits (voir `chmod`).
- `-v` : affiche chaque dossier créé.
- `{src,docs,tests}` : crée les trois sous-dossiers en une commande.

---

## mkfs

Formate une partition (crée un système de fichiers). **Efface tout ce qu'elle contient.**

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.ext4 -L donnees /dev/sdb1
sudo mkfs.xfs /dev/sdb1
sudo mkfs.vfat -F 32 /dev/sdc1
```
- `mkfs.ext4` : format standard Linux (Debian, Ubuntu).
- `mkfs.xfs` : format par défaut sur Red Hat / Rocky.
- `mkfs.vfat -F 32` : format FAT32, lisible par Windows et Mac (clés USB).
- `-L nom` : (*label*) donne un nom à la partition.
- `-f` (avec xfs) : force si la partition était déjà formatée.
- **Vérifie bien le nom de la partition** avec `lsblk` avant.

---

## mount

Monte une partition (la rend accessible dans un dossier).

```bash
mount
findmnt
sudo mount /dev/sdb1 /mnt/donnees
sudo mount -t vfat /dev/sdc1 /mnt/usb
sudo mount -o ro /dev/sdb1 /mnt/donnees
sudo mount -o remount,rw /
sudo mount -a
```
- Sans option : liste ce qui est monté (`findmnt` fait pareil, en plus lisible).
- `/dev/sdb1 /mnt/donnees` : la partition, puis le dossier où la voir (il doit exister : `mkdir`).
- `-t vfat` : précise le type de système de fichiers (souvent deviné tout seul).
- `-o ro` : (*read only*) lecture seule. `rw` : lecture et écriture.
- `-o remount,rw` : remonte une partition déjà montée avec d'autres options.
- `-a` : monte tout ce qui est dans `/etc/fstab`. **Pour tester ce fichier avant de redémarrer.**

**Le fichier `/etc/fstab`** : les partitions à monter automatiquement au démarrage, une par ligne.

```
# partition                                  dossier        type  options   dump  ordre
UUID=1234abcd-12ab-34cd-56ef-1234567890ab    /mnt/donnees   ext4  defaults  0     2
```
- `UUID=…` : l'identifiant de la partition (trouvé avec `blkid`), plus sûr que `/dev/sdb1`.
- `defaults` : options standard. Ajoute `nofail` pour que la machine démarre même si le disque est absent.
- `0` : pas de sauvegarde `dump` (toujours 0).
- `2` : ordre de vérification au démarrage (`1` = partition `/`, `2` = les autres, `0` = jamais).
- **Une erreur dans fstab peut empêcher la machine de démarrer** : toujours tester avec `sudo mount -a` après modification.

---

## mv

Déplace ou renomme un fichier ou un dossier.

```bash
mv ancien.txt nouveau.txt
mv fichier.txt /tmp/
mv *.log archives/
mv -i fichier.txt /tmp/
mv -n fichier.txt /tmp/
```
- Même dossier : renomme. Autre dossier : déplace.
- Pas besoin de `-r` pour un dossier.
- `*.log` : déplace tous les fichiers qui finissent par `.log`.
- `-i` : demande confirmation avant d'écraser.
- `-n` : n'écrase jamais un fichier existant.
- `-u` : déplace seulement si la source est plus récente.
- `-b` : (*backup*) garde une copie du fichier écrasé (avec un `~` à la fin).
- `-v` : affiche chaque fichier déplacé.

---

## nano

Éditeur de texte simple dans le terminal.

```bash
nano fichier.txt
sudo nano /etc/hosts
nano -l fichier.txt
nano +25 fichier.txt
```
- `-l` : affiche les numéros de ligne.
- `+25` : ouvre directement à la ligne 25 (utile quand une erreur cite un numéro de ligne).
- `-B` : garde une copie de sauvegarde à l'enregistrement.
- Raccourcis (`^` = `Ctrl`, `M-` = `Alt`) :
  - `Ctrl+O` puis `Entrée` : enregistre.
  - `Ctrl+X` : quitte (propose d'enregistrer si besoin).
  - `Ctrl+W` : cherche un mot. `Alt+W` : occurrence suivante.
  - `Ctrl+\` : chercher et remplacer.
  - `Ctrl+K` / `Ctrl+U` : coupe / colle une ligne.
  - `Ctrl+_` : aller à une ligne précise.
  - `Alt+U` : annuler.

---

## nc

Netcat : teste si un port est ouvert, envoie ou reçoit des données brutes.

```bash
nc -zv 192.168.1.10 22
nc -zv 192.168.1.10 20-25
nc -zv -w 3 192.168.1.10 443
nc -l 1234
nc 192.168.1.10 1234
```
- `-z` : teste seulement si le port répond, sans envoyer de données.
- `-v` : (*verbose*) affiche le résultat (`succeeded` = ouvert).
- `20-25` : teste une plage de ports.
- `-w 3` : abandonne après 3 secondes.
- `-u` : utilise UDP au lieu de TCP.
- `-l 1234` : (*listen*) écoute sur le port 1234. Depuis une autre machine, `nc ip 1234` s'y connecte et ce que tu tapes passe de l'une à l'autre (pratique pour tester un pare-feu).

---

## nmcli

Gère le réseau avec NetworkManager (connexions, IP, Wi-Fi).

```bash
nmcli device status
nmcli connection show
nmcli connection show "eth0"
sudo nmcli connection modify "eth0" ipv4.method manual ipv4.addresses 192.168.1.50/24 ipv4.gateway 192.168.1.1 ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli connection modify "eth0" ipv4.method auto
sudo nmcli connection up "eth0"
sudo nmcli connection down "eth0"
nmcli device wifi list
sudo nmcli device wifi connect "MonWifi" password "motdepasse"
```
- `device status` (ou `d`) : les cartes réseau et leur état.
- `connection show` (ou `con show`) : les connexions enregistrées. Avec un nom : tous ses réglages.
- `connection modify` : change une connexion (définitif, contrairement à `ip`).
  - `ipv4.method manual` : IP fixe. `auto` : IP par DHCP.
  - `ipv4.addresses` : l'IP et le masque (`/24` = 255.255.255.0).
  - `ipv4.gateway` : la passerelle. `ipv4.dns` : les serveurs DNS.
- `connection up` / `down` : active / désactive. **À faire après un `modify` pour l'appliquer.**
- `device wifi list` / `connect` : liste les Wi-Fi / s'y connecte.
- `nmtui` : la même chose avec un menu simple dans le terminal.

---

## nohup

Lance une commande qui continue même après avoir fermé le terminal ou la session SSH.

```bash
nohup ./script.sh &
nohup ./script.sh > sortie.log 2>&1 &
```
- `&` à la fin : lance la commande en arrière-plan (tu récupères la main tout de suite).
- Sans redirection, ce que la commande affiche part dans `nohup.out`.
- `> sortie.log 2>&1` : envoie l'affichage et les erreurs dans `sortie.log`.
- `jobs` : liste les commandes en arrière-plan. `fg` : en ramène une au premier plan.
- Pour un programme qui doit toujours tourner, préfère un service `systemctl`.

---

## nslookup

Interroge un serveur DNS (plus simple que `dig`, existe aussi sous Windows).

```bash
nslookup google.com
nslookup google.com 8.8.8.8
nslookup -type=MX google.com
nslookup 8.8.8.8
```
- `google.com` : donne l'adresse IP de ce nom.
- `8.8.8.8` en 2e : interroge ce serveur DNS précis.
- `-type=MX` : type d'enregistrement voulu (`A`, `AAAA`, `MX`, `NS`, `TXT`…).
- Une IP seule : recherche inverse (le nom de cette IP).

---

## passwd

Change un mot de passe.

```bash
passwd
sudo passwd alex
sudo passwd -l alex
sudo passwd -e alex
sudo passwd -S alex
```
- Sans nom : change **ton** mot de passe.
- `alex` : change le mot de passe de cet utilisateur.
- `-l` / `-u` : (*lock* / *unlock*) bloque / débloque le compte.
- `-e` : (*expire*) oblige l'utilisateur à changer son mot de passe à la prochaine connexion.
- `-d` : supprime le mot de passe (connexion sans mot de passe, à éviter).
- `-S` : (*status*) état du compte (`P` = mot de passe actif, `L` = bloqué).

---

## ping

Teste si une machine répond sur le réseau.

```bash
ping 8.8.8.8
ping -c 4 google.com
ping -c 4 -i 0.5 192.168.1.1
ping -W 2 -c 1 192.168.1.10
```
- Sans option sous Linux : tourne sans fin (`Ctrl+C` pour arrêter et voir le résumé).
- `-c 4` : (*count*) envoie seulement 4 paquets.
- `-i 0.5` : (*interval*) un paquet toutes les 0,5 seconde (1 seconde par défaut).
- `-W 2` : attend 2 secondes maximum une réponse.
- `-s 1400` : taille des paquets (pour tester les problèmes de MTU).
- `-4` / `-6` : force IPv4 / IPv6.
- Si `8.8.8.8` répond mais pas `google.com` : le problème vient du DNS.

---

## pkill

Arrête des programmes par leur nom (sans chercher le PID).

```bash
pkill firefox
pkill -9 firefox
pkill -u alex
pkill -f "python script.py"
pgrep -a nginx
```
- `nom` : arrête tous les programmes dont le nom contient ce mot. **Attention aux noms trop courts.**
- `-9` : force l'arrêt.
- `-u alex` : arrête tous les programmes de cet utilisateur.
- `-f` : cherche dans toute la ligne de commande, pas seulement le nom.
- `pgrep` : trouve les PID sans rien arrêter. `-a` : affiche aussi la commande. À utiliser **avant** `pkill` pour vérifier.

---

## ps

Liste les programmes (processus) en cours.

```bash
ps aux
ps aux | grep nginx
ps aux --sort=-%mem | head
ps -ef
ps -ef --forest
ps -u alex
ps -p 1234 -o pid,user,%cpu,%mem,cmd
```
- `a` : les processus de tous les utilisateurs.
- `u` : affichage détaillé (utilisateur, CPU, mémoire).
- `x` : aussi ceux lancés hors d'un terminal (les services).
- `-e` : tous les processus. `-f` : format complet (avec le PID du parent, `PPID`).
- `--forest` : affiche l'arbre des processus (qui a lancé qui).
- `--sort=-%mem` : trie par mémoire, le plus gros en premier (`-%cpu` : par CPU).
- `-u alex` : seulement les processus de cet utilisateur.
- `-p 1234` : seulement ce processus.
- `-o ...` : choisit les colonnes à afficher.
- La colonne **PID** donne le numéro à utiliser avec `kill`.

---

## pwd

Affiche le dossier où tu te trouves.

```bash
pwd
pwd -P
```
- `-P` : affiche le vrai chemin, si tu es passé par un lien symbolique.

---

## reboot

Redémarre la machine.

```bash
sudo reboot
sudo reboot -f
```
- `-f` : (*force*) redémarre tout de suite, sans arrêter proprement les services. Seulement si la machine est bloquée.
- Équivaut à `sudo systemctl reboot` ou `sudo shutdown -r now`.
- En SSH, la connexion se coupe : attends une minute puis reconnecte-toi.

---

## rm

Supprime des fichiers ou des dossiers. **Pas de corbeille : c'est définitif.**

```bash
rm fichier.txt
rm *.tmp
rm -i fichier.txt
rm -I *.log
rm -r dossier/
rm -rf dossier/
rmdir dossier_vide/
```
- `*.tmp` : supprime tous les fichiers qui finissent par `.tmp`. Vérifie d'abord avec `ls *.tmp`.
- `-i` : demande confirmation pour chaque fichier.
- `-I` : demande une seule confirmation s'il y a plus de 3 fichiers.
- `-r` : (*récursif*) obligatoire pour supprimer un dossier.
- `-f` : (*force*) ne pose aucune question et ignore les fichiers absents. À utiliser avec prudence.
- `-v` : affiche chaque fichier supprimé.
- `rmdir` : supprime un dossier seulement s'il est vide (plus sûr).
- **Jamais** `rm -rf /` ni `rm -rf *` sans être sûr du dossier où tu es (`pwd`).

---

## rsync

Copie et synchronise des fichiers (en local ou entre machines), en ne copiant que ce qui a changé.

```bash
rsync -av dossier/ /sauvegarde/dossier/
rsync -avz dossier/ alex@192.168.1.10:/sauvegarde/
rsync -avz alex@192.168.1.10:/var/www/ ./www/
rsync -av --delete dossier/ /sauvegarde/dossier/
rsync -av --exclude="*.log" dossier/ /sauvegarde/
rsync -avn --delete dossier/ /sauvegarde/
rsync -avP -e "ssh -p 2222" gros.iso alex@192.168.1.10:~
```
- `-a` : (*archive*) copie les sous-dossiers et garde droits, dates et liens. **Toujours le mettre.**
- `-v` : affiche les fichiers copiés.
- `-z` : compresse pendant le transfert (utile vers une autre machine).
- `--delete` : supprime dans la destination ce qui n'existe plus dans la source (copie miroir).
- `--exclude="..."` : ne copie pas ces fichiers.
- `-n` : (*dry-run*) simulation, montre ce qui serait fait sans rien faire. **À faire avant un `--delete`.**
- `-P` : affiche la progression et reprend un transfert interrompu.
- `-e "ssh -p 2222"` : passe par SSH sur un autre port.
- **Le `/` à la fin de la source compte** : `dossier/` copie le **contenu**, `dossier` copie le dossier lui-même.

---

## scp

Copie des fichiers entre deux machines via SSH.

```bash
scp fichier.txt alex@192.168.1.10:/home/alex/
scp alex@192.168.1.10:/var/log/syslog .
scp -r dossier/ alex@192.168.1.10:/tmp/
scp -P 2222 -i ~/.ssh/ma_cle fichier.txt alex@192.168.1.10:~
```
- `user@machine:/chemin` : l'emplacement sur la machine distante (`~` = son dossier personnel).
- `.` : le dossier courant.
- `-r` : copie un dossier entier.
- `-P 2222` : port SSH différent de 22 (`P` **majuscule**, contrairement à `ssh -p`).
- `-i` : utilise une clé privée précise.
- `-p` : garde les dates et les droits d'origine.
- `-C` : compresse pendant le transfert (plus rapide sur une connexion lente).
- `-l 1000` : limite la vitesse (en Kbit/s).
- Pour de gros dossiers ou des synchronisations régulières : préfère `rsync`.

---

## sed

Modifie du texte dans un fichier ou un flux (surtout : chercher et remplacer).

```bash
sed 's/ancien/nouveau/' fichier.txt
sed 's/ancien/nouveau/g' fichier.txt
sed -i 's/ancien/nouveau/g' fichier.txt
sed -i.bak 's/Port 22/Port 2222/' /etc/ssh/sshd_config
sed -n '10,20p' fichier.txt
sed '/^#/d' fichier.conf
sed -i '5d' fichier.txt
```
- `s/ancien/nouveau/` : remplace la 1re occurrence de chaque ligne.
- `g` à la fin : (*global*) remplace **toutes** les occurrences.
- Sans `-i` : affiche le résultat à l'écran, **le fichier n'est pas modifié**. Pratique pour tester.
- `-i` : (*in-place*) modifie directement le fichier.
- `-i.bak` : modifie et garde une copie de l'original (`fichier.bak`).
- `-n '10,20p'` : affiche seulement les lignes 10 à 20.
- `/^#/d` : supprime les lignes qui commencent par `#` (commentaires).
- `5d` : supprime la ligne 5.
- `s/…/…/I` : ignore les majuscules.

---

## shutdown

Éteint ou redémarre la machine, tout de suite ou plus tard.

```bash
sudo shutdown now
sudo shutdown -h +10
sudo shutdown -r now
sudo shutdown -r 22:00 "Maintenance ce soir"
sudo shutdown -c
```
- `now` : tout de suite.
- `-h` : (*halt*) éteint (c'est le choix par défaut).
- `-r` : (*reboot*) redémarre.
- `+10` : dans 10 minutes. `22:00` : à cette heure.
- `"message"` : prévient les utilisateurs connectés.
- `-c` : (*cancel*) annule un arrêt programmé.
- `sudo poweroff` : éteint tout de suite.

---

## sort

Trie les lignes d'un fichier ou d'un résultat.

```bash
sort noms.txt
sort -r noms.txt
sort -n nombres.txt
sort -h tailles.txt
sort -u noms.txt
sort -t: -k3 -n /etc/passwd
du -sh * | sort -rh
```
- Sans option : ordre alphabétique.
- `-r` : (*reverse*) ordre inverse.
- `-n` : (*numeric*) trie des nombres (sinon `10` passe avant `9`).
- `-h` : (*human*) trie des tailles comme `2K`, `1G`, `500M`.
- `-u` : (*unique*) supprime les doublons.
- `-k3` : trie selon la 3e colonne.
- `-t:` : les colonnes sont séparées par `:`.
- `-f` : ignore les majuscules.
- `-o fichier` : enregistre le résultat dans ce fichier (peut être le même que l'entrée).

---

## ss

Affiche les connexions et les ports ouverts.

```bash
ss -tulpn
ss -tulpn | grep :80
ss -tn
ss -s
ss -tn state established
```
- `-t` : connexions TCP. `-u` : connexions UDP.
- `-l` : (*listening*) seulement les ports en écoute.
- `-a` : (*all*) en écoute **et** connexions établies.
- `-p` : affiche le programme qui utilise le port (avec `sudo`).
- `-n` : affiche les numéros de port (`80`) au lieu des noms (`http`).
- `-s` : (*summary*) résumé : nombre de connexions par type.
- `state established` : seulement les connexions actives.
- `-tulpn` = réflexe pour voir « qui écoute sur quel port ».
- Adresse `0.0.0.0:80` : écoute sur toutes les cartes réseau. `127.0.0.1:80` : seulement en local.

---

## ssh

Se connecte à une machine à distance.

```bash
ssh alex@192.168.1.10
ssh -p 2222 alex@192.168.1.10
ssh -i ~/.ssh/ma_cle alex@192.168.1.10
ssh alex@192.168.1.10 "df -h"
ssh -L 8080:localhost:80 alex@192.168.1.10
ssh -J alex@rebond alex@serveur-interne
ssh -v alex@192.168.1.10
```
- `-p 2222` : port différent de 22.
- `-i` : utilise une clé privée précise.
- `"df -h"` à la fin : lance cette commande sur la machine distante et revient.
- `-L 8080:localhost:80` : (*tunnel*) ton port 8080 mène au port 80 du serveur. Ouvre `http://localhost:8080` dans ton navigateur.
- `-J` : (*jump*) passe par une machine de rebond pour atteindre un serveur interne.
- `-v` : affiche les détails de la connexion. Pour comprendre pourquoi ça ne marche pas (`-vvv` : encore plus).
- `-X` : affiche les fenêtres graphiques du serveur sur ton écran.
- `~/.ssh/config` : fichier pour enregistrer des raccourcis (nom, IP, port, clé) et taper juste `ssh monserveur`.
- `exit` (ou `Ctrl+D`) : quitte la machine distante.
- Connexion par clé : voir `ssh-keygen` puis `ssh-copy-id`.

---

## ssh-copy-id

Envoie ta clé publique SSH sur un serveur, pour t'y connecter sans mot de passe.

```bash
ssh-copy-id alex@192.168.1.10
ssh-copy-id -i ~/.ssh/ma_cle.pub alex@192.168.1.10
ssh-copy-id -p 2222 alex@192.168.1.10
```
- Demande le mot de passe une dernière fois, puis ajoute ta clé dans `~/.ssh/authorized_keys` sur le serveur.
- `-i` : choisit la clé à envoyer (sinon la clé par défaut).
- `-p 2222` : port SSH différent de 22.
- À faire après `ssh-keygen`.

---

## ssh-keygen

Crée une paire de clés SSH (une privée, une publique).

```bash
ssh-keygen -t ed25519
ssh-keygen -t ed25519 -C "alex@pc-bureau"
ssh-keygen -t ed25519 -f ~/.ssh/serveur_web
ssh-keygen -t rsa -b 4096
ssh-keygen -p -f ~/.ssh/id_ed25519
ssh-keygen -R 192.168.1.10
```
- `-t ed25519` : type de clé. `ed25519` est le plus recommandé.
- `-t rsa -b 4096` : clé RSA de 4096 bits, pour les vieux serveurs.
- `-C "..."` : (*comment*) une étiquette pour reconnaître la clé.
- `-f chemin` : (*file*) choisit le nom du fichier de la clé.
- `-p` : change la phrase de passe d'une clé existante.
- `-R ip` : supprime un serveur de `known_hosts`. Utile après l'erreur « REMOTE HOST IDENTIFICATION HAS CHANGED » (serveur réinstallé).
- Résultat : `id_ed25519` (privée, **ne jamais la donner**) et `id_ed25519.pub` (publique, à mettre sur les serveurs).

---

## sudo

Lance une commande avec les droits administrateur (root).

```bash
sudo apt update
sudo -i
sudo -u www-data commande
sudo -l
sudo -k
sudo !!
```
- `sudo commande` : lance cette commande en tant que root.
- `-i` : ouvre un terminal root (`exit` pour en sortir).
- `-s` : ouvre un terminal root en restant dans ton dossier actuel.
- `-u user` : lance la commande en tant qu'un autre utilisateur.
- `-l` : liste ce que tu as le droit de faire avec `sudo`.
- `-k` : oublie le mot de passe tapé (il sera redemandé la prochaine fois).
- `sudo !!` : relance la commande précédente avec `sudo`.
- Pour donner `sudo` à quelqu'un : `sudo usermod -aG sudo alex` (Debian/Ubuntu) ou `-aG wheel` (Red Hat/Rocky).
- Pour régler finement les droits sudo : voir `visudo`.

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
systemctl is-active nginx
systemctl is-enabled nginx
systemctl list-units --type=service
systemctl list-units --type=service --state=running
systemctl --failed
sudo systemctl daemon-reload
sudo systemctl mask nginx
```
- `status` : état du service (actif ou non, dernières lignes de log).
- `start` / `stop` / `restart` : démarre / arrête / redémarre.
- `reload` : relit la configuration sans couper le service.
- `enable` / `disable` : lance / ne lance plus le service au démarrage de la machine.
- `--now` : avec `enable` ou `disable`, démarre ou arrête aussi le service tout de suite.
- `is-active` / `is-enabled` : répond juste `active` / `enabled` ou non (pratique dans un script).
- `list-units --type=service` : liste les services. `--state=running` : seulement ceux qui tournent.
- `list-unit-files --type=service` : tous les services installés, avec leur état au démarrage.
- `--failed` : seulement les services en erreur.
- `daemon-reload` : à faire après avoir modifié un fichier `.service`.
- `mask` / `unmask` : empêche complètement / autorise à nouveau le démarrage du service.
- `cat nginx` : affiche le fichier de configuration du service.
- `reboot` / `poweroff` : redémarre / éteint la machine (voir aussi `reboot` et `shutdown`).

---

## tail

Affiche la fin d'un fichier.

```bash
tail fichier.log
tail -n 50 fichier.log
tail -n +10 fichier.log
tail -f /var/log/syslog
tail -F /var/log/nginx/access.log
tail -f fichier.log | grep error
```
- Par défaut : les 10 dernières lignes.
- `-n 50` : les 50 dernières lignes (aussi `tail -50`).
- `-n +10` : tout à partir de la ligne 10.
- `-f` : (*follow*) suit le fichier en direct (`Ctrl+C` pour quitter). Idéal pour les logs.
- `-F` : comme `-f`, mais continue même si le fichier est remplacé (rotation des logs).
- `| grep error` : en direct, n'affiche que les lignes avec « error ».
- Plusieurs fichiers : `tail -f fichier1.log fichier2.log` les suit en même temps.

---

## tar

Regroupe plusieurs fichiers en une archive (souvent compressée en `.tar.gz`).

```bash
tar -czvf sauvegarde.tar.gz dossier/
tar -xzvf sauvegarde.tar.gz
tar -xzvf sauvegarde.tar.gz -C /tmp/
tar -tzvf sauvegarde.tar.gz
tar -xzvf sauvegarde.tar.gz dossier/fichier.txt
tar -czvf sauvegarde.tar.gz --exclude="*.log" dossier/
tar -cjvf sauvegarde.tar.bz2 dossier/
tar -xf archive.tar.xz
```
- `-c` : (*create*) crée une archive.
- `-x` : (*extract*) extrait une archive.
- `-t` : liste le contenu sans extraire.
- `-z` : compresse / décompresse avec gzip (`.tar.gz` ou `.tgz`).
- `-j` : avec bzip2 (`.tar.bz2`). `-J` : avec xz (`.tar.xz`, plus petit).
- `-v` : (*verbose*) affiche les fichiers traités.
- `-f` : indique le nom de l'archive. **Toujours en dernier** avant le nom.
- `-C dossier` : extrait dans ce dossier.
- `-p` : garde les droits d'origine des fichiers.
- `--exclude="..."` : ne met pas ces fichiers dans l'archive.
- Un nom de fichier après l'archive : extrait seulement ce fichier.
- Pour extraire, `tar -xf` suffit souvent : tar devine le type de compression tout seul.
- Astuce : **c**rée = `czvf`, e**x**trait = `xzvf`, lis**t**e = `tzvf`.

---

## tee

Affiche le résultat à l'écran **et** l'écrit dans un fichier en même temps.

```bash
ls -l | tee liste.txt
./script.sh | tee -a journal.log
echo "192.168.1.10 serveur" | sudo tee -a /etc/hosts
```
- Sans option : écrase le fichier.
- `-a` : (*append*) ajoute à la fin du fichier.
- `sudo tee` : pour écrire dans un fichier protégé. `sudo echo "…" > /etc/hosts` ne marche pas, `echo "…" | sudo tee -a /etc/hosts` oui.
- `> /dev/null` à la fin : n'affiche rien à l'écran.

---

## timedatectl

Affiche ou règle la date, l'heure et le fuseau horaire.

```bash
timedatectl
timedatectl list-timezones | grep Paris
sudo timedatectl set-timezone Europe/Paris
sudo timedatectl set-ntp true
sudo timedatectl set-time "2026-11-30 14:00:00"
```
- Sans option : heure locale, heure UTC, fuseau horaire et synchronisation.
- `list-timezones` : liste les fuseaux horaires.
- `set-timezone` : change le fuseau horaire.
- `set-ntp true` : synchronise l'heure automatiquement sur Internet (recommandé).
- `set-time` : règle l'heure à la main (il faut `set-ntp false` avant).
- `System clock synchronized: yes` : l'heure est bonne.

---

## top

Affiche en direct les programmes qui consomment le plus (CPU, mémoire).

```bash
top
top -u alex
top -p 1234
top -d 5
top -b -n 1 > etat.txt
```
- `-u alex` : seulement les processus de cet utilisateur.
- `-p 1234` : seulement ce processus.
- `-d 5` : rafraîchit toutes les 5 secondes (3 par défaut).
- `-b -n 1` : (*batch*) une seule capture, enregistrable dans un fichier.
- Touches dans `top` :
  - `M` : trie par mémoire. `P` : trie par CPU. `T` : par temps d'exécution.
  - `1` : affiche chaque cœur du processeur.
  - `c` : affiche la commande complète.
  - `k` : tue un processus (demande son PID).
  - `q` : quitte.
- En haut, **load average** : charge moyenne sur 1, 5 et 15 min. Au-dessus du nombre de cœurs, la machine est surchargée.
- Version plus lisible : voir `htop`.

---

## touch

Crée un fichier vide (ou met à jour sa date s'il existe).

```bash
touch fichier.txt
touch fichier1 fichier2 fichier3
touch -c fichier.txt
touch -d "2026-01-01 12:00" fichier.txt
```
- Plusieurs noms : crée plusieurs fichiers d'un coup.
- `-c` : ne crée pas le fichier s'il n'existe pas (met juste la date à jour).
- `-d "date"` : met cette date au lieu de maintenant.
- `-r autre_fichier` : copie la date d'un autre fichier.

---

## traceroute

Montre le chemin (les routeurs) entre ta machine et une destination.

```bash
traceroute google.com
traceroute -n 8.8.8.8
traceroute -m 15 google.com
traceroute -T -p 443 exemple.com
```
- Chaque ligne = un routeur traversé, avec le temps de réponse.
- `* * *` : ce routeur ne répond pas (pas forcément une panne).
- `-n` : affiche les IP sans chercher les noms (plus rapide).
- `-m 15` : (*max hops*) s'arrête après 15 routeurs.
- `-T -p 443` : utilise TCP sur le port 443 (passe mieux les pare-feu).
- `tracepath` : version qui ne demande pas `sudo`. `mtr` : version en direct.
- Sous Windows : `tracert`.

---

## ufw

Gère le pare-feu simplement (Ubuntu, Debian).

```bash
sudo ufw status verbose
sudo ufw allow ssh
sudo ufw enable
sudo ufw allow 80/tcp
sudo ufw allow from 192.168.1.0/24 to any port 22
sudo ufw deny 3306
sudo ufw status numbered
sudo ufw delete 3
sudo ufw disable
```
- `status` : pare-feu actif ou non, et ses règles. `verbose` : plus de détails.
- `allow ssh` / `allow 80/tcp` : ouvre un service ou un port.
- **Autorise `ssh` AVANT `enable`**, sinon tu perds ta connexion SSH.
- `enable` / `disable` : active / désactive le pare-feu.
- `from 192.168.1.0/24 to any port 22` : ouvre seulement pour ce réseau.
- `deny` : bloque.
- `status numbered` : règles numérotées. `delete 3` : supprime la règle n° 3.
- `default deny incoming` : bloque tout ce qui entre par défaut (réglage habituel).

---

## umount

Démonte une partition (avant de débrancher un disque ou une clé).

```bash
sudo umount /mnt/usb
sudo umount /dev/sdc1
sudo umount -l /mnt/usb
```
- On peut donner le dossier ou la partition. Attention : `umount`, pas « unmount ».
- Erreur « target is busy » : un programme ou un terminal utilise le dossier. Sors-en (`cd ~`) et vérifie avec `lsof +D /mnt/usb`.
- `-l` : (*lazy*) démonte dès que le dossier n'est plus utilisé.
- `-f` : force (surtout pour un partage réseau qui ne répond plus).

---

## uname

Affiche des informations sur le système et le noyau.

```bash
uname -a
uname -r
uname -m
cat /etc/os-release
```
- `-a` : (*all*) toutes les informations.
- `-r` : (*release*) version du noyau Linux.
- `-m` : architecture du processeur (`x86_64`, `aarch64` = ARM).
- `-n` : nom de la machine.
- Pour la distribution et sa version (Ubuntu 24.04, Rocky 9…) : `cat /etc/os-release`.

---

## uniq

Supprime ou compte les lignes en double **qui se suivent**.

```bash
sort fichier.txt | uniq
sort fichier.txt | uniq -c
sort fichier.txt | uniq -c | sort -rn
sort fichier.txt | uniq -d
```
- Les doublons doivent être côte à côte : on met presque toujours `sort` avant.
- `-c` : (*count*) affiche combien de fois chaque ligne apparaît.
- `-c | sort -rn` : classement du plus fréquent au moins fréquent (ex. : IP qui reviennent le plus dans un log).
- `-d` : affiche seulement les lignes en double.
- `-u` : affiche seulement les lignes uniques.
- `-i` : ignore les majuscules.

---

## unzip

Extrait une archive `.zip`.

```bash
unzip archive.zip
unzip archive.zip -d /tmp/dossier
unzip -l archive.zip
unzip -o archive.zip
unzip archive.zip fichier.txt
unzip -q archive.zip
```
- `-d dossier` : extrait dans ce dossier.
- `-l` : liste le contenu sans extraire.
- `-o` : (*overwrite*) écrase les fichiers existants sans demander.
- `-n` : n'écrase jamais les fichiers existants.
- Un nom de fichier après l'archive : extrait seulement ce fichier.
- `-q` : (*quiet*) n'affiche rien.
- `-P motdepasse` : archive protégée par mot de passe.

---

## uptime

Affiche depuis combien de temps la machine tourne et sa charge.

```bash
uptime
uptime -p
uptime -s
```
- `up 12 days` : allumée depuis 12 jours.
- `load average` : charge moyenne sur 1, 5 et 15 minutes. Au-dessus du nombre de cœurs (`nproc`), la machine est surchargée.
- `-p` : (*pretty*) durée seule, en clair.
- `-s` : (*since*) date et heure du démarrage.

---

## useradd

Crée un utilisateur.

```bash
sudo useradd -m -s /bin/bash alex
sudo useradd -m -G sudo,devs alex
sudo useradd -m -c "Alex Martin" -e 2026-12-31 alex
sudo useradd -r -s /usr/sbin/nologin monservice
```
- `-m` : crée son dossier personnel (`/home/alex`). **À toujours mettre.**
- `-s /bin/bash` : choisit son terminal (shell).
- `-G sudo,devs` : l'ajoute à ces groupes (groupes secondaires).
- `-g devs` : choisit son groupe **principal**.
- `-c "..."` : (*comment*) son nom complet ou une description.
- `-d /chemin` : choisit un autre dossier personnel que `/home/nom`.
- `-u 1500` : choisit son numéro (UID).
- `-e 2026-12-31` : (*expire*) le compte se bloque à cette date (stagiaire, prestataire…).
- `-r` : crée un compte système (pour un service). Avec `-s /usr/sbin/nologin` : personne ne peut s'y connecter.
- Ensuite : `sudo passwd alex` pour lui donner un mot de passe.
- Sur Debian/Ubuntu, `sudo adduser alex` fait tout ça en posant des questions.
- Les utilisateurs sont listés dans `/etc/passwd`.

---

## userdel

Supprime un utilisateur.

```bash
sudo userdel alex
sudo userdel -r alex
sudo userdel -f alex
```
- `-r` : supprime aussi son dossier personnel et sa boîte mail.
- `-f` : (*force*) supprime même si l'utilisateur est connecté.
- Avant de supprimer : `sudo pkill -u alex` arrête ses programmes en cours.

---

## usermod

Modifie un utilisateur.

```bash
sudo usermod -aG docker alex
sudo usermod -g devs alex
sudo usermod -s /bin/bash alex
sudo usermod -l alexandre alex
sudo usermod -d /home/alexandre -m alexandre
sudo usermod -L alex
sudo usermod -e 2026-12-31 alex
```
- `-aG docker` : **ajoute** l'utilisateur au groupe `docker`.
  - `-a` (*append*) est **obligatoire** : sans lui, l'utilisateur est retiré de tous ses autres groupes.
  - Il faut se déconnecter / reconnecter pour que ça marche.
- `-g devs` : change son groupe **principal**.
- `-s` : change son shell.
- `-l nouveau` : (*login*) renomme l'utilisateur.
- `-d /chemin -m` : change son dossier personnel. `-m` déplace aussi les fichiers dedans.
- `-c "..."` : change son nom complet ou sa description.
- `-L` / `-U` : (*lock* / *unlock*) bloque / débloque le compte.
- `-e date` : date à laquelle le compte se bloque (`-e ""` : enlève la date).

---

## vim

Éditeur de texte puissant, présent sur presque tous les serveurs.

```bash
vim fichier.txt
vim +25 fichier.txt
vimdiff fichier1 fichier2
```
- `+25` : ouvre à la ligne 25.
- Il y a deux modes :
  - **Normal** (au démarrage) : on navigue et on donne des commandes.
  - **Insertion** : on tape du texte. `i` pour y entrer, `Échap` pour en sortir.
- Commandes (en mode normal) :
  - `:w` : enregistre. `:q` : quitte. `:wq` (ou `:x`) : enregistre et quitte.
  - `:q!` : quitte **sans** enregistrer. Le réflexe quand on est perdu : `Échap` puis `:q!`.
  - `/mot` : cherche (`n` : suivant).
  - `dd` : supprime la ligne. `yy` : copie la ligne. `p` : colle.
  - `u` : annule. `Ctrl+R` : refait.
  - `gg` : début du fichier. `G` : fin. `:25` : ligne 25.
  - `:%s/ancien/nouveau/g` : remplace partout.
  - `:set number` : affiche les numéros de ligne.
- `vimdiff` : compare deux fichiers côte à côte.

---

## visudo

Modifie la configuration de `sudo` sans risque d'erreur.

```bash
sudo visudo
sudo visudo -f /etc/sudoers.d/devs
sudo visudo -c
```
- Vérifie le fichier avant d'enregistrer. **Ne jamais modifier `/etc/sudoers` directement** : une erreur peut bloquer `sudo` pour tout le monde.
- `-f fichier` : modifie un fichier à part dans `/etc/sudoers.d/` (plus propre).
- `-c` : (*check*) vérifie qu'il n'y a pas d'erreur.
- Exemples de lignes :

```
alex   ALL=(ALL:ALL) ALL
%devs  ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
```
- `alex ALL=(ALL:ALL) ALL` : alex peut tout faire avec sudo.
- `%devs` : le `%` désigne un groupe.
- `NOPASSWD:` : sans demander le mot de passe, seulement pour la commande indiquée.

---

## wc

Compte les lignes, les mots ou les caractères.

```bash
wc fichier.txt
wc -l fichier.txt
ls | wc -l
grep "error" fichier.log | wc -l
```
- Sans option : lignes, mots, octets.
- `-l` : (*lines*) seulement le nombre de lignes. Le plus utilisé.
- `-w` : (*words*) nombre de mots.
- `-c` : nombre d'octets. `-m` : nombre de caractères.
- `ls | wc -l` : combien de fichiers dans le dossier.

---

## wget

Télécharge un fichier depuis une URL.

```bash
wget https://exemple.com/fichier.zip
wget -O nom.zip https://exemple.com/fichier.zip
wget -P /tmp/ https://exemple.com/fichier.zip
wget -c https://exemple.com/gros-fichier.iso
wget -q https://exemple.com/fichier.zip
wget -i liste.txt
wget -r -np https://exemple.com/docs/
```
- `-O nom` : choisit le nom du fichier téléchargé (`-O -` : affiche le contenu au lieu de l'enregistrer).
- `-P dossier` : enregistre dans ce dossier.
- `-c` : reprend un téléchargement interrompu.
- `-q` : (*quiet*) n'affiche rien.
- `-b` : télécharge en arrière-plan (le suivi s'écrit dans `wget-log`).
- `-i liste.txt` : télécharge toutes les URL écrites dans ce fichier (une par ligne).
- `-r` : télécharge tout un site ou un dossier. `-np` (*no-parent*) : sans remonter au-dessus.
- `--limit-rate=1m` : limite la vitesse à 1 Mo/s.
- `--no-check-certificate` : ignore les erreurs de certificat SSL (pour tester seulement).

---

## which

Indique où se trouve le programme d'une commande (et donc s'il est installé).

```bash
which python3
which -a python3
```
- Rien ne s'affiche : la commande n'est pas installée (ou pas dans le `PATH`).
- `-a` : affiche toutes les versions trouvées, pas seulement la première.
- `type commande` : dit aussi si c'est un alias ou une commande intégrée au shell (comme `cd`).

---

## xargs

Prend le résultat d'une commande et le donne comme arguments à une autre.

```bash
find . -name "*.tmp" | xargs rm
find . -name "*.log" -print0 | xargs -0 rm
cat serveurs.txt | xargs -I {} ping -c 1 {}
find . -name "*.txt" | xargs -p rm
```
- `find … | xargs rm` : supprime tous les fichiers trouvés.
- `-0` avec `find -print0` : fonctionne même avec des espaces dans les noms. **À préférer.**
- `-I {}` : place chaque élément à l'endroit de `{}`.
- `-n 1` : lance la commande une fois par élément.
- `-p` : (*prompt*) demande confirmation avant chaque commande.
- `-t` : affiche chaque commande avant de la lancer.

---

## zip

Crée une archive `.zip`.

```bash
zip archive.zip fichier1 fichier2
zip -r archive.zip dossier/
zip -r archive.zip dossier/ -x "*.log"
zip -u archive.zip nouveau.txt
zip -e -r secret.zip dossier/
zip -9 -r archive.zip dossier/
```
- `-r` : (*récursif*) obligatoire pour mettre un dossier dans l'archive.
- `-x "..."` : (*exclude*) ne met pas ces fichiers dans l'archive.
- `-u` : (*update*) ajoute ou met à jour des fichiers dans une archive existante.
- `-d` : supprime un fichier de l'archive (`zip -d archive.zip fichier.txt`).
- `-e` : (*encrypt*) protège l'archive par un mot de passe (demandé ensuite).
- `-q` : n'affiche rien.
- `-1` à `-9` : niveau de compression (`-9` = le plus petit).

---

<!--
POUR AJOUTER UNE COMMANDE :
1. Copier le bloc modèle ci-dessous à sa place dans l'ordre alphabétique.
2. Ajouter le lien dans le Sommaire (en haut), dans la ligne de son thème, lui aussi dans l'ordre.

## nom

Ce que fait la commande, en une phrase.

```bash
nom exemple
nom -o exemple
```
- `-o` : (*mot anglais*) ce que fait l'option.

---
-->
