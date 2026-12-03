# Guide Complet Git & GitHub — Workflow appliqué sur `pim`

Ce guide couvre le workflow du projet, puis toutes les commandes Git utiles, chacune avec son **cas d'usage**. La fin du document contient des scénarios concrets ("j'ai fait une erreur, que faire ?") et un aide-mémoire.

## Sommaire

1. [Cycle de vie d'une fonctionnalité](#1-cycle-de-vie-dune-fonctionnalité)
2. [Configuration initiale](#2-configuration-initiale)
3. [Démarrer : créer ou cloner un dépôt](#3-démarrer--créer-ou-cloner-un-dépôt)
4. [Inspecter l'état local](#4-inspecter-létat-local)
5. [Branches](#5-branches)
6. [Stager et commiter](#6-stager-et-commiter)
7. [Dépôts distants : fetch, pull, push](#7-dépôts-distants--fetch-pull-push)
8. [Intégrer des changements : merge, rebase, cherry-pick](#8-intégrer-des-changements--merge-rebase-cherry-pick)
9. [Résoudre les conflits](#9-résoudre-les-conflits)
10. [Pull Requests avec GitHub CLI (`gh`)](#10-pull-requests-avec-github-cli-gh)
11. [Annuler et corriger](#11-annuler-et-corriger)
12. [Stash : mettre de côté](#12-stash--mettre-de-côté)
13. [Tags et releases](#13-tags-et-releases)
14. [Enquêter : blame, bisect, recherche](#14-enquêter--blame-bisect-recherche)
15. [Nettoyage et maintenance](#15-nettoyage-et-maintenance)
16. [Scénarios : "j'ai un problème, que faire ?"](#16-scénarios--jai-un-problème-que-faire-)
17. [Conventions et règles d'or](#17-conventions-et-règles-dor)
18. [Aide-mémoire](#18-aide-mémoire)

---

## 1. Cycle de vie d'une fonctionnalité

1. **Isolation** : travailler sur une branche dédiée (`feat/...` ou `fix/...`), jamais directement sur `main`.
   ```bash
   git switch main && git pull origin main
   git switch -c feat/nom-de-la-fonctionnalite
   ```

2. **Validation locale (Gates)** : exécuter les vérifications avant tout commit (`check_py311`, `pytest`, `lint`, `build`).
   ```bash
   check_py311            # adapter au nom réel du script
   pytest
   npm run lint
   npm run build
   ```

3. **Commit atomique** : ne stager (`git add`) que les fichiers liés à la tâche.
   ```bash
   git add chemin/fichier1.py chemin/fichier2.py
   git commit -m "feat(estimation): description courte"
   ```

4. **Push & Pull Request (PR)** : publier la branche et ouvrir une PR documentée vers `main`.
   ```bash
   git push -u origin feat/nom-de-la-fonctionnalite
   gh pr create --base main --title "feat(estimation): ..." --body "Description, tests effectués, points d'attention"
   ```

5. **Revue de code (Code Review)** : corriger sur la **même branche** et pousser un nouveau commit. La PR se met à jour automatiquement.
   ```bash
   git add chemin/fichier_corrige.py
   git commit -m "fix(estimation): correction suite à la revue"
   git push
   ```

6. **Synchronisation finale** : mettre à jour la description de la PR (`Edit`) et poster un commentaire pour notifier le relecteur.
   ```bash
   gh pr edit <numero> --body "Description mise à jour"
   gh pr comment <numero> --body "Corrections poussées, prêt pour une nouvelle relecture."
   ```

7. **Nettoyage** : revenir sur `main`, récupérer le merge et supprimer la branche locale.
   ```bash
   git switch main
   git pull origin main
   git branch -d feat/nom-de-la-fonctionnalite
   git fetch --prune
   ```

---

## 2. Configuration initiale

À faire une seule fois par machine.

```bash
git config --global user.name "Ton Nom"
git config --global user.email "ton.email@exemple.com"
git config --global init.defaultBranch main      # Nom de la branche par défaut
git config --global pull.rebase false            # Comportement de git pull (merge par défaut)
git config --global core.editor "code --wait"    # Éditeur pour les messages (ici VS Code)
git config --global alias.st "status -s"         # Raccourci : git st
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --list                                # Voir toute la configuration
```

**Cas d'usage** : sans `user.name` et `user.email`, tes commits sont mal attribués. Les alias évitent de retaper des commandes longues.

---

## 3. Démarrer : créer ou cloner un dépôt

```bash
git init                                  # Transformer le dossier courant en dépôt Git
git clone https://github.com/org/pim.git  # Copier un dépôt existant
git clone <url> mon-dossier               # Cloner dans un dossier au nom choisi
git clone --depth 1 <url>                 # Clone léger : seulement le dernier commit
```

**Cas d'usage** :
- `init` : tu démarres un projet from scratch.
- `clone` : tu rejoins un projet existant (cas le plus courant).
- `--depth 1` : tu veux juste le code, sans l'historique (CI, dépôt très lourd).

---

## 4. Inspecter l'état local

```bash
git status                  # État détaillé (fichiers modifiés, stagés, non suivis)
git status -s               # Version courte : M = modifié, A = ajouté, ?? = non suivi
git diff                    # Modifications non stagées, ligne par ligne
git diff --staged           # Ce qui est stagé (ce qui sera commité)
git diff main..feat/x       # Différences entre deux branches
git diff HEAD~1             # Différences avec le commit précédent
git log                     # Historique complet
git log -n 5 --oneline      # 5 derniers commits, une ligne chacun
git log --oneline --graph --decorate --all   # Vue en arbre de toutes les branches
git log --author="Nom"      # Commits d'une personne
git log -- chemin/fichier   # Historique d'un seul fichier
git show <commit>           # Détail d'un commit (message + modifications)
git show HEAD               # Détail du dernier commit
```

**Cas d'usage** :
- `git status -s` + `git diff` : à lancer **avant chaque commit** pour vérifier ce que tu vas enregistrer.
- `git diff --staged` : vérifier une dernière fois après `git add`.
- `git log --graph` : comprendre où en sont les branches les unes par rapport aux autres.
- `git log -- fichier` : savoir qui a modifié un fichier et quand.

---

## 5. Branches

```bash
git branch                       # Lister les branches locales
git branch -a                    # Lister locales + distantes (* = branche active)
git branch -vv                   # Avec le dernier commit et la branche distante suivie
git switch -c feat/ma-feature    # Créer ET se placer dessus
git switch main                  # Changer de branche
git switch -                     # Revenir à la branche précédente
git branch -m ancien nouveau     # Renommer une branche
git branch -d feat/x             # Supprimer (refuse si non fusionnée)
git branch -D feat/x             # Supprimer de force
git push origin --delete feat/x  # Supprimer la branche distante
```

### `git switch` ou `git checkout` ?

Ce guide utilise `git switch`. `git checkout` fait trop de choses différentes : il sert à changer de branche, mais aussi à restaurer des fichiers. Une faute de frappe peut donc avoir un effet inattendu, par exemple écraser des modifications non commitées.

Depuis Git 2.23, cette commande a été séparée en deux :

| Besoin | Ancienne commande | Commande actuelle |
|---|---|---|
| Changer de branche | `git checkout main` | `git switch main` |
| Créer et changer de branche | `git checkout -b feat/x` | `git switch -c feat/x` |
| Restaurer un fichier | `git checkout -- fichier` | `git restore fichier` |

`git checkout` fonctionne toujours, et beaucoup de tutoriels l'utilisent encore. Si ton équipe préfère cette commande, remplace `switch` par `checkout` (et `-c` par `-b`) : le résultat est le même pour changer de branche.

**Cas d'usage** :
- Une branche par tâche : si une fonctionnalité échoue, `main` reste intact.
- `branch -d` plutôt que `-D` : Git te protège si la branche contient du travail non fusionné.
- Convention de nommage : `feat/...` (nouveauté), `fix/...` (correction), `refactor/...`, `docs/...`, `test/...`.

---

## 6. Stager et commiter

```bash
git add fichier1 fichier2         # Stager des fichiers précis
git add dossier/                  # Stager un dossier
git add -p                        # Choisir morceau par morceau ce qu'on stage
git restore --staged fichier      # Retirer un fichier du staging (garde les modifications)
git commit -m "feat(scope): message"        # Commit avec message
git commit                        # Ouvre l'éditeur pour un message détaillé
git commit --amend --no-edit      # Ajouter les fichiers stagés au dernier commit
git commit --amend -m "nouveau message"     # Corriger le message du dernier commit
git commit --allow-empty -m "chore: relance CI"   # Commit vide (relancer la CI)
```

> Éviter `git add .` et `git add -A` : ils embarquent des fichiers sans rapport avec la tâche (logs, `.env`, fichiers temporaires).

**Cas d'usage** :
- `add -p` : un fichier contient deux modifications sans rapport. Tu stages et commites chacune séparément pour des commits atomiques.
- `--amend` : tu as oublié un fichier ou fait une faute dans le message. **Uniquement si le commit n'est pas encore poussé.**
- `.gitignore` : liste les fichiers que Git doit ignorer.

```gitignore
# Exemple de .gitignore
.env
__pycache__/
node_modules/
*.log
dist/
```

```bash
git rm --cached fichier           # Arrêter de suivre un fichier déjà commité (le garde sur le disque)
git mv ancien.py nouveau.py       # Renommer/déplacer un fichier en gardant l'historique
```

---

## 7. Dépôts distants : fetch, pull, push

```bash
git remote -v                          # Voir les dépôts distants configurés
git remote add origin <url>            # Ajouter un dépôt distant
git remote set-url origin <nouvelle-url>  # Changer l'URL
git fetch origin                       # Télécharger les nouveautés SANS toucher à ton code
git fetch --prune                      # + supprimer les références aux branches distantes disparues
git pull origin main                   # fetch + merge dans la branche courante
git pull --rebase origin main          # fetch + rebase (historique linéaire)
git push -u origin feat/x              # Premier push : publie et lie la branche
git push                               # Push suivant (branche déjà liée)
git push --force-with-lease            # Push forcé sécurisé (après un rebase ou un amend)
```

**Cas d'usage** :
- `fetch` vs `pull` : `fetch` est sans risque, il met juste à jour ta vue du distant. `pull` modifie ton code local. En cas de doute, fais `fetch` puis `git log origin/main` pour regarder avant d'intégrer.
- `--force-with-lease` plutôt que `--force` : refuse d'écraser si quelqu'un d'autre a poussé entre-temps.
- **Ne jamais forcer un push sur `main`.**

---

## 8. Intégrer des changements : merge, rebase, cherry-pick

### Merge

```bash
git switch main
git merge feat/x              # Fusionner feat/x dans main
git merge --no-ff feat/x      # Forcer un commit de merge (garde la trace de la branche)
git merge --abort             # Annuler un merge en cours (conflits)
```

### Rebase

```bash
git fetch origin
git rebase origin/main        # Rejouer tes commits au-dessus du main à jour
git rebase -i HEAD~3          # Réécrire les 3 derniers commits (squash, reword, drop...)
git rebase --continue         # Continuer après résolution d'un conflit
git rebase --abort            # Annuler le rebase
```

### Cherry-pick

```bash
git cherry-pick <commit>      # Copier un commit précis sur la branche courante
```

**Cas d'usage** :
- **Merge** : intégrer une branche terminée. Il conserve l'historique tel quel.
- **Rebase** : ta branche est en retard sur `main` et tu veux la remettre à jour proprement. À ne faire que sur **tes** branches non partagées. Après un rebase, il faut un `git push --force-with-lease`.
- **`rebase -i`** : nettoyer avant PR. Exemple : fusionner 5 commits "wip" en un seul (`squash`), ou corriger un message (`reword`).
- **Cherry-pick** : tu as besoin d'un seul correctif d'une autre branche (hotfix) sans tout fusionner.

---

## 9. Résoudre les conflits

Un conflit apparaît quand deux personnes modifient les mêmes lignes.

```bash
git status                    # Repérer les fichiers "both modified"
```

Dans le fichier, Git insère des marqueurs :

```text
<<<<<<< HEAD
version de ta branche
=======
version de l'autre branche
>>>>>>> origin/main
```

Marche à suivre :

1. Ouvrir le fichier, choisir (ou combiner) les deux versions, **supprimer les marqueurs**.
2. Tester que le code fonctionne.
3. Finaliser :

```bash
git add fichier_resolu
git rebase --continue         # si tu étais en rebase
# ou
git commit                    # si tu étais en merge
```

```bash
git checkout --ours fichier   # Garder ta version (en merge)
git checkout --theirs fichier # Garder la version de l'autre (en merge)
git rebase --abort            # Tout annuler et revenir à l'état initial
git merge --abort
```

> Attention : en **rebase**, `--ours` et `--theirs` sont inversés par rapport au merge. Vérifie le résultat à chaque fois.

**Cas d'usage** : tu rebases ta branche sur `main` et deux commits touchent la même fonction. Tu résous, `git add`, `git rebase --continue`, puis `git push --force-with-lease`.

---

## 10. Pull Requests avec GitHub CLI (`gh`)

```bash
gh auth login                                  # Se connecter à GitHub
gh pr create --base main --title "..." --body "..."   # Ouvrir une PR
gh pr create --draft                           # PR en brouillon (pas prête à relire)
gh pr list                                     # Lister les PR ouvertes
gh pr status                                   # Mes PR et celles qui me concernent
gh pr view <numero> --web                      # Ouvrir dans le navigateur
gh pr checkout <numero>                        # Récupérer la branche d'une PR pour la tester
gh pr diff <numero>                            # Voir les modifications
gh pr checks <numero>                          # État de la CI
gh pr edit <numero> --body "..."               # Modifier titre / description
gh pr comment <numero> --body "..."            # Poster un commentaire
gh pr review <numero> --approve                # Approuver
gh pr review <numero> --request-changes --body "..."   # Demander des modifications
gh pr merge <numero> --squash --delete-branch  # Fusionner (squash) et supprimer la branche
gh pr ready <numero>                           # Passer un brouillon en "prêt à relire"
```

**Cas d'usage** :
- `--draft` : tu veux montrer l'avancement ou lancer la CI avant que ce soit prêt.
- `pr checkout` : tu relis la PR d'un collègue et veux exécuter son code en local.
- `--squash` : transforme tous les commits de la PR en un seul sur `main`, pour un historique lisible.

Modèle de description de PR :

```markdown
## Contexte
Pourquoi ce changement ?

## Changements
- Point 1
- Point 2

## Tests
- [ ] pytest OK
- [ ] lint OK
- [ ] build OK

## Points d'attention pour la relecture
```

---

## 11. Annuler et corriger

Choisir la bonne commande selon **où en sont tes modifications** :

| Situation | Commande |
|---|---|
| Modifié, pas stagé : je veux tout jeter | `git restore fichier` |
| Stagé : je veux dé-stager | `git restore --staged fichier` |
| Commité, pas poussé : défaire le commit, garder le code | `git reset --soft HEAD~1` |
| Commité, pas poussé : défaire et dé-stager | `git reset HEAD~1` |
| Commité, pas poussé : tout jeter | `git reset --hard HEAD~1` |
| Commité ET poussé : annuler proprement | `git revert <commit>` |

```bash
git restore fichier               # Annule les modifications non commitées (IRRÉVERSIBLE)
git restore --source=HEAD~2 fichier   # Récupérer un fichier tel qu'il était 2 commits plus tôt
git reset --soft HEAD~1           # Défait le commit, garde les modifications stagées
git reset HEAD~1                  # Défait le commit, garde les modifications non stagées
git reset --hard HEAD~1           # Défait le commit ET supprime les modifications (dangereux)
git revert <commit>               # Crée un nouveau commit qui annule celui visé
git revert -m 1 <commit-merge>    # Annuler un commit de merge
git clean -n                      # Voir quels fichiers non suivis seraient supprimés
git clean -fd                     # Les supprimer pour de bon
git reflog                        # Journal de tous les déplacements de HEAD (filet de sécurité)
```

**Cas d'usage** :
- **`reset`** réécrit l'historique : à utiliser seulement sur des commits **non poussés**.
- **`revert`** ajoute un commit d'annulation : la bonne option pour un commit **déjà poussé** ou déjà sur `main`.
- **`reflog`** : tu as fait un `reset --hard` par erreur ? Le commit n'est pas perdu. Cherche-le dans `git reflog`, puis `git reset --hard <hash>` pour le retrouver.
- Toujours lancer `git clean -n` avant `git clean -fd`.

---

## 12. Stash : mettre de côté

```bash
git stash                         # Mettre de côté les modifications en cours
git stash push -m "wip estimation"   # Avec un nom
git stash -u                      # Inclure aussi les fichiers non suivis
git stash list                    # Voir les stash
git stash show -p stash@{0}       # Voir le contenu d'un stash
git stash pop                     # Réappliquer le dernier stash ET le supprimer
git stash apply stash@{1}         # Réappliquer un stash en le gardant
git stash drop stash@{0}          # Supprimer un stash
git stash clear                   # Tout supprimer
```

**Cas d'usage** : tu codes une fonctionnalité et on te demande un correctif urgent. Tu fais `git stash`, tu changes de branche, tu corriges, tu reviens, puis `git stash pop` pour reprendre là où tu en étais.

---

## 13. Tags et releases

```bash
git tag                           # Lister les tags
git tag v1.2.0                    # Tag léger
git tag -a v1.2.0 -m "Version 1.2.0"   # Tag annoté (recommandé : date, auteur, message)
git push origin v1.2.0            # Publier un tag
git push origin --tags            # Publier tous les tags
git tag -d v1.2.0                 # Supprimer un tag local
git push origin --delete v1.2.0   # Supprimer un tag distant
gh release create v1.2.0 --title "v1.2.0" --notes "Notes de version"   # Release GitHub
```

**Cas d'usage** : marquer une version livrée en production pour pouvoir y revenir (`git switch --detach v1.2.0`) ou comparer deux versions (`git diff v1.1.0..v1.2.0`).

---

## 14. Enquêter : blame, bisect, recherche

```bash
git blame fichier                 # Qui a modifié chaque ligne, et dans quel commit
git blame -L 20,40 fichier        # Seulement les lignes 20 à 40
git log -S"nom_fonction"          # Commits qui ont ajouté/supprimé ce texte
git log -p -- fichier             # Historique d'un fichier avec les modifications
git grep "texte"                  # Chercher dans les fichiers suivis
git grep -n "TODO"                # Avec numéros de ligne
git bisect start                  # Chercher quel commit a introduit un bug
git bisect bad                    # Le commit actuel est mauvais
git bisect good <commit>          # Ce commit était bon
# Git propose des commits à tester : répondre "good" ou "bad" à chaque fois
git bisect reset                  # Terminer et revenir à l'état initial
```

**Cas d'usage** :
- `blame` : comprendre pourquoi une ligne bizarre existe (et demander à la bonne personne).
- `log -S` : retrouver quand une fonction a été supprimée.
- `bisect` : un test passait il y a 2 semaines et échoue aujourd'hui. Git trouve le commit fautif par recherche dichotomique en quelques étapes.

---

## 15. Nettoyage et maintenance

```bash
git fetch --prune                 # Retirer les références aux branches distantes supprimées
git branch --merged main          # Branches déjà fusionnées dans main (supprimables)
git branch --no-merged main       # Branches pas encore fusionnées
git gc                            # Nettoyer et compacter le dépôt
git count-objects -vH             # Taille du dépôt
git remote prune origin           # Équivalent de fetch --prune pour un remote
```

**Cas d'usage** : après quelques semaines, `git branch --merged main` liste les branches obsolètes. Tu les supprimes avec `git branch -d` pour garder un dépôt propre.

---

## 16. Scénarios : "j'ai un problème, que faire ?"

### J'ai commité sur `main` au lieu d'une branche (pas encore poussé)

```bash
git branch feat/ma-feature        # Crée une branche au commit actuel
git reset --hard origin/main      # Remet main comme le distant
git switch feat/ma-feature        # Ton travail est sur la bonne branche
```

### J'ai oublié un fichier dans mon dernier commit (pas poussé)

```bash
git add fichier_oublie
git commit --amend --no-edit
```

### Mon message de commit est mauvais (pas poussé)

```bash
git commit --amend -m "feat(estimation): message correct"
```

### J'ai commité des fichiers que je ne voulais pas (pas poussé)

```bash
git reset --soft HEAD~1           # Défait le commit, garde tout stagé
git restore --staged mauvais_fichier
git commit -m "feat: message"
```

### J'ai poussé un mauvais commit sur ma branche

```bash
git revert <commit>               # Crée un commit d'annulation
git push
```
Ou, sur **ta** branche personnelle uniquement : `git reset --hard HEAD~1` puis `git push --force-with-lease`.

### Ma branche est en retard sur `main`

```bash
git fetch origin
git rebase origin/main            # ou : git merge origin/main
git push --force-with-lease       # nécessaire après un rebase
```

### J'ai fait un `reset --hard` par erreur

```bash
git reflog                        # Trouver le hash du commit perdu
git reset --hard <hash>
```

### J'ai poussé un secret (mot de passe, clé API, `.env`)

1. **Révoquer immédiatement le secret** (le changer chez le fournisseur). Le supprimer du code ne suffit pas, il reste dans l'historique et peut déjà avoir été copié.
2. Retirer le fichier du suivi : `git rm --cached .env`, ajouter `.env` au `.gitignore`, commiter.
3. Nettoyer l'historique avec un outil dédié (`git filter-repo` ou BFG Repo-Cleaner), puis forcer le push avec l'accord de l'équipe.

### Je dois corriger un bug urgent en prod pendant que je code autre chose

```bash
git stash -u                      # Mettre le travail de côté
git switch main && git pull origin main
git switch -c fix/bug-urgent
# ... corriger, tester ...
git add fichier && git commit -m "fix: bug urgent"
git push -u origin fix/bug-urgent
gh pr create --base main
git switch feat/ma-feature
git stash pop                     # Reprendre le travail
```

### Je veux récupérer un seul commit d'une autre branche

```bash
git switch ma-branche
git cherry-pick <hash>
```

### Je veux annuler un merge déjà poussé sur `main`

```bash
git revert -m 1 <hash-du-merge>
git push
```

### Je veux voir ce qu'un collègue a fait sans toucher à mon code

```bash
git fetch origin
git log origin/feat/sa-branche --oneline
git diff main..origin/feat/sa-branche
```

### Je veux tester la PR d'un collègue

```bash
gh pr checkout <numero>
pytest
git switch main                   # Pour revenir
```

### Mon `git pull` produit un commit de merge inutile

```bash
git pull --rebase origin main     # Historique linéaire
git config --global pull.rebase true   # Pour en faire le comportement par défaut
```

### J'ai supprimé une branche par erreur

```bash
git reflog                        # Retrouver le dernier commit de la branche
git switch -c feat/recuperee <hash>
```

---

## 17. Conventions et règles d'or

### Format des messages de commit (Conventional Commits)

```text
type(scope): description courte à l'impératif

Corps optionnel : pourquoi ce changement.
```

| Type | Usage |
|---|---|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `refactor` | Réorganisation sans changer le comportement |
| `test` | Ajout ou modification de tests |
| `docs` | Documentation |
| `chore` | Maintenance (dépendances, config) |
| `perf` | Amélioration de performance |

Exemples : `feat(estimation): ajout du barème Apple Silicon`, `fix(lots): verrouiller les lots après envoi_pim`.

### Règles d'or

1. **Jamais de commit direct sur `main`** : toujours une branche et une PR.
2. **Un commit = une idée.** Commits atomiques, faciles à relire et à annuler.
3. **Valider en local avant de commiter** (`pytest`, lint, build).
4. **`git status` et `git diff` avant chaque commit.**
5. **Pas de `git add .`** : stager les fichiers un par un.
6. **Ne jamais réécrire l'historique partagé** (`reset`, `rebase`, `--force`) sur `main` ou une branche utilisée par d'autres.
7. **`--force-with-lease`, jamais `--force`.**
8. **Aucun secret dans Git** : `.env` dans le `.gitignore`.
9. **Pull avant de commencer à travailler**, pour éviter les conflits.
10. **En cas de doute, `git reflog`** : presque rien n'est définitivement perdu.

---

## 18. Aide-mémoire

| Je veux... | Commande |
|---|---|
| Voir l'état | `git status -s` |
| Voir mes modifications | `git diff` / `git diff --staged` |
| Créer une branche | `git switch -c feat/x` |
| Changer de branche | `git switch nom` |
| Stager des fichiers | `git add fichier` |
| Commiter | `git commit -m "type(scope): msg"` |
| Corriger le dernier commit | `git commit --amend` |
| Publier une branche | `git push -u origin feat/x` |
| Récupérer sans fusionner | `git fetch` |
| Récupérer et fusionner | `git pull` |
| Mettre à jour ma branche | `git rebase origin/main` |
| Fusionner une branche | `git merge feat/x` |
| Copier un commit | `git cherry-pick <hash>` |
| Jeter des modifications | `git restore fichier` |
| Défaire un commit local | `git reset --soft HEAD~1` |
| Annuler un commit poussé | `git revert <hash>` |
| Mettre de côté | `git stash` / `git stash pop` |
| Retrouver un commit perdu | `git reflog` |
| Qui a écrit cette ligne ? | `git blame fichier` |
| Trouver le commit d'un bug | `git bisect` |
| Ouvrir une PR | `gh pr create` |
| Tester la PR d'un collègue | `gh pr checkout <n>` |
| Fusionner une PR | `gh pr merge <n> --squash --delete-branch` |
| Nettoyer après merge | `git switch main && git pull && git branch -d feat/x && git fetch --prune` |
