# FEX : Ansible

> **En une phrase :** Ansible configure plusieurs serveurs d'un coup depuis ton PC. Tu décris ce que tu veux (paquets installés, fichiers, services…) dans des fichiers texte, et Ansible l'applique en SSH sur toutes les machines.

---

## 1. Petite présentation

Le problème qu'Ansible résout : *« J'ai 20 serveurs à configurer pareil, je ne vais pas le faire 20 fois à la main. »*

```
ton PC (Ansible)  ──SSH──▶  serveur1
                  ──SSH──▶  serveur2
                  ──SSH──▶  serveur3
```

**Vocabulaire**
- **Nœud de contrôle** : la machine où Ansible est installé et d'où on lance les commandes (ton PC ou un serveur d'admin).
- **Hôtes gérés** : les serveurs qu'Ansible configure. Rien à installer dessus, il faut juste **SSH** et **Python** (déjà présents sur presque tous les Linux).
- **Sans agent** : contrairement à d'autres outils, Ansible n'installe aucun logiciel sur les serveurs.
- **Idempotent** : on peut relancer la même chose 10 fois, le résultat est le même. Si c'est déjà fait, Ansible ne refait rien.

**Les fichiers d'un projet Ansible**

| Fichier | Rôle |
|---|---|
| `ansible.cfg` | Les réglages d'Ansible pour le projet |
| `inventory.ini` | La liste des serveurs |
| `site.yml` | Le playbook : ce qu'il faut faire sur les serveurs |
| `roles/` | Des tâches rangées par thème, réutilisables |

---

## 2. Installation

**Vocabulaire**
- **Paquet** : un logiciel prêt à installer avec `apt`.
- Ansible s'installe **uniquement sur le nœud de contrôle**, pas sur les serveurs gérés.

Sur Debian / Ubuntu :

```bash
sudo apt update
sudo apt install -y ansible
```
- `apt update` : met à jour la liste des logiciels disponibles.
- `apt install ansible` : installe Ansible.
- `-y` : répond « oui » tout seul à la question de confirmation.

```bash
ansible --version
```
Vérifie qu'Ansible est installé. Affiche aussi sa version et le fichier `ansible.cfg` qu'il utilise.

**Préparer la connexion SSH** (Ansible se connecte avec une clé, sans mot de passe) :

```bash
ssh-keygen -t ed25519
```
Crée une paire de clés SSH dans `~/.ssh/` (une privée qui reste chez toi, une publique `.pub` à donner aux serveurs). Faire Entrée à chaque question.
- `-t ed25519` : (*type*) le type de clé, moderne et sûr.

```bash
ssh-copy-id admin@192.168.1.10
```
Copie ta clé publique sur le serveur. Ensuite `ssh admin@192.168.1.10` se connecte sans mot de passe. À faire pour chaque serveur.
- `admin@192.168.1.10` : l'utilisateur et l'adresse du serveur.

> 💡 Sur Windows : Ansible ne tourne pas directement. Utiliser **WSL** (un Ubuntu dans Windows) et suivre les étapes ci-dessus.

---

## 3. Fichier de conf (ansible.cfg)

**Vocabulaire**
- **ansible.cfg** : le fichier de réglages d'Ansible. On le met **à la racine du projet**, Ansible le lit quand on lance une commande depuis ce dossier.
- Ordre de recherche : variable `ANSIBLE_CONFIG`, puis `./ansible.cfg` (dossier courant), puis `~/.ansible.cfg`, puis `/etc/ansible/ansible.cfg`. Le premier trouvé gagne.

Exemple courant :

```ini
[defaults]
inventory = inventory.ini
remote_user = admin
host_key_checking = False
roles_path = roles

[privilege_escalation]
become = True
become_method = sudo
```
- `inventory` : le fichier qui liste les serveurs. Plus besoin de taper `-i inventory.ini` à chaque commande.
- `remote_user` : l'utilisateur SSH utilisé sur les serveurs.
- `host_key_checking = False` : ne demande pas de valider l'empreinte SSH à la première connexion. Pratique en labo, à éviter en production.
- `roles_path` : le dossier où sont rangés les rôles (voir partie 8).
- `become = True` : passe administrateur (root) sur les serveurs pour pouvoir installer des paquets.
- `become_method = sudo` : la façon de devenir root.

```bash
ansible-config dump --only-changed
```
Affiche uniquement les réglages modifiés par ton `ansible.cfg`. Pratique pour vérifier qu'il est bien pris en compte.
- `dump` : affiche toute la configuration.
- `--only-changed` : seulement ce qui n'est pas la valeur par défaut.

---

## 4. Inventaire

**Vocabulaire**
- **Inventaire** : le fichier qui liste les serveurs à gérer.
- **Hôte** : un serveur de la liste.
- **Groupe** : un ensemble de serveurs, entre `[crochets]`. Permet de dire « fais ça sur tous les serveurs web ».
- `all` : groupe automatique qui contient tous les serveurs.

Fichier `inventory.ini` :

```ini
[web]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[bdd]
db1 ansible_host=192.168.1.20

[prod:children]
web
bdd
```
- `web1` : le nom qu'on donne au serveur dans Ansible.
- `ansible_host=` : son adresse IP (ou nom DNS). Si le nom est déjà résolvable, on peut l'omettre.
- `[prod:children]` : un groupe qui contient d'autres groupes (ici `web` + `bdd`).

```bash
ansible-inventory --graph
```
Affiche l'arbre des groupes et des serveurs, pour vérifier son inventaire.
- `--graph` : affichage en arborescence.

---

## 5. Commandes ad-hoc

**Vocabulaire**
- **Commande ad-hoc** : une action rapide lancée en une ligne, sans écrire de fichier. Pour tester ou dépanner.
- **Module** : une brique d'Ansible qui sait faire une chose (`ping`, `apt`, `copy`, `service`…). Tout passe par des modules.

```bash
ansible all -m ping
```
Teste la connexion à tous les serveurs. Chaque serveur doit répondre `pong` en vert. **Première commande à lancer.**
- `all` : la cible (un groupe, un serveur, ou `all`).
- `-m ping` : (*module*) le module à utiliser. Ce n'est pas un ping réseau, il teste SSH + Python.

```bash
ansible web -a "uptime"
```
Lance la commande `uptime` sur les serveurs du groupe `web`.
- `-a "..."` : (*arguments*) la commande ou les paramètres du module.

```bash
ansible web -m apt -a "name=htop state=present" -b
```
Installe `htop` sur les serveurs `web`.
- `-m apt` : module de gestion des paquets Debian/Ubuntu.
- `name=htop` : le paquet.
- `state=present` : doit être installé (`absent` pour le désinstaller).
- `-b` : (*become*) passe root. Inutile si `become = True` dans `ansible.cfg`.

**Les couleurs du résultat**
- 🟢 **vert** (`ok`) : déjà bon, rien changé.
- 🟡 **jaune** (`changed`) : Ansible a modifié quelque chose.
- 🔴 **rouge** (`failed` / `unreachable`) : erreur ou serveur injoignable.

---

## 6. Playbook

**Vocabulaire**
- **Playbook** : un fichier YAML qui décrit une liste de choses à faire sur des serveurs. C'est le cœur d'Ansible.
- **YAML** : format de fichier basé sur l'**indentation** (2 espaces, jamais de tabulation). Une erreur d'espace = une erreur de lecture.
- **Play** : un bloc du playbook = « sur ces serveurs, fais ces tâches ».
- **Tâche** (*task*) : une action, qui utilise un module.
- **Handler** : une tâche qui ne se lance **que si** une autre tâche a changé quelque chose (ex : redémarrer nginx seulement si sa conf a changé).

Fichier `site.yml` : installer et démarrer nginx sur les serveurs web.

```yaml
- name: Configurer les serveurs web
  hosts: web
  become: true

  tasks:
    - name: Installer nginx
      apt:
        name: nginx
        state: present
        update_cache: true

    - name: Copier la page d'accueil
      copy:
        src: files/index.html
        dest: /var/www/html/index.html
      notify: Redémarrer nginx

    - name: Démarrer nginx au boot
      service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Redémarrer nginx
      service:
        name: nginx
        state: restarted
```
- `hosts: web` : la cible (groupe de l'inventaire).
- `become: true` : passe root pour ce play.
- `name:` : une description, affichée pendant l'exécution. Toujours en mettre une.
- `apt` : installe le paquet. `update_cache: true` fait un `apt update` avant.
- `copy` : copie un fichier du PC (`src`) vers le serveur (`dest`).
- `notify` : prévient le handler `Redémarrer nginx` **si** le fichier a changé.
- `service` : gère un service. `started` = démarré, `enabled: true` = lancé au démarrage.

```bash
ansible-playbook site.yml --syntax-check
```
Vérifie juste que le fichier est bien écrit (YAML, indentation), sans rien lancer.

```bash
ansible-playbook site.yml --check --diff
```
Fait une **simulation** : montre ce qui changerait, sans rien modifier sur les serveurs.
- `--check` : mode test, aucune modification.
- `--diff` : affiche les différences dans les fichiers.

```bash
ansible-playbook site.yml
```
Lance le playbook pour de vrai. À la fin, le **PLAY RECAP** résume par serveur : `ok`, `changed`, `failed`.

Options utiles :
- `--limit web1` : ne lance que sur le serveur `web1`.
- `-v` / `-vvv` : (*verbose*) plus de détails, utile quand ça plante.
- `--ask-become-pass` (ou `-K`) : demande le mot de passe `sudo` si l'utilisateur en a besoin.

---

## 7. Variables

**Vocabulaire**
- **Variable** : une valeur qu'on nomme une fois et qu'on réutilise, pour ne pas l'écrire en dur partout.
- `{{ variable }}` : la façon de l'utiliser (entre doubles accolades, et **entre guillemets** si la ligne commence par elle).
- **group_vars / host_vars** : dossiers où on range les variables par groupe ou par serveur.
- **Template** : un fichier modèle (`.j2`) dans lequel Ansible remplace les variables avant de l'envoyer.
- **Facts** : les infos qu'Ansible récupère tout seul sur chaque serveur (OS, IP, mémoire…), ex : `{{ ansible_hostname }}`.

Dans le playbook :

```yaml
- name: Configurer les serveurs web
  hosts: web
  become: true
  vars:
    paquets:
      - nginx
      - curl
    port_web: 80

  tasks:
    - name: Installer les paquets
      apt:
        name: "{{ paquets }}"
        state: present
```
- `vars:` : déclare les variables du play.
- `paquets` : une liste, installée en une seule tâche.

Mieux : les ranger par groupe, dans `group_vars/web.yml` (le nom du fichier = le nom du groupe) :

```yaml
port_web: 8080
message: "Bienvenue sur {{ inventory_hostname }}"
```
Ces variables s'appliquent automatiquement à tous les serveurs du groupe `web`. `group_vars/all.yml` vaut pour tous.

**Template** : fichier `templates/index.html.j2`

```html
<h1>{{ message }}</h1>
<p>Serveur : {{ ansible_hostname }}</p>
```

```yaml
    - name: Générer la page d'accueil
      template:
        src: templates/index.html.j2
        dest: /var/www/html/index.html
```
- `template` : comme `copy`, mais remplace les `{{ }}` par leur valeur pour chaque serveur.

```bash
ansible web1 -m setup
```
Affiche tous les **facts** du serveur `web1` (très long). Utile pour trouver le nom d'une info.
- `-m setup` : module qui récupère les facts.

---

## 8. Rôles

**Vocabulaire**
- **Rôle** : un dossier qui regroupe tout ce qu'il faut pour une fonction (ex : `nginx`, `mysql`) : tâches, fichiers, templates, variables. On le range une fois, on le réutilise partout.
- **Ansible Galaxy** : le site où on trouve des rôles tout faits par la communauté.

```bash
ansible-galaxy init roles/nginx
```
Crée la structure d'un rôle `nginx` dans le dossier `roles/`.
- `init` : crée un rôle vide avec tous ses dossiers.

Structure créée (on garde seulement les dossiers utiles) :

```
roles/nginx/
├── tasks/main.yml       ← les tâches (obligatoire)
├── handlers/main.yml    ← les handlers
├── templates/           ← les fichiers .j2
├── files/               ← les fichiers à copier tels quels
└── defaults/main.yml    ← les variables par défaut
```

`roles/nginx/tasks/main.yml` : on y met **juste la liste des tâches** (sans `hosts`, sans `tasks:`).

```yaml
- name: Installer nginx
  apt:
    name: nginx
    state: present

- name: Générer la page d'accueil
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
  notify: Redémarrer nginx
```
- Dans un rôle, `src:` cherche tout seul dans `templates/` ou `files/` du rôle.

Le playbook `site.yml` devient très court :

```yaml
- name: Serveurs web
  hosts: web
  become: true
  roles:
    - nginx

- name: Serveurs de base de données
  hosts: bdd
  become: true
  roles:
    - mysql
```
- `roles:` : la liste des rôles à appliquer sur ces serveurs.

```bash
ansible-galaxy role install geerlingguy.mysql
```
Télécharge un rôle tout fait depuis Ansible Galaxy (ici MySQL, très utilisé) dans le dossier des rôles.

---

## 9. Mots de passe (Vault)

**Vocabulaire**
- **Ansible Vault** : chiffre un fichier de variables qui contient des secrets (mots de passe, clés). Le fichier peut aller sur Git sans risque.
- **Mot de passe vault** : le mot de passe qui sert à chiffrer / déchiffrer. Lui ne va **jamais** sur Git.

```bash
ansible-vault create group_vars/bdd/vault.yml
```
Crée un fichier chiffré et l'ouvre dans l'éditeur. Demande d'abord un mot de passe vault.
- Dedans, on écrit des variables normales : `mysql_root_password: "secret"`.

```bash
ansible-vault edit group_vars/bdd/vault.yml
```
Ouvre le fichier chiffré pour le modifier (il reste chiffré sur le disque).

```bash
ansible-playbook site.yml --ask-vault-pass
```
Lance le playbook en demandant le mot de passe vault pour lire les secrets.
- `--ask-vault-pass` : demande le mot de passe au lancement.

---

## 10. Le projet complet

```
mon-projet/
├── ansible.cfg           ← réglages (partie 3)
├── inventory.ini         ← les serveurs (partie 4)
├── site.yml              ← le playbook principal (partie 6)
├── group_vars/
│   ├── all.yml           ← variables pour tous (partie 7)
│   ├── web.yml           ← variables du groupe web
│   └── bdd/
│       └── vault.yml     ← secrets chiffrés (partie 9)
└── roles/
    └── nginx/            ← un rôle (partie 8)
```

L'ordre pour démarrer de zéro :
1. Installer Ansible et copier sa clé SSH sur les serveurs.
2. Écrire `ansible.cfg` et `inventory.ini`.
3. Tester : `ansible all -m ping`.
4. Écrire le playbook, le vérifier avec `--check`, puis le lancer.
5. Quand il grossit : ranger les variables dans `group_vars/` et les tâches dans des rôles.

---

## 11. Aide-mémoire

| Je veux… | Commande |
|---|---|
| Vérifier l'installation | `ansible --version` |
| Copier ma clé SSH sur un serveur | `ssh-copy-id user@ip` |
| Voir mon inventaire | `ansible-inventory --graph` |
| Tester la connexion | `ansible all -m ping` |
| Lancer une commande partout | `ansible all -a "commande"` |
| Vérifier la syntaxe d'un playbook | `ansible-playbook site.yml --syntax-check` |
| Simuler sans rien changer | `ansible-playbook site.yml --check --diff` |
| Lancer un playbook | `ansible-playbook site.yml` |
| Lancer sur un seul serveur | `ansible-playbook site.yml --limit web1` |
| Voir les infos d'un serveur | `ansible web1 -m setup` |
| Créer un rôle | `ansible-galaxy init roles/nom` |
| Installer un rôle Galaxy | `ansible-galaxy role install auteur.nom` |
| Créer / modifier un secret | `ansible-vault create fichier.yml` / `ansible-vault edit fichier.yml` |
| Lancer avec des secrets | `ansible-playbook site.yml --ask-vault-pass` |
