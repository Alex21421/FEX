# FEX : Dépannage Linux

> **En une phrase :** une méthode simple pour trouver pourquoi une machine ou une application ne marche pas : on part du symptôme, on lit les logs, on vérifie couche par couche, et on ne change qu'une chose à la fois.

**Rappels utiles**
- Les commandes sont détaillées dans la FEX [linux-commandes.md](linux-commandes.md). Ici on explique **quand** et **pourquoi** les utiliser.
- `nginx`, `monservice`, `serveur` dans les exemples : à remplacer par tes propres noms.
- La plupart des vérifications demandent `sudo` devant.

---

## Sommaire

1. [La méthode et les réflexes](#1-la-méthode-et-les-réflexes)
2. [Le tour rapide en 2 minutes](#2-le-tour-rapide-en-2-minutes)
3. [Vérifications par symptôme](#3-vérifications-par-symptôme)
   - [La machine ne répond pas](#la-machine-ne-répond-pas)
   - [Le service ne démarre pas](#le-service-ne-démarre-pas)
   - [L'application ne répond pas (le service tourne)](#lapplication-ne-répond-pas-le-service-tourne)
   - [Pas de réseau](#pas-de-réseau)
   - [Pas de DNS (les noms ne marchent pas)](#pas-de-dns-les-noms-ne-marchent-pas)
   - [Le disque est plein](#le-disque-est-plein)
   - [La machine est lente](#la-machine-est-lente)
   - [Problème de droits / Permission denied](#problème-de-droits--permission-denied)
   - [SELinux bloque](#selinux-bloque)
   - [Connexion SSH impossible](#connexion-ssh-impossible)
   - [L'heure est fausse](#lheure-est-fausse)
   - [La machine ne démarre pas / ne monte pas un disque](#la-machine-ne-démarre-pas--ne-monte-pas-un-disque)
4. [Fichiers de conf à vérifier](#4-fichiers-de-conf-à-vérifier)
5. [Fichiers de logs à lire](#5-fichiers-de-logs-à-lire)
6. [Aide-mémoire](#6-aide-mémoire)

---

## 1. La méthode et les réflexes

Dans l'ordre :

1. **Bien définir le problème.** Qu'est-ce qui ne marche pas exactement ? Pour qui (tout le monde ou un seul utilisateur) ? Depuis quand ? Le message d'erreur exact ?
2. **Qu'est-ce qui a changé ?** Mise à jour, modif de conf, redémarrage, nouveau pare-feu, certificat expiré… 90 % des pannes viennent d'un changement récent.
3. **Lire les logs avant de toucher à quoi que ce soit.** Le message d'erreur donne presque toujours la piste.
4. **Vérifier du bas vers le haut** (couche par couche) :
   ```
   machine allumée ? → réseau ? → DNS ? → port ouvert ? → service lancé ? → application ? → droits ?
   ```
5. **Une seule modification à la fois**, puis on reteste. Sinon on ne sait pas ce qui a réparé (ou cassé).
6. **Sauvegarder un fichier avant de le modifier** :
   ```bash
   sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
   ```
   Fait une copie de secours du fichier. On pourra revenir en arrière en recopiant le `.bak`.
7. **Tester la conf avant de redémarrer un service** (`nginx -t`, `sshd -t`, `visudo -c`…). Une conf fausse = service qui ne redémarre plus.
8. **Noter ce qu'on a fait** (commandes, changements). Utile pour revenir en arrière et pour le collègue suivant.

> ⚠️ Redémarrer « pour voir » peut faire disparaître la cause (logs en mémoire, processus fautif). Lire les logs **d'abord**.

---

## 2. Le tour rapide en 2 minutes

À lancer dès qu'on arrive sur une machine qui pose problème. Ça donne une vue d'ensemble.

```bash
uptime
```
Depuis quand la machine tourne et sa charge (*load average*) sur 1, 5 et 15 min. Une charge plus grande que le nombre de CPU = machine surchargée. Voir [uptime](linux-commandes.md#uptime).

```bash
df -h
```
Place libre sur chaque disque. Un disque à 100 % casse beaucoup de choses. Voir [df](linux-commandes.md#df).
- `-h` : tailles lisibles (Go, Mo).

```bash
free -h
```
Mémoire vive (RAM) et swap utilisées. Voir [free](linux-commandes.md#free).

```bash
systemctl --failed
```
Liste les services qui ont planté. Voir [systemctl](linux-commandes.md#systemctl).

```bash
journalctl -p err -b
```
Affiche seulement les erreurs depuis le dernier démarrage. Voir [journalctl](linux-commandes.md#journalctl).
- `-p err` : (*priority*) seulement les messages de niveau erreur ou plus grave.
- `-b` : (*boot*) depuis le dernier démarrage.

```bash
dmesg -T | tail -30
```
Les 30 derniers messages du noyau (disque, mémoire, matériel). Voir [dmesg](linux-commandes.md#dmesg).
- `-T` : affiche l'heure lisible au lieu d'un compteur.

```bash
ip -br a
```
Les cartes réseau, leur état (UP/DOWN) et leur adresse IP. Voir [ip](linux-commandes.md#ip).
- `-br` : (*brief*) une ligne par carte.

```bash
ss -tlnp
```
Les ports ouverts en écoute et le programme derrière chacun. Voir [ss](linux-commandes.md#ss).
- `-t` TCP, `-l` en écoute, `-n` numéros au lieu des noms, `-p` nom du programme.

---

## 3. Vérifications par symptôme

### La machine ne répond pas

On ne sait pas encore si c'est la machine, le réseau ou juste le service.

```bash
ping -c 4 serveur
```
Envoie 4 paquets à la machine pour voir si elle répond. Voir [ping](linux-commandes.md#ping).
- `-c 4` : (*count*) s'arrête après 4 essais.
- Pas de réponse ≠ machine éteinte : un pare-feu peut bloquer le ping.

```bash
nc -zv serveur 22
```
Teste si un port précis répond (ici 22, SSH). Voir [nc](linux-commandes.md#nc).
- `-z` : teste seulement, n'envoie rien.
- `-v` : (*verbose*) affiche le résultat (`succeeded` ou `refused` / `timed out`).
- `refused` = la machine répond mais rien n'écoute sur ce port. `timed out` = bloqué par un pare-feu ou machine injoignable.

Si rien ne répond :
- Vérifier la console (hyperviseur, iDRAC/iLO, écran physique) : machine figée, en *kernel panic*, bloquée au démarrage ?
- Après redémarrage, lire les logs du démarrage **précédent** :
  ```bash
  journalctl -b -1 -e
  ```
  - `-b -1` : le démarrage d'avant (celui qui a planté).
  - `-e` : saute directement à la fin.
- Chercher un manque de mémoire (le noyau tue des processus) :
  ```bash
  journalctl -k | grep -i "out of memory"
  ```
  - `-k` : seulement les messages du noyau.
  - `grep -i` : cherche le texte sans tenir compte des majuscules.

---

### Le service ne démarre pas

```bash
systemctl status nginx
```
État du service : `active (running)`, `failed`, `inactive`, et les dernières lignes de log. **Premier réflexe.**

```bash
journalctl -u nginx -e
```
Tous les logs du service, en sautant à la fin.
- `-u nginx` : (*unit*) seulement ce service.
- `-f` à la place de `-e` : suit les logs en direct pendant qu'on relance le service dans un autre terminal.

Tester la conf (la commande dépend du logiciel) :

| Logiciel | Test de la conf |
|---|---|
| nginx | `sudo nginx -t` |
| Apache | `sudo apachectl configtest` |
| SSH | `sudo sshd -t` |
| sudo | `sudo visudo -c` |
| fstab | `sudo findmnt --verify` |
| HAProxy | `haproxy -c -f /etc/haproxy/haproxy.cfg` |

Causes classiques :
- **Erreur de syntaxe** dans la conf → le test ci-dessus l'indique avec le numéro de ligne.
- **Port déjà pris** (`Address already in use`) :
  ```bash
  sudo ss -tlnp | grep :80
  ```
  Montre quel programme occupe déjà le port 80.
- **Droits** sur un fichier ou dossier (`Permission denied`) → voir [Problème de droits](#problème-de-droits--permission-denied).
- **Disque plein** → voir [Le disque est plein](#le-disque-est-plein).
- **SELinux** → voir [SELinux bloque](#selinux-bloque).

Après avoir modifié le fichier du service (`.service`) :
```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx
```
- `daemon-reload` : relit les fichiers de service modifiés. Sans ça, systemd garde l'ancienne version.

```bash
systemctl is-enabled nginx
```
Dit si le service démarre tout seul au boot (`enabled`) ou non (`disabled`). Un service qui « disparaît après un reboot » est souvent juste `disabled` → `sudo systemctl enable nginx`.

---

### L'application ne répond pas (le service tourne)

Le service est `active (running)` mais le site ou l'appli ne répond pas.

```bash
sudo ss -tlnp | grep nginx
```
Vérifie que l'appli écoute bien sur le bon port **et la bonne adresse**.
- `127.0.0.1:80` = n'accepte que les connexions **de la machine elle-même**.
- `0.0.0.0:80` ou `*:80` = accepte les connexions de partout.

```bash
curl -v http://localhost:80
```
Teste l'appli **depuis la machine elle-même**. Voir [curl](linux-commandes.md#curl).
- `-v` : affiche les détails (connexion, code de réponse HTTP).
- Marche en local mais pas à distance → c'est le **pare-feu** ou le réseau, pas l'appli.

Codes HTTP utiles : `200` OK · `301/302` redirection · `403` interdit (droits) · `404` page introuvable · `500` erreur de l'appli (lire ses logs) · `502/504` le proxy n'arrive pas à joindre l'appli derrière.

Pare-feu :
```bash
sudo firewall-cmd --list-all
```
(Red Hat / Rocky) Liste les services et ports autorisés. Voir [firewall-cmd](linux-commandes.md#firewall-cmd).

```bash
sudo ufw status
```
(Debian / Ubuntu) État du pare-feu et règles. Voir [ufw](linux-commandes.md#ufw).

---

### Pas de réseau

On vérifie du plus proche au plus loin :

```bash
ip -br a
```
La carte est-elle `UP` et a-t-elle une adresse IP ? Pas d'IP ou une `169.254.x.x` = le DHCP n'a pas répondu.

```bash
ip r
```
Affiche les routes. La ligne `default via 192.168.1.1` est la **passerelle** (la sortie vers les autres réseaux). Pas de ligne `default` = pas d'accès à Internet.

```bash
ping -c 2 192.168.1.1
ping -c 2 8.8.8.8
ping -c 2 google.com
```
Teste dans l'ordre :
1. la passerelle → si KO : problème local (câble, carte, VLAN, IP).
2. une IP sur Internet → si KO : problème de routage ou de pare-feu en sortie.
3. un nom → si l'IP marche mais pas le nom : **problème de DNS** (section suivante).

```bash
traceroute 8.8.8.8
```
Montre chaque routeur traversé. Là où ça s'arrête, c'est là que ça bloque. Voir [traceroute](linux-commandes.md#traceroute).

```bash
nmcli device status
sudo nmcli connection up eth0
```
(Machines avec NetworkManager) Voir l'état des cartes, puis réactiver la connexion `eth0`. Voir [nmcli](linux-commandes.md#nmcli).

---

### Pas de DNS (les noms ne marchent pas)

Symptôme : `ping 8.8.8.8` marche mais `ping google.com` répond *« Name or service not known »* ou *« Temporary failure in name resolution »*.

```bash
cat /etc/resolv.conf
```
Montre quels serveurs DNS la machine utilise (lignes `nameserver`). Voir [la liste des fichiers](#4-fichiers-de-conf-à-vérifier).

```bash
dig google.com
dig @8.8.8.8 google.com
```
Pose la question au DNS. Voir [dig](linux-commandes.md#dig).
- Sans `@` : utilise le DNS de la machine.
- `@8.8.8.8` : interroge directement ce serveur. Si ça marche ici mais pas sans `@`, c'est le DNS configuré sur la machine qui est en panne.
- Regarder `status:` : `NOERROR` = OK, `NXDOMAIN` = le nom n'existe pas, `SERVFAIL` = le serveur DNS a un problème.

```bash
getent hosts serveur
```
Résout un nom **comme le fait le système** (fichier `/etc/hosts` + DNS). Si `getent` et `dig` donnent des réponses différentes, une ligne dans `/etc/hosts` prend le dessus.

```bash
resolvectl status
```
(Ubuntu / systemd-resolved) Les vrais DNS utilisés par carte réseau. Dans ce cas `/etc/resolv.conf` contient seulement `127.0.0.53`, c'est normal.

---

### Le disque est plein

Symptômes : *« No space left on device »*, service qui plante, impossible d'écrire ou de se connecter.

```bash
df -h
```
Quelle partition est pleine (colonne `Use%`).

```bash
df -i
```
Même chose mais pour les **inodes** (le nombre de fichiers). On peut être « plein » avec de la place libre s'il y a des millions de petits fichiers.
- `-i` : affiche les inodes au lieu de la taille.

```bash
sudo du -xh --max-depth=1 /var | sort -h
```
Trouve quel dossier prend la place, du plus petit au plus gros. Voir [du](linux-commandes.md#du) et [sort](linux-commandes.md#sort).
- `-x` : reste sur la même partition.
- `--max-depth=1` : ne détaille qu'un niveau de sous-dossiers.
- `| sort -h` : trie les tailles lisibles (Go, Mo…).
- On recommence en descendant dans le dossier le plus gros.

```bash
sudo journalctl --vacuum-size=200M
```
Réduit les logs systemd à 200 Mo maximum (souvent une bonne place récupérée).

```bash
sudo lsof +L1
```
Liste les fichiers **supprimés mais encore ouverts** par un programme. Leur place n'est libérée qu'au redémarrage du programme. Voir [lsof](linux-commandes.md#lsof).
- `+L1` : fichiers qui n'ont plus de nom sur le disque.

Pistes classiques : `/var/log` (logs énormes), `/var/lib/docker`, `/tmp`, vieux noyaux, sauvegardes oubliées.

> ⚠️ Pour vider un log ouvert par un service, ne pas faire `rm` (la place ne revient pas). Faire `sudo truncate -s 0 /var/log/fichier.log` : remet le fichier à 0 octet.

---

### La machine est lente

D'abord identifier **quelle ressource** sature : CPU, RAM, disque ou réseau.

```bash
top
```
Vue en direct des processus. Voir [top](linux-commandes.md#top) (ou [htop](linux-commandes.md#htop), plus lisible).
- `P` : trie par CPU, `M` : trie par mémoire, `q` : quitte.
- Ligne `%Cpu(s)` : `us` = applis, `sy` = système, `wa` = **attente disque** (si élevé : le disque est le goulot), `id` = libre.

```bash
free -h
```
Si `available` est proche de 0 et que le `swap` est très utilisé, la machine manque de RAM.

```bash
ps aux --sort=-%mem | head
```
Les 10 processus qui consomment le plus de mémoire. Voir [ps](linux-commandes.md#ps).
- `aux` : tous les processus, de tous les utilisateurs, avec les détails.
- `--sort=-%mem` : trie par mémoire, du plus gros au plus petit (`-%cpu` pour le CPU).

```bash
vmstat 2 5
```
Une ligne de stats toutes les 2 s, 5 fois.
- `r` : processus qui attendent le CPU. `si/so` : échanges avec le swap (≠ 0 en continu = manque de RAM). `wa` : attente disque.

```bash
iostat -x 2
```
(paquet `sysstat`) Charge de chaque disque. `%util` proche de 100 % = disque saturé.
- `-x` : statistiques détaillées.

Le processus fautif trouvé, on peut le redémarrer proprement (`systemctl restart`) ou l'arrêter. Voir [kill](linux-commandes.md#kill).

---

### Problème de droits / Permission denied

```bash
id user
```
Groupes de l'utilisateur. Voir [id](linux-commandes.md#id). Après un ajout de groupe, il faut **se reconnecter** pour qu'il soit pris en compte.

```bash
ls -l /var/www/site/index.html
```
Propriétaire, groupe et droits du fichier. Voir [ls](linux-commandes.md#ls) et [chmod](linux-commandes.md#chmod).

```bash
namei -l /var/www/site/index.html
```
Affiche les droits de **chaque dossier** du chemin. Il faut le droit `x` sur tous les dossiers parents pour atteindre un fichier : un seul dossier fermé bloque tout.
- `-l` : format long (droits, propriétaire, groupe).

```bash
sudo -u www-data cat /var/www/site/index.html
```
Teste l'accès **en se mettant à la place** de l'utilisateur du service (`www-data` pour Apache/nginx sous Debian, `nginx` ou `apache` sous Red Hat).
- `-u www-data` : lance la commande en tant que cet utilisateur.

Si les droits Unix sont bons et que ça bloque quand même :
- **SELinux** (Red Hat / Rocky / Alma) → section suivante.
- **ACL** : un `+` à la fin des droits (`-rw-r--r--+`) indique des droits en plus → `getfacl fichier` pour les voir.
- **Système de fichiers en lecture seule** : `mount | grep " / "` affiche `ro` → souvent une erreur disque (voir `dmesg`).

---

### SELinux bloque

Sur Red Hat / Rocky / Alma / Fedora. Symptôme : *« Permission denied »* alors que les droits Unix sont bons, surtout après avoir déplacé des fichiers ou changé un port.

```bash
getenforce
```
Mode de SELinux : `Enforcing` (bloque), `Permissive` (laisse passer mais note dans les logs), `Disabled`.

```bash
sudo ausearch -m avc -ts recent
```
Affiche les blocages SELinux récents.
- `-m avc` : seulement les refus SELinux.
- `-ts recent` : les 10 dernières minutes.
- (Ou `sudo grep denied /var/log/audit/audit.log`.)

```bash
sudo setenforce 0
```
Passe en `Permissive` **pour tester** (jusqu'au prochain reboot). Si ça marche, c'est bien SELinux. **Remettre ensuite** avec `sudo setenforce 1`.

Corrections classiques (au lieu de désactiver SELinux) :

```bash
ls -Z /var/www/site
sudo restorecon -Rv /var/www/site
```
- `ls -Z` : affiche l'étiquette SELinux des fichiers.
- `restorecon` : remet la bonne étiquette (cas typique : fichiers déplacés avec `mv` depuis `/home`).
- `-R` : récursif, `-v` : affiche ce qui est changé.

```bash
sudo semanage port -a -t http_port_t -p tcp 8081
```
Autorise un service web à écouter sur un port non standard (ici 8081).
- `-a` : ajoute, `-t http_port_t` : type « port web », `-p tcp` : protocole.

```bash
sudo setsebool -P httpd_can_network_connect on
```
Active une autorisation prête à l'emploi (ici : le serveur web a le droit de se connecter au réseau, utile pour un reverse proxy).
- `-P` : garde le réglage après redémarrage.

---

### Connexion SSH impossible

Selon le message :

| Message | Cause probable |
|---|---|
| `Connection timed out` | Machine éteinte, réseau, pare-feu |
| `Connection refused` | `sshd` arrêté ou écoute sur un autre port |
| `Permission denied (publickey)` | Clé non acceptée, mauvais droits sur `~/.ssh` |
| `Permission denied (password)` | Mauvais mot de passe, compte verrouillé, root interdit |
| `Host key verification failed` | La machine a été réinstallée → `ssh-keygen -R serveur` |

```bash
ssh -v user@serveur
```
Se connecte en affichant toutes les étapes. Voir [ssh](linux-commandes.md#ssh).
- `-v` : (*verbose*) détaille la négociation ; montre quelle clé est essayée et où ça échoue.

Côté serveur :
```bash
sudo journalctl -u sshd -e
```
Logs du serveur SSH (le service s'appelle `ssh` sous Debian/Ubuntu). Les échecs sont aussi dans `/var/log/auth.log` ou `/var/log/secure`.

Droits attendus sur les clés (sinon SSH les refuse) :
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```
- `700` : seul le propriétaire peut entrer dans le dossier.
- `600` : seul le propriétaire peut lire et écrire le fichier.

---

### L'heure est fausse

Une heure fausse casse les certificats HTTPS, Kerberos/Active Directory, les tâches cron et rend les logs incompréhensibles.

```bash
timedatectl
```
Affiche l'heure, le fuseau horaire et si l'heure est synchronisée. Voir [timedatectl](linux-commandes.md#timedatectl).
- Regarder `System clock synchronized: yes` et `NTP service: active`.

```bash
sudo timedatectl set-timezone Europe/Paris
```
Change le fuseau horaire.

```bash
sudo timedatectl set-ntp true
```
Active la synchronisation automatique de l'heure.

```bash
chronyc sources -v
```
(Si le service `chronyd` est utilisé) Liste les serveurs de temps.
- `^*` devant un serveur = celui utilisé actuellement. `?` = injoignable (vérifier le pare-feu, port UDP 123).

---

### La machine ne démarre pas / ne monte pas un disque

Cas fréquent : une erreur dans `/etc/fstab` fait tomber la machine en **mode secours** (*emergency mode*).

```bash
sudo findmnt --verify
```
Vérifie `/etc/fstab` **avant** de redémarrer.

```bash
sudo mount -a
```
Monte tout ce qui est dans `/etc/fstab`. S'il n'y a pas d'erreur, le fstab est bon. Voir [mount](linux-commandes.md#mount).

```bash
lsblk -f
```
Disques, partitions, UUID et point de montage. Voir [lsblk](linux-commandes.md#lsblk). Comparer les UUID avec ceux du fstab (un disque remplacé change d'UUID).

En mode secours : saisir le mot de passe root, corriger `/etc/fstab` (mettre `#` devant la ligne fautive), puis `reboot`.
- Ajouter l'option `nofail` sur les disques non indispensables : la machine démarre même si le disque est absent.

---

## 4. Fichiers de conf à vérifier

### Réseau et noms

| Fichier | Rôle | À vérifier |
|---|---|---|
| `/etc/hostname` | Nom de la machine | Le bon nom, une seule ligne |
| `/etc/hosts` | Correspondances nom → IP locales, lues **avant** le DNS | Pas d'ancienne IP qui force une mauvaise réponse |
| `/etc/resolv.conf` | Serveurs DNS (`nameserver`) et domaine de recherche (`search`) | Bons DNS ; souvent généré automatiquement, ne pas modifier à la main |
| `/etc/nsswitch.conf` | Ordre de recherche des noms (`hosts: files dns`) | `files` avant `dns` = `/etc/hosts` gagne |
| `/etc/netplan/*.yaml` | Conf réseau (Ubuntu) | IP, passerelle, DNS ; appliquer avec `sudo netplan apply` |
| `/etc/network/interfaces` | Conf réseau (Debian) | IP, passerelle |
| `/etc/NetworkManager/system-connections/` | Conf réseau (Red Hat / Rocky) | À modifier plutôt avec `nmcli` |

### Démarrage, disques et services

| Fichier | Rôle | À vérifier |
|---|---|---|
| `/etc/fstab` | Disques montés au démarrage | UUID corrects, `nofail` sur les disques secondaires ; tester avec `findmnt --verify` |
| `/etc/systemd/system/` | Services créés ou modifiés par l'admin (prioritaires) | Fichier `.service` : `ExecStart`, `User`, `WorkingDirectory` ; `daemon-reload` après modif |
| `/lib/systemd/system/` (ou `/usr/lib/...`) | Services installés par les paquets | Ne pas modifier ici, utiliser `systemctl edit nom` |
| `/etc/default/grub` | Options de démarrage du noyau | Regénérer GRUB après modif. Voir [grub](linux-commandes.md#grub) |
| `/etc/crontab`, `/etc/cron.d/` | Tâches planifiées système | Une tâche qui tourne à une heure précise et casse quelque chose. Voir [crontab](linux-commandes.md#crontab) |

### Accès et sécurité

| Fichier | Rôle | À vérifier |
|---|---|---|
| `/etc/ssh/sshd_config` | Conf du serveur SSH | `Port`, `PermitRootLogin`, `PasswordAuthentication`, `AllowUsers` ; tester avec `sshd -t` |
| `~/.ssh/authorized_keys` | Clés publiques autorisées pour un utilisateur | Clé présente sur une seule ligne, droits `600` |
| `/etc/sudoers`, `/etc/sudoers.d/` | Qui a le droit d'utiliser `sudo` | **Toujours** modifier avec `visudo` (une erreur bloque tout `sudo`). Voir [visudo](linux-commandes.md#visudo) |
| `/etc/passwd` | Liste des comptes (shell, dossier perso) | Shell `/sbin/nologin` = compte qui ne peut pas se connecter |
| `/etc/shadow` | Mots de passe chiffrés, expiration | Compte verrouillé (`!` devant le mot de passe) |
| `/etc/group` | Groupes et leurs membres | L'utilisateur est bien dans le groupe |
| `/etc/security/limits.conf` | Limites par utilisateur (fichiers ouverts…) | Erreur *« Too many open files »* |
| `/etc/selinux/config` | Mode SELinux au démarrage | `SELINUX=enforcing` |

### Temps et applications

| Fichier | Rôle | À vérifier |
|---|---|---|
| `/etc/chrony.conf` (ou `/etc/chrony/chrony.conf`) | Serveurs de temps NTP | Lignes `server` / `pool` joignables |
| `/etc/localtime` | Fuseau horaire (lien vers `/usr/share/zoneinfo/...`) | Changer avec `timedatectl set-timezone` |
| `/etc/nginx/`, `/etc/apache2/` ou `/etc/httpd/` | Conf des serveurs web | Tester avec `nginx -t` / `apachectl configtest` |
| `/etc/docker/daemon.json` | Conf de Docker | JSON valide. Voir [docker.md](docker.md) |

---

## 5. Fichiers de logs à lire

**Vocabulaire**
- **journald** : le système de logs de systemd. On le lit avec `journalctl`, pas avec `cat`.
- **/var/log** : le dossier des logs « classiques » en texte.

| Log | Contenu |
|---|---|
| `journalctl` | Tout : services, noyau, démarrage (filtrer avec `-u`, `-b`, `-p`) |
| `/var/log/syslog` (Debian/Ubuntu) | Messages généraux du système |
| `/var/log/messages` (Red Hat/Rocky) | Messages généraux du système |
| `/var/log/auth.log` (Debian) · `/var/log/secure` (Red Hat) | Connexions, SSH, `sudo`, échecs de mot de passe |
| `/var/log/kern.log` ou `dmesg` | Noyau : disques, matériel, mémoire |
| `/var/log/audit/audit.log` | Refus SELinux et audit |
| `/var/log/dpkg.log` · `/var/log/dnf.log` | Paquets installés / mis à jour (utile pour « qu'est-ce qui a changé ? ») |
| `/var/log/nginx/error.log`, `/var/log/apache2/error.log`, `/var/log/httpd/error_log` | Erreurs du serveur web |
| `/var/log/boot.log` | Messages du démarrage |
| `docker logs conteneur` | Logs d'un conteneur. Voir [docker.md](docker.md) |

```bash
sudo tail -f /var/log/syslog
```
Suit un log en direct : on relance l'action qui plante et on voit l'erreur apparaître. Voir [tail](linux-commandes.md#tail).
- `-f` : (*follow*) affiche les nouvelles lignes au fur et à mesure. `Ctrl+C` pour quitter.

```bash
journalctl --since "10 min ago"
```
Tous les logs des 10 dernières minutes.
- `--since` : accepte aussi une date : `--since "2026-11-30 14:00"`.

```bash
sudo grep -i error /var/log/nginx/error.log | tail -20
```
Les 20 dernières lignes contenant « error ». Voir [grep](linux-commandes.md#grep).

---

## 6. Aide-mémoire

| Symptôme | Premières commandes |
|---|---|
| Vue d'ensemble | `uptime` · `df -h` · `free -h` · `systemctl --failed` · `journalctl -p err -b` |
| Machine injoignable | `ping -c 4 serveur` · `nc -zv serveur 22` · console · `journalctl -b -1 -e` |
| Service ne démarre pas | `systemctl status nom` · `journalctl -u nom -e` · test de conf (`nginx -t`…) |
| Appli ne répond pas | `ss -tlnp` · `curl -v http://localhost` · pare-feu |
| Pas de réseau | `ip -br a` · `ip r` · `ping` passerelle → IP → nom |
| Pas de DNS | `cat /etc/resolv.conf` · `dig nom` · `dig @8.8.8.8 nom` · `/etc/hosts` |
| Disque plein | `df -h` · `df -i` · `du -xh --max-depth=1 / \| sort -h` · `lsof +L1` |
| Lenteur | `top` · `free -h` · `ps aux --sort=-%mem \| head` · `vmstat 2 5` |
| Permission denied | `id user` · `ls -l` · `namei -l chemin` · `sudo -u user commande` |
| SELinux | `getenforce` · `ausearch -m avc -ts recent` · `restorecon -Rv` |
| SSH impossible | `ssh -v user@serveur` · `journalctl -u sshd` · droits `~/.ssh` |
| Heure fausse | `timedatectl` · `chronyc sources -v` |
| Disque non monté / mode secours | `findmnt --verify` · `mount -a` · `lsblk -f` |
