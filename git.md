# FEX : Git

> **En une phrase :** Git garde l'historique de ton projet. Tu enregistres des versions (des **commits**) et tu les envoies sur un serveur (GitHub, GitLab…).

---

## 1. Le principe en 3 étapes

```
fichiers modifiés  ──git add──▶  prêts à enregistrer  ──git commit──▶  historique local  ──git push──▶  GitHub
```

1. `git add` : je choisis ce que je veux enregistrer.
2. `git commit` : j'enregistre une version avec un message.
3. `git push` : j'envoie mes versions sur le serveur.

---

## 2. Configuration (une seule fois)

```bash
git config --global user.name "Prénom Nom"
git config --global user.email "moi@exemple.com"
```
Indique ton nom et ton email, qui seront écrits dans chaque commit.
- `--global` : le réglage vaut pour tous tes projets sur cette machine.

---

## 3. Démarrer

```bash
git clone https://github.com/equipe/projet.git
```
Télécharge un projet existant (avec tout son historique) dans un nouveau dossier.

```bash
git init
```
Transforme le dossier courant en projet Git (crée un dossier caché `.git`).

```bash
git remote add origin https://github.com/moi/projet.git
```
Relie ton projet local à un dépôt GitHub. `origin` est le nom qu'on donne à ce serveur (c'est le nom habituel).

---

## 4. Tous les jours

```bash
git status
```
Montre où tu en es : fichiers modifiés, nouveaux, prêts à enregistrer. **À taper tout le temps.**

```bash
git add .
```
Prépare **toutes** les modifications du dossier pour le prochain commit.
- `.` : « tout le dossier courant ». On peut mettre un nom de fichier à la place (`git add fichier.md`).

```bash
git commit -m "Ajoute la FEX Git"
```
Enregistre une version avec ce qui a été préparé par `git add`.
- `-m "..."` : (*message*) décrit ce que tu as changé.

```bash
git push
```
Envoie tes commits sur le serveur.
- La **première fois**, il faut dire où envoyer : `git push -u origin main`
  - `origin` : le serveur.
  - `main` : la branche à envoyer.
  - `-u` : mémorise ce choix, ensuite `git push` tout court suffit.

```bash
git pull
```
Récupère les nouveautés du serveur (par exemple ce qu'un collègue a poussé). À faire avant de commencer à travailler.

```bash
git log --oneline
```
Affiche l'historique des commits.
- `--oneline` : un commit par ligne, plus lisible.

---

## 5. Les branches

Une branche permet de travailler sur quelque chose sans toucher à la version principale (`main`).

```bash
git switch -c ma-branche
```
Crée la branche `ma-branche` et se place dessus.
- `-c` : (*create*) crée la branche.

```bash
git switch main
```
Revient sur la branche `main`.

```bash
git merge ma-branche
```
Ramène le travail de `ma-branche` dans la branche où tu es (donc fais `git switch main` avant).

---

## 6. Le fichier .gitignore

Fichier à la racine du projet qui liste ce que Git doit **ignorer** :

```gitignore
.env
node_modules/
*.log
```
- `.env` : un fichier précis (les mots de passe ne vont **jamais** sur Git).
- `node_modules/` : tout un dossier.
- `*.log` : tous les fichiers qui finissent par `.log`.

---

## 7. Aide-mémoire

| Je veux… | Commande |
|---|---|
| Voir où j'en suis | `git status` |
| Préparer mes modifs | `git add .` |
| Enregistrer une version | `git commit -m "message"` |
| Envoyer sur GitHub | `git push` (1re fois : `git push -u origin main`) |
| Récupérer les nouveautés | `git pull` |
| Voir l'historique | `git log --oneline` |
| Créer une branche | `git switch -c nom` |
| Changer de branche | `git switch nom` |
| Fusionner une branche | `git merge nom` |
