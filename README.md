# 🎓 GestionEtudiants

Application web de **gestion des étudiants**, développée avec **Symfony**.
Elle permet à un administrateur authentifié de gérer une liste d'étudiants : ajout, modification, suppression, affichage et recherche.

---

## 👤 Auteur

**RAKOTOARIVELO Fanaja Misaina Fandresena**
N° **290** — L1A

---

## ✨ Fonctionnalités

- 🔐 **Authentification administrateur** sécurisée (formulaire de connexion, protection CSRF, hachage des mots de passe)
- ➕ **Ajout** d'un étudiant
- ✏️ **Modification** des informations d'un étudiant
- 🗑️ **Suppression** d'un étudiant (avec confirmation)
- 📋 **Affichage de la liste** complète des étudiants
- 🔍 **Recherche** d'un étudiant (par nom, prénom, email, etc.)
- 👁️ **Consultation détaillée** de la fiche d'un étudiant


## 🔑 Compte administrateur par défaut

| **Nom d'utilisateur (email)** | `admin@ecole.mg` |
| **Mot de passe** | `MotDePasse123` |


## 📁 Structure du projet

```
src/
├── Entity/
│   ├── Etudiant.php        # Entité principale (nom, prénom, email, filière, etc.)
│   └── User.php            # Entité utilisateur (authentification)
├── Repository/
│   ├── EtudiantRepository.php
│   └── UserRepository.php
├── Controller/
│   ├── HomeController.php       # Redirige vers login ou liste des étudiants
│   ├── SecurityController.php   # Login / Logout
│   └── EtudiantController.php   # CRUD des étudiants (protégé par ROLE_ADMIN)
├── Command/
│   └── CreateAdminCommand.php   # Commande pour créer/mettre à jour un administrateur
├── Form/
│   └── EtudiantType.php    # Formulaire de saisie d'un étudiant
└── Kernel.php

templates/
├── base.html.twig
├── security/login.html.twig
└── etudiant/
    ├── index.html.twig     # Liste + recherche
    ├── new.html.twig       # Création
    ├── edit.html.twig      # Modification
    ├── show.html.twig      # Détail
    └── _form.html.twig     # Formulaire partagé (new/edit)

config/                     # Configuration Symfony (sécurité, doctrine, routes...)
migrations/                 # Migrations Doctrine (création des tables + compte admin par défaut)
public/index.php            # Point d'entrée de l'application
```

---

## 🗃️ Modèle de données

**Etudiant**
- `id`, `nom`, `prenom`, `email` (unique)
- `dateNaissance`, `filiere`, `telephone`, `adresse` (facultatifs)
- `createdAt` (horodatage de création automatique)

**User** (compte d'administration)
- `id`, `email` (identifiant de connexion), `roles` (ex. `ROLE_ADMIN`), `password` (haché)

---

## 🚀 Installation et démarrage

### 1. Prérequis
- PHP **>= 8.2** avec extensions `ctype`, `iconv`, `pdo_mysql`
- Composer
- Serveur MySQL/MariaDB démarré
- (Optionnel) [Symfony CLI](https://symfony.com/download)

### 2. Installer les dépendances
```bash
cd GestionDesEtudiants_complet
composer install
```

### 3. Configurer la base de données
Créez un fichier **`.env.local`** (non versionné) à la racine :
```
DATABASE_URL="mysql://utilisateur:mot_de_passe@127.0.0.1:3306/gestion_etudiants?serverVersion=8.0&charset=utf8mb4"
APP_SECRET=une_valeur_secrete_aleatoire
```
Générez `APP_SECRET` avec :
```bash
php -r "echo bin2hex(random_bytes(16));"
```

### 4. Créer la base et les tables
```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```
> Cette étape crée les tables `etudiant`, `user`, `messenger_messages` **et insère automatiquement le compte administrateur par défaut** (voir section ci-dessus).

### 5. Lancer le serveur
```bash
symfony server:start
```
ou
```bash
php -S 127.0.0.1:8000 -t public
```

### 6. Se connecter
1. Ouvrez `http://127.0.0.1:8000`
2. Connectez-vous avec :
   - **Email** : `admin@ecole.mg`
   - **Mot de passe** : `MotDePasse123`
3. Gérez les étudiants sur `/etudiants` (liste, recherche, ajout, modification, suppression)