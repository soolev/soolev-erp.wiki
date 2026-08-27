Cette documentation décrit le cheminement utilisé pour installer **Frappe Framework v16**, créer un environnement Bench, configurer un site, créer l’application `soolev_erp` et ajouter le premier DocType `Customer`.

Cette procédure correspond à un environnement de développement installé sur un VPS Debian.

---

## 1. Architecture générale

L’environnement est organisé autour de **Frappe Bench**.

Bench gère notamment :

- les applications Frappe ;
- les sites ;
- Redis ;
- les workers ;
- le scheduler ;
- Socket.IO ;
- le serveur web de développement.

```text
/home/debian/frappe/
└── erp_solution/
    ├── apps/
    │   ├── frappe/
    │   └── soolev_erp/
    ├── sites/
    ├── env/
    ├── logs/
    ├── config/
    └── Procfile
```

> **Capture à ajouter**
>
> ```bash
> cd ~/frappe/erp_solution
> ls
> ```

---

## 2. Environnement utilisé

Utilisateur VPS :

```text
debian
```

Répertoire de travail :

```bash
~/frappe
```

Création du répertoire :

```bash
mkdir -p ~/frappe
cd ~/frappe
```

---

## 3. Vérifier Python

```bash
python3 --version
which python3
```

---

## 4. Vérifier Node.js et Yarn

```bash
node --version
yarn --version
```

Version Yarn observée :

```text
1.22.22
```

---

## 5. Vérifier Redis

```bash
redis-server --version
```

Dans cet environnement, Bench utilise notamment :

```text
Redis Queue : port 11000
Redis Cache : port 13000
```

---

## 6. Vérifier Bench

```bash
bench --version
```

Version utilisée :

```text
5.31.0
```

> **Capture à ajouter** : sortie de `bench --version`.

---

## 7. Initialiser le Bench

```bash
cd ~/frappe
bench init erp_solution
```

Le Bench est créé dans :

```text
~/frappe/erp_solution
```

---

## 8. Entrer dans le Bench

```bash
cd ~/frappe/erp_solution
ls
```

Répertoires principaux :

```text
apps
config
env
logs
sites
```

---

## 9. Comprendre le dossier `apps`

```bash
cd ~/frappe/erp_solution/apps
ls
```

Après l'installation initiale :

```text
frappe
```

Après création de Soolev ERP :

```text
frappe
soolev_erp
```

> **Capture à ajouter** : contenu de `~/frappe/erp_solution/apps`.

---

## 10. Comprendre le dossier `sites`

```bash
cd ~/frappe/erp_solution/sites
ls
```

Structure typique :

```text
sites/
├── apps.json
├── apps.txt
├── common_site_config.json
└── <nom-du-site>/
```

### Application

Une application contient le code :

```text
apps/soolev_erp
```

### Site

Un site représente une instance Frappe avec sa propre configuration et sa propre base de données :

```text
sites/<nom-du-site>
```

Une même application peut être installée sur plusieurs sites.

---

## 11. Créer un site Frappe

```bash
cd ~/frappe/erp_solution
bench new-site <nom-du-site>
```

Exemple :

```bash
bench new-site erp.localhost
```

Bench demande notamment les informations de connexion à la base de données et le mot de passe `Administrator`.

Vérification :

```bash
ls sites
```

> **Capture à ajouter** : création réussie du site.

---

## 12. Définir le site par défaut

```bash
bench use <nom-du-site>
```

Exemple :

```bash
bench use erp.localhost
```

Vérification :

```bash
cat sites/currentsite.txt
```

---

## 13. Vérifier les applications installées sur le site

```bash
cd ~/frappe/erp_solution
bench --site <nom-du-site> list-apps
```

Avant Soolev ERP :

```text
frappe
```

Après installation de Soolev ERP :

```text
frappe
soolev_erp
```

---

## 14. Créer l'application Soolev ERP

```bash
cd ~/frappe/erp_solution
bench new-app soolev_erp
```

Frappe demande notamment :

```text
App Title
App Description
App Publisher
App Email
App License
```

L'application est créée dans :

```text
~/frappe/erp_solution/apps/soolev_erp
```

---

## 15. Vérifier l'application

```bash
cd ~/frappe/erp_solution/apps/soolev_erp
ls
```

Structure obtenue :

```text
README.md
license.txt
pyproject.toml
soolev_erp
```

---

## 16. Installer Soolev ERP sur le site

```bash
cd ~/frappe/erp_solution
bench --site <nom-du-site> install-app soolev_erp
```

Vérification :

```bash
bench --site <nom-du-site> list-apps
```

Résultat attendu :

```text
frappe
soolev_erp
```

> **Capture à ajouter** : résultat de `list-apps`.

---

## 17. Démarrer Frappe en mode développement

```bash
cd ~/frappe/erp_solution
bench start
```

Processus observés :

```text
redis_queue
redis_cache
web
socketio
schedule
worker
watch
```

Ports observés :

```text
Redis Queue : 11000
Redis Cache : 13000
Socket.IO   : ws://0.0.0.0:9000
```

> **Capture à ajouter** : terminal de `bench start`.

---

## 18. Accéder à l'interface Frappe

Se connecter avec :

```text
Utilisateur : Administrator
```

et le mot de passe défini lors de `bench new-site`.

> **Capture à ajouter** : écran de connexion Frappe.

---

## 19. Activer le mode développeur

```bash
cd ~/frappe/erp_solution
bench --site <nom-du-site> set-config developer_mode 1
```

Vérifier :

```bash
cat sites/<nom-du-site>/site_config.json
```

La configuration doit contenir :

```json
{
  "developer_mode": 1
}
```

Si nécessaire, redémarrer Bench.

---

## 20. Configuration du site

Fichier principal :

```text
~/frappe/erp_solution/sites/<nom-du-site>/site_config.json
```

Afficher :

```bash
cat sites/<nom-du-site>/site_config.json
```

Ne jamais publier les mots de passe, tokens, secrets, clés API ou identifiants de base de données.

---

## 21. Accéder aux outils de développement

Depuis l'interface Frappe, on retrouve notamment :

```text
DocType
Page
Report
Workspace
Dashboard
Module Definition
Customize Form
Custom Field
Client Script
Server Script
Workflow
```

Pour commencer Soolev ERP, l'élément principal est `DocType`.

> **Capture à ajouter** : vue Developer / Builder.

---

## 22. Structure Python de Soolev ERP

```bash
cd ~/frappe/erp_solution/apps/soolev_erp/soolev_erp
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

---

## 23. Le fichier `hooks.py`

```text
apps/soolev_erp/soolev_erp/hooks.py
```

Chemin complet :

```text
/home/debian/frappe/erp_solution/apps/soolev_erp/soolev_erp/hooks.py
```

Il permet de déclarer les hooks et comportements de l'application.

---

## 24. Le fichier `modules.txt`

```text
apps/soolev_erp/soolev_erp/modules.txt
```

Afficher :

```bash
cat ~/frappe/erp_solution/apps/soolev_erp/soolev_erp/modules.txt
```

Module utilisé :

```text
Soolev ERP
```

---

## 25. Structure du module Soolev ERP

```bash
cd ~/frappe/erp_solution/apps/soolev_erp/soolev_erp
cd soolev_erp
ls -la
```

Structure observée :

```text
.frappe
__init__.py
doctype/
```

Chemin complet :

```text
/home/debian/frappe/erp_solution/apps/soolev_erp/soolev_erp/soolev_erp
```

---

## 26. Comprendre les trois niveaux `soolev_erp`

```text
apps/
└── soolev_erp/
    └── soolev_erp/
        └── soolev_erp/
```

### Niveau 1

```text
apps/soolev_erp/
```

Racine de l'application :

```text
README.md
pyproject.toml
license.txt
```

### Niveau 2

```text
apps/soolev_erp/soolev_erp/
```

Package Python principal :

```text
hooks.py
modules.txt
config/
public/
templates/
www/
```

### Niveau 3

```text
apps/soolev_erp/soolev_erp/soolev_erp/
```

Module Frappe `Soolev ERP` :

```text
.frappe
__init__.py
doctype/
```

> **Capture à ajouter**
>
> ```bash
> tree -L 4 ~/frappe/erp_solution/apps/soolev_erp
> ```

---

## 27. Créer le DocType Customer

Depuis l'interface Frappe :

```text
Developer / Builder
        ↓
DocType
        ↓
New
```

Créer :

```text
Customer
```

Associer au module :

```text
Soolev ERP
```

Avec le mode développeur activé, Frappe génère les fichiers correspondants dans l'application.

> **Capture à ajouter** : formulaire de création du DocType `Customer`.

---

## 28. Vérifier la création de Customer

Chemin :

```text
/home/debian/frappe/erp_solution/apps/soolev_erp/soolev_erp/soolev_erp/doctype/customer
```

Vérification :

```bash
cd ~/frappe/erp_solution/apps/soolev_erp/soolev_erp/soolev_erp/doctype
ls
```

Résultat observé :

```text
__init__.py
__pycache__
customer
```

> **Capture à ajouter** : terminal montrant le dossier `customer`.

---

## 29. Inspecter les fichiers Customer

```bash
cd customer
ls -la
find . -maxdepth 1 -type f -print
```

Selon la configuration du DocType, Frappe peut générer :

```text
__init__.py
customer.json
customer.py
customer.js
test_customer.py
```

### `customer.json`

Définition du DocType : champs, types, options, propriétés, permissions et métadonnées.

### `customer.py`

Contrôleur Python du DocType.

### `customer.js`

Comportements côté navigateur si nécessaire.

### `test_customer.py`

Tests automatisés du DocType.

---

## 30. Chemin complet jusqu'à Customer

```text
/home/debian/frappe/
└── erp_solution/
    └── apps/
        └── soolev_erp/
            └── soolev_erp/
                └── soolev_erp/
                    └── doctype/
                        └── customer/
```

Chemin direct :

```bash
~/frappe/erp_solution/apps/soolev_erp/soolev_erp/soolev_erp/doctype/customer
```

---

## 31. Appliquer les migrations

```bash
cd ~/frappe/erp_solution
bench --site <nom-du-site> migrate
```

La commande applique les changements nécessaires au site.

---

## 32. Nettoyer le cache

```bash
bench --site <nom-du-site> clear-cache
bench --site <nom-du-site> clear-website-cache
```

Puis recharger l'interface.

---

## 33. Tester le DocType Customer

Depuis l'interface Frappe :

1. rechercher `Customer` ;
2. ouvrir le DocType ;
3. vérifier les champs ;
4. créer un enregistrement ;
5. remplir les données ;
6. sauvegarder ;
7. rouvrir l'enregistrement ;
8. vérifier que les données sont persistées.

> **Capture à ajouter** : formulaire Customer vide.
>
> **Capture à ajouter** : Customer rempli.
>
> **Capture à ajouter** : Customer enregistré avec succès.

---

## 34. Vérifications techniques

### Bench

```bash
bench --version
```

### Applications installées

```bash
bench --site <nom-du-site> list-apps
```

Résultat attendu :

```text
frappe
soolev_erp
```

### Module

```bash
cat apps/soolev_erp/soolev_erp/modules.txt
```

### Customer

```bash
find \
  apps/soolev_erp/soolev_erp/soolev_erp/doctype/customer \
  -maxdepth 1 \
  -type f \
  -print
```

### Migration

```bash
bench --site <nom-du-site> migrate
```

La commande doit terminer sans erreur.

---

## 35. Arborescence finale

```text
/home/debian/frappe/
└── erp_solution/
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
    │           ├── patches.txt
    │           ├── config/
    │           ├── patches/
    │           ├── public/
    │           ├── templates/
    │           ├── www/
    │           └── soolev_erp/
    │               ├── .frappe
    │               ├── __init__.py
    │               └── doctype/
    │                   ├── __init__.py
    │                   └── customer/
    │                       └── ...
    ├── config/
    ├── env/
    ├── logs/
    └── sites/
        ├── apps.json
        ├── apps.txt
        ├── common_site_config.json
        └── <nom-du-site>/
            └── site_config.json
```

---

## 36. Chemins importants

| Élément | Chemin |
|---|---|
| Bench | `~/frappe/erp_solution` |
| Applications | `~/frappe/erp_solution/apps` |
| Sites | `~/frappe/erp_solution/sites` |
| Soolev ERP | `~/frappe/erp_solution/apps/soolev_erp` |
| Package Python | `~/frappe/erp_solution/apps/soolev_erp/soolev_erp` |
| `hooks.py` | `apps/soolev_erp/soolev_erp/hooks.py` |
| `modules.txt` | `apps/soolev_erp/soolev_erp/modules.txt` |
| Module Soolev ERP | `apps/soolev_erp/soolev_erp/soolev_erp` |
| DocTypes | `apps/soolev_erp/soolev_erp/soolev_erp/doctype` |
| Customer | `apps/soolev_erp/soolev_erp/soolev_erp/doctype/customer` |
| Config globale | `sites/common_site_config.json` |
| Config du site | `sites/<site>/site_config.json` |
| Logs | `~/frappe/erp_solution/logs` |

---

## 37. Commandes quotidiennes utiles

```bash
cd ~/frappe/erp_solution
bench start
bench --site <nom-du-site> list-apps
bench --site <nom-du-site> migrate
bench --site <nom-du-site> clear-cache
ls apps
ls sites
```

Accéder directement au DocType Customer :

```bash
cd ~/frappe/erp_solution/apps/soolev_erp/soolev_erp/soolev_erp/doctype/customer
```

---

## 38. Parcours complet résumé

```text
VPS Debian
    ↓
Dépendances système
    ↓
Frappe Bench
    ↓
bench init erp_solution
    ↓
Création du site
    ↓
Configuration du site
    ↓
Mode développeur
    ↓
bench new-app soolev_erp
    ↓
Installation de soolev_erp sur le site
    ↓
Création du module Soolev ERP
    ↓
Création du DocType Customer
    ↓
Génération des fichiers Customer
    ↓
Migration
    ↓
Test dans l'interface Frappe
```

---

## 39. Captures recommandées

Ajouter des captures aux étapes suivantes :

1. `bench --version`
2. structure de `erp_solution`
3. création réussie du site
4. `bench --site <site> list-apps`
5. `bench start`
6. écran de connexion Frappe
7. écran principal Frappe
8. outils Developer / Builder
9. module `Soolev ERP`
10. création du DocType `Customer`
11. définition des champs
12. dossier `doctype/customer`
13. formulaire Customer final
14. création d'un Customer de test
15. résultat de `bench migrate`

Pour chaque capture :

- cadrer uniquement la zone utile ;
- masquer les mots de passe ;
- masquer les tokens ;
- masquer les secrets ;
- éviter d'afficher des données sensibles ;
- ajouter une courte légende sous l'image.

Exemple :

```markdown
![Création du site Frappe](./images/create-site.png)

*Création du site Frappe avec `bench new-site`.*
```
