# 🔄 GitHub Actions Réutilisables

Collection de workflows GitHub Actions réutilisables pour les projets **JavaScript/TypeScript** et **PHP/Symfony**.

## 📋 Table des matières

- [Installation](#-installation)
- [Workflows disponibles](#-workflows-disponibles)
  - [JavaScript/TypeScript](#javascripttypescript)
  - [PHP/Symfony](#phpsymfony)
- [Exemples d'utilisation](#-exemples-dutilisation)
- [Configuration avancée](#-configuration-avancée)

---

## 🚀 Installation

### 1. Référencer ce repository

Dans votre projet, créez un fichier `.github/workflows/ci.yml` qui appelle les workflows réutilisables :

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  ci:
    uses: OWNER/github-actions/.github/workflows/reusable-js-ts.yml@main
    with:
      node-version: '20'
```

> ⚠️ Remplacez `OWNER` par votre nom d'utilisateur ou organisation GitHub.

---

## 📦 Workflows disponibles

### JavaScript/TypeScript

**Fichier:** `.github/workflows/reusable-js-ts.yml`

#### Fonctionnalités

| Job | Description | Par défaut |
|-----|-------------|-----------|
| **Lint** | ESLint pour l'analyse du code | ✅ Activé |
| **TypeCheck** | Vérification des types TypeScript | ✅ Activé |
| **Tests** | Exécution des tests (Jest, Vitest, etc.) | ✅ Activé |
| **Build** | Compilation du projet | ✅ Activé |
| **Security Audit** | Vérification des vulnérabilités npm | ✅ Activé |
| **Code Quality** | Détection console.log, TODO/FIXME | ✅ Activé |

#### Inputs

| Input | Type | Défaut | Description |
|-------|------|--------|-------------|
| `node-version` | string | `'20'` | Version de Node.js |
| `package-manager` | string | `'npm'` | Gestionnaire de paquets (`npm`, `yarn`, `pnpm`) |
| `working-directory` | string | `'.'` | Répertoire de travail |
| `run-lint` | boolean | `true` | Exécuter ESLint |
| `run-typecheck` | boolean | `true` | Vérifier les types TypeScript |
| `run-tests` | boolean | `true` | Exécuter les tests |
| `run-build` | boolean | `true` | Compiler le projet |
| `run-security-audit` | boolean | `true` | Audit de sécurité |
| `test-coverage` | boolean | `false` | Générer rapport de couverture |
| `lint-command` | string | `''` | Commande lint personnalisée |
| `test-command` | string | `''` | Commande test personnalisée |
| `build-command` | string | `''` | Commande build personnalisée |
| `typecheck-command` | string | `''` | Commande typecheck personnalisée |

#### Exemple

```yaml
jobs:
  ci:
    uses: OWNER/github-actions/.github/workflows/reusable-js-ts.yml@main
    with:
      node-version: '20'
      package-manager: 'pnpm'
      run-lint: true
      run-tests: true
      test-coverage: true
```

---

### PHP/Symfony

**Fichier:** `.github/workflows/reusable-php-symfony.yml`

#### Fonctionnalités

| Job | Description | Par défaut |
|-----|-------------|-----------|
| **PHPStan** | Analyse statique du code | ✅ Activé |
| **PHP-CS-Fixer** | Vérification du style de code | ✅ Activé |
| **Psalm** | Analyse statique supplémentaire | ❌ Désactivé |
| **PHPUnit** | Tests unitaires et fonctionnels | ✅ Activé |
| **Security Check** | Audit des vulnérabilités Composer | ✅ Activé |
| **Symfony Lint** | Lint YAML, Twig, Container, Doctrine | ✅ Activé |
| **Code Quality** | Détection dump(), dd(), TODO/FIXME | ✅ Activé |

#### Inputs

| Input | Type | Défaut | Description |
|-------|------|--------|-------------|
| `php-version` | string | `'8.2'` | Version de PHP |
| `working-directory` | string | `'.'` | Répertoire de travail |
| `run-phpstan` | boolean | `true` | Exécuter PHPStan |
| `run-cs-fixer` | boolean | `true` | Exécuter PHP-CS-Fixer |
| `run-phpunit` | boolean | `true` | Exécuter PHPUnit |
| `run-security-check` | boolean | `true` | Vérification vulnérabilités |
| `run-psalm` | boolean | `false` | Exécuter Psalm |
| `phpstan-level` | string | `'5'` | Niveau PHPStan (0-9) |
| `test-coverage` | boolean | `false` | Générer rapport de couverture |
| `database-setup` | boolean | `false` | Configurer MySQL pour les tests |
| `symfony-env` | string | `'test'` | Environnement Symfony |
| `php-extensions` | string | `'mbstring, xml...'` | Extensions PHP |

#### Secrets

| Secret | Requis | Description |
|--------|--------|-------------|
| `DATABASE_URL` | Non | URL de connexion à la base de données |

#### Exemple

```yaml
jobs:
  ci:
    uses: OWNER/github-actions/.github/workflows/reusable-php-symfony.yml@main
    with:
      php-version: '8.2'
      run-phpstan: true
      phpstan-level: '6'
      database-setup: true
    secrets:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

---

## 📝 Exemples d'utilisation

### Projet Next.js / React

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: OWNER/github-actions/.github/workflows/reusable-js-ts.yml@main
    with:
      node-version: '20'
      package-manager: 'npm'
```

### Projet Symfony API

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: OWNER/github-actions/.github/workflows/reusable-php-symfony.yml@main
    with:
      php-version: '8.2'
      phpstan-level: '6'
      database-setup: true
    secrets:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

### Projet Full-Stack (Frontend + Backend)

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  frontend:
    uses: OWNER/github-actions/.github/workflows/reusable-js-ts.yml@main
    with:
      working-directory: 'frontend'
      node-version: '20'

  backend:
    uses: OWNER/github-actions/.github/workflows/reusable-php-symfony.yml@main
    with:
      working-directory: 'backend'
      php-version: '8.2'
      database-setup: true
```

---

## ⚙️ Configuration avancée

### Commandes personnalisées (JS/TS)

```yaml
jobs:
  ci:
    uses: OWNER/github-actions/.github/workflows/reusable-js-ts.yml@main
    with:
      lint-command: 'npm run lint:strict'
      test-command: 'npm run test:ci -- --maxWorkers=2'
      build-command: 'npm run build:production'
```

### Matrice de versions PHP

Pour tester sur plusieurs versions PHP, créez votre propre workflow :

```yaml
name: CI Matrix

on: [push, pull_request]

jobs:
  test:
    strategy:
      matrix:
        php: ['8.1', '8.2', '8.3']
    uses: OWNER/github-actions/.github/workflows/reusable-php-symfony.yml@main
    with:
      php-version: ${{ matrix.php }}
```

### Ajouter des steps supplémentaires

```yaml
name: CI with Deploy

on:
  push:
    branches: [main]

jobs:
  ci:
    uses: OWNER/github-actions/.github/workflows/reusable-js-ts.yml@main
    with:
      node-version: '20'

  deploy:
    needs: ci
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: echo "Deploying..."
```

---

## 📁 Structure du repository

```
github-actions/
├── .github/
│   └── workflows/
│       ├── reusable-js-ts.yml       # Workflow JS/TS réutilisable
│       └── reusable-php-symfony.yml # Workflow PHP/Symfony réutilisable
├── examples/
│   ├── nextjs-app/                  # Exemple Next.js
│   ├── nodejs-api/                  # Exemple Node.js API
│   ├── symfony-api/                 # Exemple Symfony
│   ├── php-library/                 # Exemple bibliothèque PHP
│   └── fullstack-app/               # Exemple Full-Stack
└── README.md
```

---

## 🔧 Prérequis dans vos projets

### Pour les projets JS/TS

Assurez-vous d'avoir ces scripts dans votre `package.json` :

```json
{
  "scripts": {
    "lint": "eslint . --ext .ts,.tsx,.js,.jsx",
    "test": "jest",
    "build": "tsc && vite build"
  }
}
```

### Pour les projets PHP/Symfony

Assurez-vous d'avoir ces dépendances dans votre `composer.json` :

```json
{
  "require-dev": {
    "phpstan/phpstan": "^1.0",
    "friendsofphp/php-cs-fixer": "^3.0",
    "phpunit/phpunit": "^10.0"
  }
}
```

Et ces fichiers de configuration :
- `phpstan.neon` ou `phpstan.neon.dist`
- `.php-cs-fixer.php` ou `.php-cs-fixer.dist.php`
- `phpunit.xml` ou `phpunit.xml.dist`

---

## 📄 License

MIT
