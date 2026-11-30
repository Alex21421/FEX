# FEX : Git

> **Thème :** Versionnage
> **En une phrase :** Git enregistre l'historique des modifications d'un projet, permet de revenir en arrière et de travailler à plusieurs sur le même code sans se marcher dessus.

---

## 1. C'est quoi Git ?

Git est un **gestionnaire de versions** : à chaque étape importante, on prend une « photo » du projet (un **commit**). On peut ensuite consulter l'historique, comparer, annuler, et partager son travail via un serveur distant (GitHub, GitLab, Bitbucket…).

Le problème qu'il résout : *« projet_final_v2_corrigé_VRAI.zip »*.
Avec Git, il n'y a qu'un seul dossier, et tout l'historique est dedans (dans le dossier caché `.git`).

---

## 2. Les notions clés

| Notion | Explication simple | Analogie |
|---|---|---|
| **Dépôt (repository)** | Dossier suivi par Git, avec tout son historique (dans `.git`). | Un classeur d'archives |
| **Commit** | Une photo du projet à un instant donné, avec un message qui explique le changement. | Une sauvegarde nommée |
| **Zone de staging (index)** | Liste des modifications qu'on a choisies pour le **prochain** commit. | Le panier avant de payer |
| **Branche** | Une ligne de travail indépendante. On développe dessus sans toucher à la branche principale. | Une copie de brouillon |
| **`main`** | Nom habituel de la branche principale (anciennement `master`). | La version officielle |
| **Remote (`origin`)** | Le dépôt distant (sur GitHub, GitLab…). `origin` est son nom par défaut. | Le serveur de sauvegarde partagé |
| **Merge** | Fusionner une branche dans une autre. | Recopier le brouillon au propre |

### Le cycle de vie d'un fichier

```
 Dossier de travail      Staging (index)        Dépôt local         Dépôt distant
 (fichiers modifiés)  →  (prêt à commiter)  →  (historique)    →   (GitHub/GitLab)
                 git add             git commit             git push
                                                       ←─────────────
                                                          git pull
```

---

## 3. Configuration initiale (une seule fois par machine)

```bash
git config --global user.name "Prénom Nom"
git config --global user.email "moi@exemple.com"
```
Indique qui tu es : ce nom et cet email sont écrits dans chaque commit.
- `config` : sous-commande qui lit ou modifie les réglages de Git.
- `--global` : le réglage s'applique à **tous** les dépôts de ton utilisateur (sinon, seulement au dépôt courant).
- `user.name` / `user.email` : le nom du réglage, suivi de sa valeur.

```bash
git config --global init.defaultBranch main
```
Les nouveaux dépôts créés avec `git init` auront une branche principale nommée `main`.

```bash
git config --global core.autocrlf true     # sous Windows
git config --global core.autocrlf input    # sous Linux / macOS
```
Gère les fins de ligne (Windows et Linux ne les codent pas pareil) pour éviter des fichiers « modifiés » alors qu'on n'y a pas touché.

```bash
git config --list
```
Affiche tous les réglages actifs. `--list` : liste au lieu de modifier.

---

## 4. Récupérer ou créer un dépôt

```bash
git clone https://github.com/equipe/projet.git
```
Télécharge un dépôt distant **avec tout son historique** dans un nouveau dossier `projet`.
- L'URL : adresse du dépôt (en HTTPS ou en SSH `git@github.com:equipe/projet.git`).
- Le remote `origin` est configuré automatiquement.
- Option : ajouter un nom de dossier à la fin (`git clone URL mondossier`) pour choisir où cloner.

```bash
git init
```
Transforme le dossier courant en dépôt Git (crée le dossier caché `.git`). À utiliser pour un **nouveau** projet.

```bash
git remote add origin https://github.com/equipe/projet.git
git remote -v
```
- `remote add origin URL` : relie le dépôt local à un dépôt distant, sous le nom `origin`.
- `-v` : (*verbose*) affiche les remotes avec leurs URL.

---

## 5. Le travail de tous les jours

### 5.1 Voir où on en est

```bash
git status
```
Affiche la branche courante, les fichiers modifiés, ceux qui sont dans le staging et ceux que Git ne suit pas encore. **La commande à taper tout le temps.**

```bash
git diff
git diff --staged
```
- `git diff` : montre ligne par ligne ce qui a changé **et n'est pas encore** dans le staging.
- `--staged` : montre ce qui **est** dans le staging (ce qui partira au prochain commit).

### 5.2 Préparer le commit

```bash
git add fichier.txt
git add .
```
Ajoute des modifications au staging.
- `fichier.txt` : un fichier précis (on peut en mettre plusieurs, ou un dossier).
- `.` : tout le dossier courant et ses sous-dossiers (nouveaux fichiers, modifs, suppressions).

```bash
git restore --staged fichier.txt
```
Retire `fichier.txt` du staging **sans perdre** les modifications (l'inverse de `git add`).

```bash
git restore fichier.txt
```
Annule les modifications non commitées du fichier : il revient à la version du dernier commit. ⚠️ Les modifications sont perdues.

### 5.3 Enregistrer : le commit

```bash
git commit -m "Ajoute la page de connexion"
```
Crée un commit avec tout ce qui est dans le staging.
- `-m "..."` : (*message*) le message du commit. Sans `-m`, Git ouvre un éditeur de texte pour l'écrire.
- Bon message : court, au présent, qui dit **ce que fait** le changement.

```bash
git commit -am "Corrige la faute de frappe"
```
- `-a` : (*all*) ajoute automatiquement au staging les fichiers **déjà suivis** et modifiés, puis commite. Ne prend pas les nouveaux fichiers.

```bash
git commit --amend -m "Nouveau message"
```
- `--amend` : remplace le dernier commit (pour corriger son message ou ajouter un fichier oublié). ⚠️ À faire uniquement si le commit n'a **pas encore été poussé**.

### 5.4 Consulter l'historique

```bash
git log --oneline --graph --all
```
Affiche la liste des commits.
- `--oneline` : un commit par ligne (identifiant court + message).
- `--graph` : dessine les branches et les fusions en ASCII.
- `--all` : montre toutes les branches, pas seulement la branche courante.

---

## 6. Synchroniser avec le dépôt distant

```bash
git push
git push -u origin main
```
Envoie tes commits locaux vers le dépôt distant.
- `origin` : le remote visé.
- `main` : la branche à envoyer.
- `-u` : (*set-upstream*) mémorise le lien entre ta branche locale et la branche distante. À faire **la première fois** pour une branche ; ensuite `git push` tout court suffit.

```bash
git pull
```
Récupère les nouveaux commits du dépôt distant **et** les fusionne dans ta branche courante. À faire avant de commencer à travailler.

```bash
git fetch
```
Récupère les nouveautés du distant **sans** les fusionner. Pratique pour regarder avant d'intégrer (`git log origin/main`).

> 💡 `git pull` = `git fetch` + `git merge`.
> ⚠️ Si `git push` est refusé (« rejected »), c'est que le distant a des commits que tu n'as pas : fais `git pull` puis relance `git push`.

---

## 7. Les branches

```bash
git branch
git branch -a
```
- `git branch` : liste les branches locales (la courante a une `*`).
- `-a` : (*all*) liste aussi les branches distantes.

```bash
git switch -c feature/login
```
Crée une nouvelle branche `feature/login` et se place dessus.
- `switch` : change de branche.
- `-c` : (*create*) crée la branche avant de s'y placer.

```bash
git switch main
```
Revient sur la branche `main`. Pense à commiter (ou mettre de côté) tes modifications avant.

> 💡 Dans les anciens tutos on voit `git checkout -b nom` (= `git switch -c nom`) et `git checkout nom` (= `git switch nom`). Ça marche toujours.

```bash
git merge feature/login
```
Fusionne la branche `feature/login` **dans la branche courante** (donc se placer sur `main` d'abord).

```bash
git branch -d feature/login
```
- `-d` : (*delete*) supprime la branche locale. Refuse si elle n'a pas été fusionnée. `-D` force la suppression.

### Workflow type d'une fonctionnalité

```bash
git switch main
git pull                          # partir d'une base à jour
git switch -c feature/login       # nouvelle branche
# ... coder ...
git add .
git commit -m "Ajoute la page de connexion"
git push -u origin feature/login  # envoyer la branche
# → ouvrir une Pull Request / Merge Request sur GitHub / GitLab
```

### Les conflits

Un conflit arrive quand deux branches ont modifié **les mêmes lignes**. Git s'arrête et marque le fichier :

```
<<<<<<< HEAD
ma version
=======
la version de l'autre branche
>>>>>>> feature/login
```

Pour le résoudre :
1. Ouvrir le fichier, garder la bonne version et **supprimer les marqueurs** `<<<<<<<`, `=======`, `>>>>>>>`.
2. `git add fichier` pour dire que le conflit est réglé.
3. `git commit` pour terminer la fusion.

Pour tout annuler et revenir avant la fusion : `git merge --abort`.

---

## 8. Le fichier .gitignore

Fichier texte à la racine du dépôt qui liste ce que Git doit **ignorer** (ne jamais suivre ni commiter).

```gitignore
# Dépendances (se réinstallent)
node_modules/
venv/

# Fichiers générés
dist/
build/
*.log

# Secrets : ne JAMAIS les commiter
.env

# Fichiers système / éditeur
.DS_Store
Thumbs.db
.vscode/
.idea/
```

| Syntaxe | Signification |
|---|---|
| `dossier/` | Ignore tout le dossier |
| `*.log` | Ignore tous les fichiers finissant par `.log` |
| `/config.txt` | Ignore `config.txt` seulement à la racine |
| `!important.log` | Exception : **ne pas** ignorer ce fichier |
| `# texte` | Commentaire |

> ⚠️ Le `.gitignore` n'agit que sur les fichiers **pas encore suivis**. Si un fichier a déjà été commité, il faut l'enlever du suivi :
> ```bash
> git rm --cached .env
> ```
> - `rm` : retire le fichier de Git.
> - `--cached` : le retire **seulement de Git**, le fichier reste sur ton disque.

💡 Des modèles prêts à l'emploi par langage : https://github.com/github/gitignore

---

## 9. Annuler / revenir en arrière

| Situation | Commande | Effet |
|---|---|---|
| Annuler les modifs d'un fichier (pas encore `add`) | `git restore fichier` | Le fichier revient au dernier commit ⚠️ modifs perdues |
| Retirer un fichier du staging | `git restore --staged fichier` | Les modifs restent dans le fichier |
| Mettre de côté son travail en cours | `git stash` puis `git stash pop` | `stash` range les modifs dans un tiroir, `pop` les ressort |
| Annuler un commit **déjà poussé** | `git revert <id>` | Crée un nouveau commit qui fait l'inverse (sans réécrire l'historique) |
| Annuler le dernier commit **pas encore poussé** | `git reset --soft HEAD~1` | Supprime le commit, garde les modifs dans le staging |

- `<id>` : l'identifiant du commit, visible avec `git log --oneline` (ex : `a1b2c3d`).
- `HEAD~1` : « un commit avant le commit actuel ».
- `--soft` : ne touche pas aux fichiers. (`--hard` efface aussi les modifications ⚠️ irréversible.)

---

## 10. Aide-mémoire

| Je veux… | Commande |
|---|---|
| Me présenter à Git | `git config --global user.name "Nom"` + `user.email` |
| Récupérer un projet | `git clone URL` |
| Démarrer un nouveau dépôt | `git init` |
| Voir l'état | `git status` |
| Voir les modifs | `git diff` |
| Préparer les modifs | `git add .` |
| Enregistrer | `git commit -m "message"` |
| Voir l'historique | `git log --oneline --graph` |
| Envoyer | `git push` (1re fois : `git push -u origin branche`) |
| Récupérer | `git pull` |
| Créer une branche et y aller | `git switch -c nom` |
| Changer de branche | `git switch nom` |
| Fusionner une branche | `git merge nom` |
| Mettre de côté | `git stash` / `git stash pop` |
| Annuler un commit poussé | `git revert <id>` |
| Ne plus suivre un fichier | `git rm --cached fichier` |
