# FEX : Dépannage d'une VM en panne

> **En une phrase :** quand une VM ne marche plus, on suit une méthode (OSI du bas vers le haut, ou top-down du haut vers le bas) et on répond aux bonnes questions dans l'ordre, au lieu de tester au hasard.

**Rappels utiles**
- Cette FEX dit **quoi** vérifier et **dans quel ordre**, avec 1 ou 2 commandes Linux d'exemple par étape. Plus de commandes dans [linux-commandes.md](linux-commandes.md) et [depannage-linux.md](depannage-linux.md).
- Uniquement des commandes **présentes de base** sur Linux (rien à installer avec `apt`).
- `nginx`, `192.168.1.1`, `192.168.1.10`, `serveur` dans les exemples : à remplacer par tes propres noms et adresses.
- Les commandes se tapent **dans la VM**, sauf si c'est précisé. Certaines demandent `sudo` devant.
- Ce qui se passe **côté hyperviseur** (VM allumée, hôte, stockage) se regarde dans la console de l'hyperviseur (VMware, Proxmox, VirtualBox…).
- On ne change **qu'une seule chose à la fois**, puis on reteste.
- On **note** tout ce qu'on fait (ce qu'on a testé, ce qu'on a changé).

---

## Sommaire

1. [Avant de commencer](#1-avant-de-commencer)
2. [Quelle méthode choisir ?](#2-quelle-méthode-choisir-)
3. [Méthode 1 : le modèle OSI (du bas vers le haut)](#3-méthode-1--le-modèle-osi-du-bas-vers-le-haut)
4. [Méthode 2 : top-down (du haut vers le bas)](#4-méthode-2--top-down-du-haut-vers-le-bas)
5. [La boucle à faire à chaque étape](#5-la-boucle-à-faire-à-chaque-étape)
6. [Après la panne](#6-après-la-panne)
7. [Aide-mémoire](#7-aide-mémoire)

---

## 1. Avant de commencer

Avant de toucher à quoi que ce soit, répondre à ces questions :

- [ ] **Quoi ?** Qu'est-ce qui ne marche pas exactement ? Quel est le message d'erreur exact ?
- [ ] **Qui ?** Tout le monde est touché, ou un seul utilisateur / un seul poste ?
- [ ] **Depuis quand ?** La panne est-elle franche ou intermittente ?
- [ ] **Qu'est-ce qui a changé ?** Mise à jour, modif de conf, redémarrage, snapshot restauré, migration de la VM, nouveau pare-feu, certificat expiré ?
- [ ] **Combien ?** Une seule VM est touchée, ou plusieurs VM sur le même hôte ?

> 💡 Si **plusieurs VM du même hôte** sont en panne, le problème est probablement l'**hyperviseur** (hôte, stockage, réseau virtuel), pas la VM.

> ⚠️ Ne pas redémarrer la VM « pour voir » avant d'avoir regardé les logs : on peut effacer la cause.

---

## 2. Quelle méthode choisir ?

```
                    La VM est-elle joignable sur le réseau ?
                                   │
                 ┌─────── NON ─────┴───── OUI ───────┐
                 ▼                                   ▼
          Méthode OSI                         Méthode top-down
     (du bas vers le haut)                  (du haut vers le bas)
   on part du « câble »                  on part du symptôme
   et on monte                           et on descend
```

| Situation | Méthode | Pourquoi |
|---|---|---|
| La VM ne répond plus du tout | **OSI** | On ne sait rien, il faut repartir de la base |
| On ne sait pas d'où vient la panne | **OSI** | On élimine les couches une par une |
| Une seule appli ou un seul service ne marche pas | **Top-down** | Le réseau marche, inutile de tout revérifier |
| L'utilisateur donne un message d'erreur précis | **Top-down** | Le message pointe déjà vers la cause |

> 💡 Les deux méthodes se rejoignent : si le top-down arrive au réseau sans trouver la cause, on bascule sur l'OSI.

---

## 3. Méthode 1 : le modèle OSI (du bas vers le haut)

**Principe :** on part de la couche physique et on monte. **On s'arrête à la première couche qui répond « NON »** : c'est elle qui est en panne.

### Couche 1 : Physique (la VM existe-t-elle et est-elle allumée ?)
- [ ] L'hôte (le serveur physique) fonctionne-t-il ?
- [ ] La VM est-elle allumée (pas éteinte, pas en pause, pas suspendue) ?
- [ ] La carte réseau virtuelle est-elle présente et **connectée** dans les paramètres de la VM ?
- [ ] La VM a-t-elle bien démarré jusqu'au bout (pas bloquée au boot) ?
```bash
uptime
ip link
```
- `uptime` : depuis combien de temps la VM tourne. Si c'est quelques minutes, elle vient de redémarrer (tout seul ?).
- `ip link` : liste les cartes réseau de la VM. On veut voir `state UP` sur la carte principale.


### Couche 2 : Liaison (la VM est-elle branchée au bon réseau virtuel ?)
- [ ] La carte réseau est-elle reliée au **bon** réseau virtuel (bridge, NAT, vSwitch, réseau interne) ?
- [ ] Le **VLAN** est-il le bon ?
- [ ] Y a-t-il un **conflit d'adresse MAC** (VM clonée sans régénérer la MAC) ?
```bash
ip neigh
```
Affiche la table ARP : les machines voisines vues par la VM, avec leur adresse MAC. Si la passerelle est en `FAILED` ou `INCOMPLETE`, la VM ne la voit pas au niveau 2.


### Couche 3 : Réseau (la VM a-t-elle une adresse et une route ?)
- [ ] La VM a-t-elle une **adresse IP** ?
- [ ] Cette IP est-elle dans le **bon sous-réseau** (bon masque) ?
- [ ] Y a-t-il un **conflit d'IP** avec une autre machine ?
- [ ] La VM a-t-elle une **passerelle** ? Arrive-t-elle à la joindre ?
- [ ] La VM arrive-t-elle à joindre une machine **hors** de son réseau ?
```bash
ip a
ip route
ping -c 4 192.168.1.1
```
- `ip a` : affiche les adresses IP de chaque carte (ligne `inet`).
- `ip route` : affiche les routes. La ligne `default via …` donne la passerelle.
- `ping` : envoie des paquets pour tester si une machine répond. `-c 4` : envoie 4 paquets puis s'arrête.


### Couche 4 : Transport (le bon port est-il ouvert ?)
- [ ] Le **port** attendu (ex : 22, 80, 443, 3389) est-il **ouvert** sur la VM ?
- [ ] Un **pare-feu** (dans la VM, sur l'hôte ou sur le réseau) bloque-t-il le trafic ?
```bash
sudo ss -tlnp
timeout 3 bash -c '</dev/tcp/192.168.1.10/22' && echo OUVERT || echo FERME     # depuis une autre machine
```
- `ss` : liste les ports ouverts. `-t` : TCP, `-l` : ports en écoute, `-n` : affiche les numéros (pas les noms), `-p` : montre quel programme écoute.
- La 2e ligne teste si le port 22 de la VM répond, avec bash seul (rien à installer). `/dev/tcp/IP/PORT` : bash tente une connexion TCP. `timeout 3` : abandonne après 3 secondes. `&& echo OUVERT` s'affiche si ça marche, `|| echo FERME` sinon.


### Couche 5 : Session (la connexion tient-elle ?)
- [ ] La connexion (SSH, RDP, base de données) **s'établit**-elle ?
- [ ] **Tient**-elle dans le temps ou est-elle coupée au bout d'un moment ?
```bash
ssh -v utilisateur@192.168.1.10
```
Se connecte en SSH. `-v` (verbose) : affiche chaque étape de la connexion, pour voir où ça bloque (réseau, clé, mot de passe).


### Couche 6 : Présentation (les données sont-elles lisibles ?)
- [ ] Le **certificat** TLS/SSL est-il valide (pas expiré, bon nom) ?
- [ ] L'**encodage** ou le format des données est-il le bon ?
```bash
openssl s_client -connect serveur:443 </dev/null
timedatectl
```
- `openssl s_client` : se connecte au site et affiche son certificat. `-connect serveur:443` : le serveur et le port HTTPS. `</dev/null` : ferme la connexion tout de suite après. Regarder `NotAfter` (date d'expiration) et `Verify return code: 0 (ok)`.
- `timedatectl` : affiche l'heure de la VM. Une heure fausse rend les certificats « invalides ».


### Couche 7 : Application (le service fait-il son travail ?)
- [ ] Le **service** est-il démarré ?
- [ ] Que disent ses **logs** ?
- [ ] Sa **configuration** est-elle correcte ?
- [ ] La VM a-t-elle assez de **disque, RAM et CPU** pour le faire tourner ?
```bash
systemctl status nginx
journalctl -u nginx -n 50
```
- `systemctl status` : dit si le service est `active (running)` ou `failed`, avec les dernières lignes de log.
- `journalctl` : lit les logs. `-u nginx` : seulement ceux du service nginx, `-n 50` : les 50 dernières lignes.


---

## 4. Méthode 2 : top-down (du haut vers le bas)

**Principe :** on part de ce que voit l'utilisateur et on descend jusqu'à la cause.

### Étape 1 : Le symptôme
- [ ] Qu'est-ce qui ne marche pas exactement, pour qui, depuis quand ?
- [ ] Qu'est-ce qui a changé récemment ?

### Étape 2 : L'application
- [ ] Quel **message d'erreur** s'affiche ?
- [ ] L'appli répond-elle **en partie** (lente, erreurs) ou **plus du tout** ?
- [ ] Le problème est-il le même depuis un autre poste ou un autre navigateur ?
```bash
timeout 3 bash -c '</dev/tcp/127.0.0.1/80' && echo OUVERT || echo FERME
```
Teste depuis la VM elle-même si l'appli répond sur son port (ici 80). `127.0.0.1` : la VM elle-même. Si c'est `OUVERT` ici mais que l'utilisateur n'y arrive pas, le problème est sur le réseau ou le pare-feu.


### Étape 3 : Le service
- [ ] Le service est-il **démarré** ?
- [ ] A-t-il **planté** ou redémarre-t-il en boucle ?
- [ ] Que disent ses **logs** ?
- [ ] Sa **configuration** a-t-elle été modifiée ?
```bash
systemctl status nginx
journalctl -u nginx --since "1 hour ago"
```
- `systemctl status` : état du service (`active`, `failed`, `activating` en boucle).
- `journalctl -u nginx` : logs du service. `--since "1 hour ago"` : seulement la dernière heure.


### Étape 4 : Le système (l'OS de la VM)
- [ ] Le **disque** est-il plein ?
- [ ] La **RAM** est-elle saturée ?
- [ ] Le **CPU** est-il à 100 % ?
- [ ] La VM a-t-elle **bien démarré** (pas d'erreur au boot, disques bien montés) ?
- [ ] L'**heure** de la VM est-elle juste ?
```bash
df -h
free -h
top
journalctl -b -p err
```
- `df -h` : place libre sur chaque disque. `-h` : en Go/Mo lisibles. Attention si `Use%` est proche de 100 %.
- `free -h` : RAM utilisée et disponible (colonne `available`).
- `top` : processus qui consomment le plus de CPU et de RAM, en direct. `q` pour quitter.
- `journalctl -b -p err` : erreurs depuis le dernier démarrage. `-b` : démarrage actuel, `-p err` : seulement les erreurs.


### Étape 5 : Le réseau
- [ ] La VM est-elle **joignable** ?
- [ ] Le **DNS** résout-il bien son nom ?
- [ ] Un **pare-feu** bloque-t-il le port de l'appli ?
```bash
ping -c 4 serveur
getent hosts serveur
```
- `ping -c 4` : teste si la VM répond, avec 4 paquets.
- `getent hosts` : cherche l'IP d'un nom, comme le fait le système (fichier `/etc/hosts` puis DNS). Si rien ne s'affiche, le nom n'est pas résolu.


### Étape 6 : L'hyperviseur
- [ ] La VM **tourne**-t-elle vraiment côté hyperviseur ?
- [ ] L'**hôte** est-il saturé (CPU, RAM) ?
- [ ] Le **stockage** (datastore) est-il plein ou lent ?
- [ ] Un **snapshot** trop ancien ou trop gros ralentit-il la VM ?
```bash
vmstat 1 5
```
Affiche l'activité de la VM. `1 5` : une mesure par seconde, 5 fois. Regarder deux colonnes :
- `st` (steal) : temps CPU « volé » par l'hôte. Au-dessus de 10 %, l'**hôte est saturé**.
- `wa` (wait) : temps passé à attendre le disque. Élevé = **stockage lent**.

Le reste (VM allumée, snapshots, datastore) se vérifie dans la console de l'hyperviseur.


---

## 5. La boucle à faire à chaque étape

```
   ┌──────────────────────────────────────────┐
   │ 1. Qu'est-ce que je teste ?              │
   │ 2. Qu'est-ce que j'attends ?             │
   │ 3. Qu'est-ce que j'obtiens vraiment ?    │
   └──────────────────┬───────────────────────┘
                      │
          ┌─── OK ────┴──── KO ───┐
          ▼                       ▼
  Étape suivante          Couche en panne trouvée
                                  │
                                  ▼
                     Je corrige (une seule chose)
                                  │
                                  ▼
               Le symptôme de départ a-t-il disparu ?
                    │                       │
                   OUI                     NON
                    ▼                       ▼
                 Terminé        Je reprends à l'étape suivante
```

> 💡 Toujours revenir au **symptôme de départ** à la fin : corriger un problème ne veut pas dire que c'était **le** problème.

---

## 6. Après la panne

- [ ] Le symptôme a-t-il disparu **pour tout le monde** ?
- [ ] La correction tient-elle après un **redémarrage** de la VM ?
- [ ] Quelle était la **cause racine** (pas seulement le symptôme) ?
- [ ] Ai-je **noté** ce que j'ai fait (cause, correction, durée) ?
- [ ] Que faire pour que **ça ne se reproduise pas** (supervision, alerte disque, doc) ?

---

## 7. Aide-mémoire

| Je vois… | Je commence par… |
|---|---|
| La VM ne répond pas du tout | OSI, couche 1 (VM allumée ? hôte OK ?) |
| Plusieurs VM en panne sur le même hôte | Hyperviseur (hôte, stockage, réseau virtuel) |
| Pas d'IP ou IP bizarre | OSI, couche 3 |
| Ping OK mais service injoignable | OSI, couche 4 (port, pare-feu) |
| Erreur de certificat | OSI, couche 6 |
| Une appli affiche une erreur | Top-down, étape 2 (message d'erreur) |
| Service arrêté ou qui plante | Top-down, étape 3 (logs du service) |
| VM très lente | Top-down, étape 4 puis 6 (ressources VM puis hôte) |
| Le nom ne marche pas mais l'IP oui | Top-down, étape 5 (DNS) |

**Les 3 réflexes :**
1. **Qu'est-ce qui a changé ?**
2. **Lire les logs avant d'agir.**
3. **Une seule modification à la fois.**
