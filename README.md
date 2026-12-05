# Portfolio

> ⚠️ **Projet en cours de développement (WIP)** — Des fonctionnalités, ajustements visuels et contenus sont régulièrement ajoutés.

Portfolio et blog réunis sur un même site, au design minimaliste : fond bleu nuit, une seule typographie (Geist), de grands titres centrés et beaucoup d'espace. Tout le contenu (identité, projets, articles) vit dans des fichiers **YAML** et **Markdown** : ajouter un projet ou un article revient à ajouter un fichier.

---

## ✨ Fonctionnalités

- **Page d'accueil unique :** grand titre plein écran, une tuile par projet façon page produit, derniers articles, section « À propos » avec la stack, appel au contact.
- **Études de cas :** une page par projet (`/work/[slug]`) générée depuis son fichier Markdown, avec lien vers le projet suivant.
- **Blog :** liste complète des articles (`/writing`) et page par article (`/articles/[slug]`) avec temps de lecture.
- **Contenu piloté par fichiers :** YAML + Markdown (front-matter) servis par une petite API Nitro.
- **Responsive :** mobile, tablette et desktop, menu plein écran sur mobile.
- **Design tokens :** couleurs, échelle typographique et largeurs centralisées dans `app/assets/css/global.css`.

---

## 🛠️ Tech Stack

### Core
- **Framework :** [Nuxt 4](https://nuxt.com/) & [Vue 3](https://vuejs.org/)
- **Langage :** [TypeScript](https://www.typescriptlang.org/)

### Style & UI
- **CSS :** [Tailwind CSS v4](https://tailwindcss.com/) via `@tailwindcss/vite`, avec un thème personnalisé (`@theme`)
- **Typographie :** [Geist](https://vercel.com/font) & Geist Mono, chargées par `@nuxt/fonts`
- **Icônes :** `@nuxt/icon` (packs Lucide & Simple Icons)
- **Images :** `@nuxt/image`
- **Classes :** `clsx` & `tailwind-merge` (helper `cn`)

### Contenu
- `js-yaml` pour `site.yml`, `front-matter` + `marked` pour les fichiers Markdown

---

## 🚀 Lancer le projet

```bash
pnpm install
pnpm dev        # http://localhost:3000
pnpm build      # build de production
pnpm preview    # prévisualiser le build
```

---

## ✍️ Gérer le contenu

Tout se trouve dans `server/assets/`.

### Identité — `site.yml`
Nom, rôle, localisation, disponibilité, intro, texte « À propos », stack, titre de contact, e-mail et réseaux sociaux.

### Projets — `projects/*.md`
Un fichier par projet ; le nom du fichier devient l'URL (`/work/<nom>`).

```md
---
title: "ClientSwap"
summary: "Une phrase qui résume le projet."
category: "Tool"
year: "2026"
role: "Solo developer"
order: 1                  # ordre d'affichage
thumbnail: "clientswap.png" # dans public/images/thumbnails/
link: "https://clientswap.io"
source: ""                # lien vers le code (optionnel)
stack:
  - "TypeScript"
---

## L'étude de cas en Markdown…
```

### Articles — `articles/*.md`

```md
---
title: "Titre de l'article"
description: "Résumé affiché dans les listes."
date: 2026-11-17
tags:
  - Nuxt
thumbnail: ""
draft: false              # true pour masquer l'article
---

Contenu en Markdown…
```

---

## 📁 Structure du projet

```text
├── app/
│   ├── assets/css/global.css   # Design tokens Tailwind + styles du contenu Markdown
│   ├── components/
│   │   ├── home/               # Sections de l'accueil (hero, work, writing, about)
│   │   └── ui/                 # En-tête, pied de page, titre de section, liste d'articles
│   ├── composables/useSite.ts  # Données de site.yml partagées entre composants
│   ├── layouts/default.vue     # En-tête + page + contact/pied de page
│   ├── pages/
│   │   ├── index.vue           # Accueil
│   │   ├── writing.vue         # Tous les articles
│   │   ├── articles/[slug].vue # Article
│   │   └── work/[slug].vue     # Étude de cas
│   ├── types/content.ts        # Types Site, Project, Article
│   ├── utils/                  # cn, formatDate (auto-importés)
│   ├── app.vue
│   └── error.vue               # Page d'erreur / 404
├── public/images/thumbnails/   # Visuels des projets et articles
└── server/
    ├── api/                    # /api/site, /api/projects, /api/articles
    ├── assets/                 # site.yml, projects/*.md, articles/*.md
    └── utils/content.ts        # Lecture et parsing du contenu
```
