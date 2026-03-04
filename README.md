# 🌐 Youth Computing — Portfolio Frontend

> Application web Next.js 14 — Vitrine institutionnelle & Espace d'administration  
> Youth Computing · Fianarantsoa, Madagascar · v1.0

---

## 📋 Table des Matières

1. [Vue d'ensemble du projet](#1-vue-densemble-du-projet)
2. [Prérequis système](#2-prérequis-système)
3. [Structure du projet](#3-structure-du-projet)
4. [Installation & Initialisation](#4-installation--initialisation)
5. [Configuration des variables d'environnement](#5-configuration-des-variables-denvironnement)
6. [Charte graphique & Design System](#6-charte-graphique--design-system)
7. [Pages & Routing](#7-pages--routing)
8. [Composants principaux](#8-composants-principaux)
9. [Scripts disponibles](#9-scripts-disponibles)
10. [Connexion à l'API Backend](#10-connexion-à-lapi-backend)
11. [Déploiement](#11-déploiement)
12. [Conventions de code](#12-conventions-de-code)
13. [Contribution](#13-contribution)
14. [FAQ & Dépannage](#14-faq--dépannage)

---

## 1. Vue d'ensemble du projet

Ce dépôt contient **uniquement la partie Frontend** du projet Portfolio de Youth Computing.

| Élément | Détail |
|---|---|
| **Framework** | Next.js 14+ (App Router) |
| **Langage** | TypeScript (strict mode) |
| **Styling** | Tailwind CSS 3.x |
| **UI Components** | shadcn/ui |
| **Formulaires** | React Hook Form + Zod |
| **State Management** | Zustand |
| **Package Manager** | pnpm (recommandé) |

### Ce que ce frontend couvre

- **Site public** : Accueil, À propos, Formations, Communauté Y2C, Projets, Blog, Contact
- **Back-office** : Tableau de bord, Gestion des contenus, Formations, Membres Y2C, Utilisateurs, Rapports

---

## 2. Prérequis système

Avant de commencer, assure-toi que ces outils sont installés sur ta machine.

### Outils obligatoires

| Outil | Version minimale | Vérification | Lien d'installation |
|---|---|---|---|
| **Node.js** | 18.17+ | `node -v` | https://nodejs.org |
| **pnpm** | 8.x+ | `pnpm -v` | `npm install -g pnpm` |
| **Git** | 2.x+ | `git --version` | https://git-scm.com |

> ⚠️ **Pourquoi pnpm ?** Il est plus rapide que npm, gère mieux l'espace disque, et est parfaitement compatible avec Vercel (notre cible de déploiement).

### Vérification rapide

Copie-colle ces commandes dans ton terminal pour vérifier que tout est en ordre :

```bash
node -v       # doit afficher v18.17.0 ou supérieur
pnpm -v       # doit afficher 8.x.x ou supérieur
git --version # doit afficher git version 2.x.x
```

### Outils recommandés (optionnels mais fortement conseillés)

- **VS Code** : éditeur principal recommandé → https://code.visualstudio.com
- **Extensions VS Code** :
  - `ESLint` (dbaeumer.vscode-eslint)
  - `Prettier` (esbenp.prettier-vscode)
  - `Tailwind CSS IntelliSense` (bradlc.vscode-tailwindcss)
  - `TypeScript Error Lens` (usernamehw.errorlens)

---

## 3. Structure du projet

Voici l'architecture complète des dossiers, expliquée fichier par fichier :

```
youthcomputing-frontend/
│
├── 📁 app/                          # Dossier principal Next.js App Router
│   ├── 📁 (public)/                 # Groupe de routes : site public (pas de layout admin)
│   │   ├── page.tsx                 # Page d'accueil → youthcomputing.mg/
│   │   ├── a-propos/
│   │   │   └── page.tsx             # Page À Propos → /a-propos
│   │   ├── formations/
│   │   │   ├── page.tsx             # Liste des formations → /formations
│   │   │   └── [slug]/
│   │   │       └── page.tsx         # Détail d'une formation → /formations/nextjs-avance
│   │   ├── communaute-y2c/
│   │   │   └── page.tsx             # Page Communauté Y2C → /communaute-y2c
│   │   ├── projets/
│   │   │   ├── page.tsx             # Portfolio projets → /projets
│   │   │   └── [slug]/
│   │   │       └── page.tsx         # Détail projet → /projets/hack-a-town-2024
│   │   ├── blog/
│   │   │   ├── page.tsx             # Liste des articles → /blog
│   │   │   └── [slug]/
│   │   │       └── page.tsx         # Article détail → /blog/mon-article
│   │   ├── contact/
│   │   │   └── page.tsx             # Page Contact → /contact
│   │   └── layout.tsx               # Layout public (Header + Footer)
│   │
│   ├── 📁 (admin)/                  # Groupe de routes : back-office admin
│   │   ├── login/
│   │   │   └── page.tsx             # Page de connexion → /login
│   │   ├── dashboard/
│   │   │   └── page.tsx             # Tableau de bord → /dashboard
│   │   ├── dashboard/formations/
│   │   │   ├── page.tsx             # Liste formations (admin)
│   │   │   ├── nouvelle/
│   │   │   │   └── page.tsx         # Créer une formation
│   │   │   └── [id]/
│   │   │       └── page.tsx         # Modifier une formation
│   │   ├── dashboard/articles/
│   │   │   ├── page.tsx             # Gestion des articles
│   │   │   └── nouveau/
│   │   │       └── page.tsx         # Créer un article
│   │   ├── dashboard/membres-y2c/
│   │   │   └── page.tsx             # Gestion membres Y2C
│   │   ├── dashboard/utilisateurs/
│   │   │   └── page.tsx             # Gestion utilisateurs
│   │   ├── dashboard/messages/
│   │   │   └── page.tsx             # Messages de contact reçus
│   │   └── layout.tsx               # Layout admin (Sidebar + Topbar)
│   │
│   ├── layout.tsx                   # Layout racine (html, body, providers)
│   ├── globals.css                  # Styles globaux + variables CSS
│   ├── not-found.tsx                # Page 404 personnalisée
│   └── loading.tsx                  # Skeleton de chargement global
│
├── 📁 components/                   # Composants React réutilisables
│   ├── 📁 ui/                       # Composants shadcn/ui (auto-générés)
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   └── ...
│   ├── 📁 layout/                   # Composants de mise en page
│   │   ├── Header.tsx               # En-tête du site public
│   │   ├── Footer.tsx               # Pied de page
│   │   ├── AdminSidebar.tsx         # Barre latérale back-office
│   │   └── AdminTopbar.tsx          # Barre supérieure back-office
│   ├── 📁 sections/                 # Sections des pages (blocs visuels)
│   │   ├── HeroSection.tsx          # Bloc héro page d'accueil
│   │   ├── StatsSection.tsx         # Bloc statistiques
│   │   ├── TestimonialsSection.tsx  # Témoignages
│   │   └── ...
│   ├── 📁 forms/                    # Formulaires
│   │   ├── InscriptionFormation.tsx # Formulaire inscription formation
│   │   ├── AdhesionY2C.tsx          # Formulaire adhésion Y2C
│   │   └── ContactForm.tsx          # Formulaire de contact
│   └── 📁 shared/                   # Petits composants partagés
│       ├── LoadingSpinner.tsx
│       ├── EmptyState.tsx
│       └── Badge.tsx
│
├── 📁 lib/                          # Utilitaires et configuration
│   ├── api.ts                       # Client HTTP pour l'API FastAPI
│   ├── auth.ts                      # Gestion JWT (login/logout/refresh)
│   ├── utils.ts                     # Fonctions utilitaires générales
│   └── validations.ts               # Schémas Zod partagés
│
├── 📁 hooks/                        # Hooks React personnalisés
│   ├── useAuth.ts                   # Hook d'authentification
│   ├── useFormations.ts             # Hook fetch des formations
│   └── useToast.ts                  # Notifications toast
│
├── 📁 store/                        # State global Zustand
│   ├── authStore.ts                 # Store authentification
│   └── uiStore.ts                   # Store UI (sidebar ouvert, thème...)
│
├── 📁 types/                        # Types TypeScript globaux
│   ├── formation.ts
│   ├── article.ts
│   ├── user.ts
│   └── y2c.ts
│
├── 📁 public/                       # Assets statiques (servis directement)
│   ├── 📁 images/
│   │   ├── logo.png                 # Logo Youth Computing
│   │   └── og-image.png             # Image Open Graph (réseaux sociaux)
│   └── favicon.ico
│
├── .env.local                       # Variables d'environnement locales (⚠️ jamais sur Git)
├── .env.example                     # Modèle des variables d'environnement (à commiter)
├── .eslintrc.json                   # Configuration ESLint
├── .prettierrc                      # Configuration Prettier
├── .gitignore                       # Fichiers exclus de Git
├── components.json                  # Configuration shadcn/ui
├── next.config.ts                   # Configuration Next.js
├── tailwind.config.ts               # Configuration Tailwind CSS
├── tsconfig.json                    # Configuration TypeScript
├── package.json                     # Dépendances et scripts
└── README.md                        # Ce fichier
```

---

## 4. Installation & Initialisation

Suis ces étapes **dans l'ordre exact** pour initialiser le projet depuis zéro.

---

### Étape 1 — Cloner le dépôt

```bash
git clone https://github.com/youthcomputing/portfolio-frontend.git
cd portfolio-frontend
```

> 💡 Si le dépôt n'existe pas encore et que tu l'initialises pour la première fois, voir la section [Initialisation d'un nouveau dépôt](#initialisation-dun-nouveau-dépôt) ci-dessous.

---

### Étape 2 — Installer les dépendances

```bash
pnpm install
```

Cette commande va installer toutes les dépendances listées dans `package.json`, notamment :

| Package | Rôle |
|---|---|
| `next` | Framework React (App Router, SSR, SSG) |
| `react`, `react-dom` | Bibliothèque UI de base |
| `typescript` | Typage statique |
| `tailwindcss` | Styles utilitaires |
| `@shadcn/ui` | Composants UI accessibles |
| `react-hook-form` | Gestion des formulaires |
| `zod` | Validation des schémas |
| `zustand` | Gestion d'état global |
| `axios` | Client HTTP pour l'API |
| `lucide-react` | Icônes cohérentes |

---

### Étape 3 — Configurer les variables d'environnement

```bash
# Copier le fichier modèle
cp .env.example .env.local

# Ouvrir et éditer le fichier
code .env.local  # ou nano .env.local
```

Renseigne ensuite les valeurs dans `.env.local` (voir la [section dédiée](#5-configuration-des-variables-denvironnement)).

---

### Étape 4 — Initialiser shadcn/ui

shadcn/ui n'installe pas tous les composants d'un coup. Tu dois les ajouter au fur et à mesure. Pour démarrer, initialise la configuration :

```bash
pnpm dlx shadcn@latest init
```

Il te posera quelques questions. Réponds comme suit :

```
Which style would you like to use? › Default
Which color would you like to use as base color? › Slate
Would you like to use CSS variables for colors? › yes
```

Ensuite, installe les composants de base nécessaires :

```bash
# Composants essentiels pour démarrer
pnpm dlx shadcn@latest add button
pnpm dlx shadcn@latest add card
pnpm dlx shadcn@latest add input
pnpm dlx shadcn@latest add label
pnpm dlx shadcn@latest add form
pnpm dlx shadcn@latest add dialog
pnpm dlx shadcn@latest add dropdown-menu
pnpm dlx shadcn@latest add table
pnpm dlx shadcn@latest add badge
pnpm dlx shadcn@latest add toast
pnpm dlx shadcn@latest add separator
pnpm dlx shadcn@latest add avatar
```

---

### Étape 5 — Lancer le serveur de développement

```bash
pnpm dev
```

Le site sera accessible à : **http://localhost:3000**

> ✅ Si tu vois la page d'accueil Youth Computing, l'installation est réussie !

---

### Initialisation d'un nouveau dépôt (premier setup)

Si tu pars de zéro et crées le projet pour la première fois :

```bash
# 1. Créer le projet Next.js
pnpm dlx create-next-app@latest portfolio-frontend \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir=false \
  --import-alias="@/*"

# 2. Naviguer dans le dossier
cd portfolio-frontend

# 3. Installer les dépendances supplémentaires
pnpm add zustand react-hook-form @hookform/resolvers zod axios lucide-react

# 4. Initialiser Git et faire le premier commit
git init
git add .
git commit -m "chore: initial Next.js 14 setup"

# 5. Connecter au dépôt GitHub
git remote add origin https://github.com/youthcomputing/portfolio-frontend.git
git branch -M main
git push -u origin main
```

---

## 5. Configuration des variables d'environnement

Crée le fichier `.env.local` à la racine du projet (il n'est **jamais** envoyé sur Git grâce au `.gitignore`).

```bash
# ============================================================
# YOUTH COMPUTING — Variables d'environnement Frontend
# Fichier : .env.local
# ⚠️  NE JAMAIS COMMITER CE FICHIER SUR GIT
# ============================================================

# --- URL de l'API Backend (FastAPI) ---
# En développement local (backend lancé en parallèle)
NEXT_PUBLIC_API_URL=http://localhost:8000

# En staging
# NEXT_PUBLIC_API_URL=https://api-staging.youthcomputing.mg

# En production
# NEXT_PUBLIC_API_URL=https://api.youthcomputing.mg

# --- URL du site (pour les liens absolus, sitemap, etc.) ---
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# --- Google Maps (pour la page Contact) ---
# Obtenir sur : https://console.cloud.google.com/
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=votre_cle_google_maps_ici

# --- Google Analytics 4 (optionnel en dev) ---
# Obtenir sur : https://analytics.google.com/
NEXT_PUBLIC_GA_MEASUREMENT_ID=G-XXXXXXXXXX

# --- Sentry (optionnel en dev, obligatoire en prod) ---
# Obtenir sur : https://sentry.io/
NEXT_PUBLIC_SENTRY_DSN=https://xxxxxxxx@sentry.io/xxxxxxx

# --- Nom du site (utilisé dans les balises meta) ---
NEXT_PUBLIC_SITE_NAME="Youth Computing"
```

### Fichier `.env.example` (à commiter sur Git)

Ce fichier sert de référence pour les autres développeurs. Il contient les mêmes clés mais **sans les valeurs sensibles** :

```bash
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_SITE_URL=
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=
NEXT_PUBLIC_GA_MEASUREMENT_ID=
NEXT_PUBLIC_SENTRY_DSN=
NEXT_PUBLIC_SITE_NAME=
```

> ⚠️ **Important** : Toute variable préfixée `NEXT_PUBLIC_` est visible dans le navigateur. Ne jamais y mettre de secrets (clés privées, mots de passe).

---

## 6. Charte graphique & Design System

Le design suit la **charte graphique officielle de Youth Computing**. Ces valeurs sont déjà préconfigurées dans `tailwind.config.ts`.

### Couleurs

| Nom | Code HEX | Utilisation |
|---|---|---|
| `ycBlue` | `#010B40` | Headers, CTA principaux, fond navbar |
| `ycFuchsia` | `#F13544` | Accents, liens actifs, boutons secondaires |
| Blanc | `#FFFFFF` | Fond principal |
| Gris clair | `#F8F9FA` | Fonds de sections alternées |

Configuration dans `tailwind.config.ts` :

```typescript
// tailwind.config.ts
import type { Config } from "tailwindcss";

const config: Config = {
  content: [
    "./pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      colors: {
        ycBlue: {
          DEFAULT: "#010B40",
          50: "#E8EAFF",
          100: "#C5CBFF",
          900: "#010B40",
        },
        ycFuchsia: {
          DEFAULT: "#F13544",
          light: "#FF6B78",
          dark: "#C01E2C",
        },
      },
      fontFamily: {
        ubuntu: ["Ubuntu", "sans-serif"],
        gothic: ["Century Gothic", "CenturyGothic", "AppleGothic", "sans-serif"],
        brush: ["Dry Brush", "cursive"],
      },
    },
  },
  plugins: [],
};

export default config;
```

### Typographie

| Rôle | Police | Import |
|---|---|---|
| Titres, interface | **Ubuntu** | Google Fonts |
| Corps de texte | **Century Gothic** | Police système / Google Fonts |
| Éléments créatifs | **Dry Brush** | Google Fonts / locale |

Import Google Fonts dans `app/layout.tsx` :

```typescript
import { Ubuntu } from "next/font/google";

const ubuntu = Ubuntu({
  subsets: ["latin"],
  weight: ["300", "400", "500", "700"],
  variable: "--font-ubuntu",
});
```

### Utilisation dans les composants

```tsx
// Bouton principal Youth Computing
<button className="bg-ycBlue text-white hover:bg-ycBlue/90 px-6 py-3 rounded-lg font-ubuntu font-medium transition-colors">
  S'inscrire maintenant
</button>

// Accent fuchsia
<span className="text-ycFuchsia font-semibold">Youth Computing</span>

// Section avec fond alterné
<section className="bg-gray-50 py-16">
  ...
</section>
```

---

## 7. Pages & Routing

### Site Public (accessible à tous)

| Route | Fichier | Description |
|---|---|---|
| `/` | `app/(public)/page.tsx` | Accueil : hero, stats, témoignages, CTA |
| `/a-propos` | `app/(public)/a-propos/page.tsx` | Présentation, organigramme, équipe |
| `/formations` | `app/(public)/formations/page.tsx` | Liste des formations avec filtres |
| `/formations/[slug]` | `app/(public)/formations/[slug]/page.tsx` | Détail + formulaire d'inscription |
| `/communaute-y2c` | `app/(public)/communaute-y2c/page.tsx` | Y2C : activités, avantages, adhésion |
| `/projets` | `app/(public)/projets/page.tsx` | Portfolio des réalisations |
| `/projets/[slug]` | `app/(public)/projets/[slug]/page.tsx` | Étude de cas détaillée |
| `/blog` | `app/(public)/blog/page.tsx` | Liste des articles |
| `/blog/[slug]` | `app/(public)/blog/[slug]/page.tsx` | Article complet |
| `/contact` | `app/(public)/contact/page.tsx` | Formulaire + carte + réseaux |

### Back-office (accès restreint — authentification requise)

| Route | Fichier | Description |
|---|---|---|
| `/login` | `app/(admin)/login/page.tsx` | Connexion administrateur |
| `/dashboard` | `app/(admin)/dashboard/page.tsx` | Vue d'ensemble & statistiques |
| `/dashboard/formations` | `app/(admin)/dashboard/formations/page.tsx` | Gestion des formations |
| `/dashboard/articles` | `app/(admin)/dashboard/articles/page.tsx` | Gestion du blog |
| `/dashboard/membres-y2c` | `app/(admin)/dashboard/membres-y2c/page.tsx` | Membres Y2C |
| `/dashboard/utilisateurs` | `app/(admin)/dashboard/utilisateurs/page.tsx` | Comptes admin |
| `/dashboard/messages` | `app/(admin)/dashboard/messages/page.tsx` | Messages de contact |

---

## 8. Composants principaux

### Client HTTP (`lib/api.ts`)

Ce fichier centralise toutes les appels à l'API FastAPI.

```typescript
// lib/api.ts
import axios from "axios";

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  headers: {
    "Content-Type": "application/json",
  },
});

// Intercepteur : ajoute automatiquement le token JWT à chaque requête
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("access_token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Intercepteur : gère les erreurs 401 (token expiré)
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Rediriger vers /login
      window.location.href = "/login";
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Store d'authentification (`store/authStore.ts`)

```typescript
// store/authStore.ts
import { create } from "zustand";

interface User {
  id: number;
  email: string;
  role: "super_admin" | "admin" | "editor" | "contributor";
}

interface AuthStore {
  user: User | null;
  isAuthenticated: boolean;
  setUser: (user: User) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  isAuthenticated: false,
  setUser: (user) => set({ user, isAuthenticated: true }),
  logout: () => {
    localStorage.removeItem("access_token");
    set({ user: null, isAuthenticated: false });
  },
}));
```

---

## 9. Scripts disponibles

```bash
# Démarrer le serveur de développement (hot reload activé)
pnpm dev

# Construire l'application pour la production
pnpm build

# Lancer l'application construite (pour tester en local avant déploiement)
pnpm start

# Vérifier les erreurs TypeScript et ESLint
pnpm lint

# Corriger automatiquement les erreurs de lint corrigeables
pnpm lint:fix

# Formater le code avec Prettier
pnpm format

# Lancer les tests unitaires
pnpm test

# Lancer les tests en mode watch (pendant le développement)
pnpm test:watch

# Lancer les tests E2E avec Playwright
pnpm test:e2e
```

---

## 10. Connexion à l'API Backend

Le frontend communique avec le backend **FastAPI** via des appels HTTP REST.

### En développement local

Lance le backend FastAPI dans un terminal séparé (voir le README du backend), puis configure :

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### Exemple d'appel API

```typescript
// hooks/useFormations.ts
import { useEffect, useState } from "react";
import api from "@/lib/api";

export function useFormations() {
  const [formations, setFormations] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    api.get("/api/formations")
      .then((res) => setFormations(res.data))
      .catch(() => setError("Impossible de charger les formations"))
      .finally(() => setLoading(false));
  }, []);

  return { formations, loading, error };
}
```

### Endpoints utilisés

| Action | Méthode | Endpoint |
|---|---|---|
| Liste des formations | GET | `/api/formations` |
| Détail formation | GET | `/api/formations/{slug}` |
| Inscription formation | POST | `/api/formations/{id}/register` |
| Adhésion Y2C | POST | `/api/y2c/register` |
| Liste des articles | GET | `/api/articles` |
| Détail article | GET | `/api/articles/{slug}` |
| Envoyer message contact | POST | `/api/contact` |
| Connexion admin | POST | `/api/auth/login` |

---

## 11. Déploiement

### Déploiement sur Vercel (recommandé)

Vercel est la plateforme officielle de Next.js. Le déploiement est entièrement automatisé.

**Étape 1** — Connecter le dépôt GitHub à Vercel :
1. Aller sur https://vercel.com et se connecter
2. Cliquer sur "New Project" → importer le dépôt GitHub
3. Vercel détecte automatiquement Next.js

**Étape 2** — Configurer les variables d'environnement dans Vercel :
- Dans les paramètres du projet → "Environment Variables"
- Ajouter toutes les variables de `.env.local` avec les valeurs de **production**

**Étape 3** — Déploiement automatique :
- Chaque `git push` sur `main` → déploiement en **production**
- Chaque `git push` sur `develop` → déploiement en **staging** (preview URL)

### Déploiement manuel (build local)

```bash
# 1. Construire l'application
pnpm build

# 2. Vérifier le build localement
pnpm start

# 3. Le dossier .next/ contient l'application prête pour la production
```

---

## 12. Conventions de code

### Nommage des fichiers

| Type | Convention | Exemple |
|---|---|---|
| Composants React | PascalCase | `HeroSection.tsx` |
| Hooks | camelCase avec `use` | `useFormations.ts` |
| Utilitaires | camelCase | `formatDate.ts` |
| Types | camelCase | `formation.ts` |
| Pages (Next.js) | lowercase | `page.tsx`, `layout.tsx` |

### Règle des commits (Conventional Commits)

Utilise ce format pour tous les commits :

```
<type>(<scope>): <description courte>

types disponibles :
  feat     → nouvelle fonctionnalité
  fix      → correction de bug
  chore    → tâche de maintenance (deps, config...)
  style    → mise en forme uniquement (pas de logique)
  refactor → refactorisation sans changement fonctionnel
  docs     → documentation
  test     → ajout/modification de tests
```

Exemples :

```bash
git commit -m "feat(formations): ajouter le formulaire d'inscription"
git commit -m "fix(header): corriger le menu mobile sur iOS"
git commit -m "chore(deps): mettre à jour next vers 14.2.0"
git commit -m "docs(readme): ajouter la section déploiement"
```

### Branches Git

```
main        → production (code stable, déployé sur youthcomputing.mg)
develop     → staging (intégration continue, déployé sur staging.youthcomputing.mg)
feat/xxx    → nouvelle fonctionnalité (ex: feat/inscription-formation)
fix/xxx     → correction de bug (ex: fix/menu-mobile)
chore/xxx   → maintenance (ex: chore/update-dependencies)
```

---

## 13. Contribution

Pour contribuer au projet, suis ce workflow :

```bash
# 1. S'assurer d'être à jour
git checkout develop
git pull origin develop

# 2. Créer une branche pour ta fonctionnalité
git checkout -b feat/ma-nouvelle-fonctionnalite

# 3. Développer et commiter régulièrement
git add .
git commit -m "feat(scope): description claire de ce que tu as fait"

# 4. Pousser ta branche
git push origin feat/ma-nouvelle-fonctionnalite

# 5. Ouvrir une Pull Request vers develop sur GitHub
# → Remplir le template de PR
# → Assigner un reviewer (peer review obligatoire)
# → Attendre l'approbation avant de merger
```

> 🔒 **Règle** : On ne pousse **jamais directement** sur `main` ou `develop`. Tout passe par une Pull Request.

---

## 14. FAQ & Dépannage

### ❌ `pnpm: command not found`

```bash
npm install -g pnpm
```

### ❌ Erreur "Module not found: Can't resolve '@/components/...'"

Vérifie que `tsconfig.json` contient bien :
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

### ❌ Le site charge mais les données ne s'affichent pas

Vérifie que :
1. Le backend FastAPI est bien lancé (`pnpm run dev` côté backend)
2. `NEXT_PUBLIC_API_URL` dans `.env.local` pointe vers la bonne URL
3. Le backend n'est pas bloqué par CORS (vérifier la config FastAPI)

### ❌ Erreur TypeScript au build

Lance `pnpm lint` pour identifier les erreurs précises. Les erreurs TypeScript bloquent le build en production — elles doivent toutes être corrigées.

### ❌ Les styles Tailwind ne s'appliquent pas

Vérifie que le fichier concerné est bien inclus dans `content` de `tailwind.config.ts` :
```typescript
content: [
  "./app/**/*.{js,ts,jsx,tsx,mdx}",
  "./components/**/*.{js,ts,jsx,tsx,mdx}",
],
```

### ❌ shadcn/ui : composant introuvable

Installe-le avec :
```bash
pnpm dlx shadcn@latest add <nom-du-composant>
# Exemple :
pnpm dlx shadcn@latest add select
```

---

## 🤝 Contacts

| Rôle | Contact |
|---|---|
| Chef de Projet | contact@youthcomputing.mg |
| Backend (API) | Voir le dépôt `portfolio-backend` |
| Design (Figma) | Voir le dossier partagé sur Google Drive |

---

## 📄 Licence

Projet propriétaire — Youth Computing © 2026. Tous droits réservés.  
Développé à Fianarantsoa, Madagascar 🇲🇬

---

*Ce README a été rédigé conformément au Manuel de Procédures de Youth Computing (article 17, Partie V) et au Cahier de Charge du Projet Portfolio v1.0 — Février 2026.*
