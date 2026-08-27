

Cette page documente la création initiale de l’application **Soolev ERP** avec **Frappe Framework v16**, depuis le Bench existant jusqu’à la création du premier DocType `Customer`.

L’objectif est d’avoir une procédure reproductible pour le développement local ou sur VPS.

---

## 1. Pré-requis

Environnement utilisé :

```text
OS        : Debian
Framework : Frappe v16
Bench     : erp_solution
App       : soolev_erp
Branche   : version-16 / develop / master selon workflow Git
```

Le Bench doit déjà être fonctionnel.

Exemple d’emplacement :

```bash
~/frappe/erp_solution
```

Vérifier Bench :

```bash
cd ~/frappe/erp_solution
bench --version
```

Vérifier les applications disponibles :

```bash
ls apps
```

---

# 2. Créer l'application Soolev ERP

Depuis la racine du Bench :

```bash
cd ~/frappe/erp_solution
```

Créer l'application :

```bash
bench new-app soolev_erp
```

Frappe demande plusieurs informations, notamment :

```text
App Title
App Description
App Publisher
App Email
App License
```

À la fin, l'application est créée dans :

```text
erp_solution/
└── apps/
    └── soolev_erp/
```

Vérification :

```bash
ls apps/soolev_erp
```

Structure principale obtenue :

```text
soolev_erp/
├── README.md
├── license.txt
├── pyproject.toml
└── soolev_erp/
```

---

# 3. Comprendre l'arborescence Frappe

L'application contient plusieurs niveaux portant le même nom.

Structure simplifiée :

```text
apps/
└── soolev_erp/                      # dépôt Git / application
    └── soolev_erp/                  # package Python
        ├── hooks.py
        ├── modules.txt
        ├── config/
        ├── patches/
        ├── public/
        ├── templates/
        ├── www/
        └── soolev_erp/              # module Frappe
            ├── .frappe
            ├── __init__.py
            └── doctype/
```

Le dossier des DocTypes se trouve donc ici :

```bash
apps/soolev_erp/soolev_erp/soolev_erp/doctype
```

Depuis la racine Git de l'application :

```bash
~/frappe/erp_solution/apps/soolev_erp
```

le chemin relatif est :

```text
soolev_erp/soolev_erp/doctype/
```

---

# 4. Vérifier le module Frappe

Entrer dans le package :

```bash
cd ~/frappe/erp_solution/apps/soolev_erp/soolev_erp
```

Vérifier son contenu :

```bash
ls -la
```

Structure observée :

```text
__init__.py
config/
hooks.py
modules.txt
patches/
patches.txt
public/
soolev_erp/
templates/
www/
```

Entrer ensuite dans le module :

```bash
cd soolev_erp
```

Vérifier :

```bash
ls -la
```

Structure obtenue :

```text
.frappe
__init__.py
doctype/
```

---

# 5. Créer le premier DocType : Customer

Le premier DocType créé pour Soolev ERP est :

```text
Customer
```

Après création, Frappe génère le répertoire :

```text
soolev_erp/
└── soolev_erp/
    └── doctype/
        └── customer/
```

Vérification :

```bash
cd ~/frappe/erp_solution/apps/soolev_erp/soolev_erp/soolev_erp/doctype
```

Puis :

```bash
ls
```

Résultat attendu :

```text
__init__.py
customer/
```

Vérifier les fichiers du DocType :

```bash
find customer -maxdepth 2 -type f -print
```

Selon la configuration du DocType, Frappe peut générer notamment :

```text
customer/__init__.py
customer/customer.json
customer/customer.py
customer/customer.js
customer/test_customer.py
```

Tous les fichiers ne sont pas nécessairement présents immédiatement.

---

# 6. Vérifier que l'application est installée sur le site

Depuis le Bench :

```bash
cd ~/frappe/erp_solution
```

Lister les applications installées :

```bash
bench --site <nom-du-site> list-apps
```

`soolev_erp` doit apparaître.

Exemple :

```text
frappe
erpnext
soolev_erp
```

Après modification du modèle ou création de DocTypes, appliquer les migrations :

```bash
bench --site <nom-du-site> migrate
```

---

# 7. Préparer Git

Entrer dans l'application :

```bash
cd ~/frappe/erp_solution/apps/soolev_erp
```

Le dépôt Git existe déjà normalement après la création de l'application.

Vérifier :

```bash
git status
```

Vérifier la branche :

```bash
git branch
```

---

# 8. Ajouter le dépôt distant GitHub

Le dépôt GitHub utilisé est :

```text
soolev/soolev-erp
```

Ajouter le remote :

```bash
git remote add origin https://github.com/soolev/soolev-erp.git
```

Vérifier :

```bash
git remote -v
```

Résultat attendu :

```text
origin  https://github.com/soolev/soolev-erp.git (fetch)
origin  https://github.com/soolev/soolev-erp.git (push)
```

---

# 9. Organisation des branches

Workflow retenu :

```text
master
  └── production stable

develop
  └── développement / pré-production

feature/*
  └── développement d'une fonctionnalité isolée
```

Pour les travaux liés à Frappe v16, une branche dédiée peut également être conservée :

```text
version-16
```

Exemple :

```bash
git switch develop
```

Si la branche existe sur le dépôt distant :

```bash
git fetch origin
git switch develop
```

Git peut automatiquement configurer :

```text
develop -> origin/develop
```

---

# 10. Ne pas versionner temporairement le DocType Customer

Pendant la phase initiale, le dossier suivant n'est volontairement pas versionné :

```text
soolev_erp/soolev_erp/doctype/
```

Un fichier **untracked** n'est pas encore versionné par Git.

Exemple :

```text
Untracked files:
    soolev_erp/soolev_erp/doctype/
```

Cela signifie simplement que Git détecte le dossier.

Pour le masquer localement sans modifier le `.gitignore` partagé du projet :

```bash
echo 'soolev_erp/soolev_erp/doctype/' >> .git/info/exclude
```

Vérifier :

```bash
git status
```

Le dossier ne doit plus apparaître.

Cette exclusion reste uniquement sur la machine locale.

Elle n'est pas envoyée vers GitHub.

Pour supprimer cette exclusion plus tard :

```bash
sed -i '\|soolev_erp/soolev_erp/doctype/|d' .git/info/exclude
```

---

# 11. Éviter de versionner les caches Python

Frappe et Python créent automatiquement des dossiers :

```text
__pycache__/
```

Ils ne doivent pas être versionnés.

Nettoyage :

```bash
find . -type d -name '__pycache__' -prune -exec rm -rf {} +
```

Un `.gitignore` devrait au minimum contenir :

```gitignore
__pycache__/
*.py[cod]
```

---

# 12. Vérifier avant chaque commit

Toujours commencer par :

```bash
git status
```

Puis vérifier les modifications :

```bash
git diff
```

Après `git add` :

```bash
git diff --cached
```

Exemple :

```bash
git add README.md
```

Puis :

```bash
git status
```

Ne faire un commit que si Git indique réellement une modification staged.

---

# 13. Convention de commits

Éviter :

```text
First file to build erp
```

Préférer une convention explicite de type Conventional Commits.

Exemples :

```text
feat: initialize Soolev ERP app
```

```text
feat(customer): add Customer DocType
```

```text
fix(customer): validate customer identifier
```

```text
docs: add Frappe development setup
```

```text
test(customer): add customer validation tests
```

Format :

```text
type(scope): description
```

Types principaux :

```text
feat     nouvelle fonctionnalité
fix      correction
docs     documentation
test     tests
refactor refactorisation
chore    maintenance
```

---

# 14. Synchroniser une branche avec GitHub

Avant de pousser :

```bash
git fetch origin
```

Comparer les branches :

```bash
git log --oneline --graph --decorate --all -15
```

Si la branche distante contient déjà des commits :

```bash
git pull --ff-only origin master
```

Si un fast-forward n'est pas possible et que les branches ont divergé :

```bash
git pull --rebase origin master
```

Puis :

```bash
git push -u origin master
```

Ne pas utiliser :

```bash
git push --force
```

sur une branche partagée ou de production sans comprendre exactement les commits qui seraient remplacés.

---

# 15. Workflow recommandé pour une fonctionnalité

Ne pas développer directement une nouvelle fonctionnalité sur `master`.

Partir de `develop` :

```bash
git switch develop
git pull --ff-only origin develop
```

Créer une branche :

```bash
git switch -c feature/customer
```

Développer la fonctionnalité.

Vérifier :

```bash
git status
git diff
```

Ajouter :

```bash
git add <fichiers>
```

Vérifier le staging :

```bash
git diff --cached
```

Commit :

```bash
git commit -m "feat(customer): add customer management"
```

Push :

```bash
git push -u origin feature/customer
```

Puis ouvrir une Pull Request :

```text
feature/customer
        ↓
develop
```

Après validation et tests :

```text
develop
   ↓
master
```

---

# 16. Tests minimum avant Pull Request

Une modification Frappe n'est pas considérée comme terminée simplement parce que le DocType apparaît dans l'interface.

## Migration

```bash
bench --site <nom-du-site> migrate
```

Doit terminer sans erreur.

## Application installée

```bash
bench --site <nom-du-site> list-apps
```

Doit contenir :

```text
soolev_erp
```

## État Git

```bash
git status
```

Avant un push final :

```text
nothing to commit, working tree clean
```

## Tests Frappe

Lorsque des tests existent :

```bash
bench --site <nom-du-site> run-tests --app soolev_erp
```

Pour un DocType spécifique :

```bash
bench --site <nom-du-site> run-tests \
  --doctype Customer
```

---

# 17. Definition of Done

Une fonctionnalité Soolev ERP est considérée comme terminée lorsque :

- le DocType ou la fonctionnalité est créé ;
- les migrations passent ;
- les règles métier sont testées ;
- aucun `__pycache__` ou fichier temporaire n'est versionné ;
- `git diff --cached` a été relu ;
- le commit décrit clairement la modification ;
- la CI est verte lorsqu'elle sera disponible ;
- la fonctionnalité est documentée ;
- la branche est prête pour Pull Request ;
- aucun secret ou fichier sensible n'est présent dans Git.

---

# 18. Architecture obtenue à cette étape

```text
erp_solution/
├── apps/
│   ├── frappe/
│   └── soolev_erp/
│       ├── README.md
│       ├── license.txt
│       ├── pyproject.toml
│       └── soolev_erp/
│           ├── __init__.py
│           ├── hooks.py
│           ├── modules.txt
│           ├── config/
│           ├── patches/
│           ├── public/
│           ├── templates/
│           ├── www/
│           └── soolev_erp/
│               ├── .frappe
│               ├── __init__.py
│               └── doctype/
│                   └── customer/
└── sites/
```

---

# 19. État actuel du projet

À cette étape :

```text
[OK] Bench Frappe opérationnel
[OK] Application soolev_erp créée
[OK] Package Python généré
[OK] Module Soolev ERP disponible
[OK] Dossier doctype généré
[OK] Premier DocType Customer créé
[OK] Dépôt Git configuré
[OK] Remote GitHub configuré
[OK] Branches master / develop disponibles
[OK] Exclusion locale possible pour les DocTypes non prêts
```

Le prochain incrément ne doit pas être d'ajouter beaucoup de modules à la fois.

Il faut stabiliser un premier vertical slice :

```text
Customer
    ↓
validation métier
    ↓
tests
    ↓
migration
    ↓
Pull Request
    ↓
develop
```
