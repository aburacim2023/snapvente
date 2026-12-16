# SnapVente

**Une photo. Une annonce prête à vendre.**

Générez un titre accrocheur, une description vendeuse, des hashtags et le juste prix pour **Vinted**, **Leboncoin** et **Etsy** en 10 secondes grâce à Google Gemini.

## Fonctionnalités

- Upload de 1 à 3 photos (drag & drop, galerie, caméra mobile) avec compression automatique côté client (max `1024 px`, JPEG `0.8`).
- Sélecteur de plateforme (**Vinted**, **Leboncoin**, **Etsy**) adaptant automatiquement le ton de la description.
- Sortie JSON structurée via `@google/genai` côté serveur (`/api/generate`), clé `GEMINI_API_KEY` jamais exposée côté client.
- Copie en un clic sur chaque bloc, sur chaque hashtag individuellement, ou via **« Tout copier »**.
- Mode Clair & Mode Sombre persisté avec logo adaptatif.
- Protection anti-abus intégrée (rate limit de 5 annonces / heure par IP, optimisé pour le Free Tier Gemini) et en-têtes de sécurité HTTP.

## Démarrage local

1. Copiez `.env.example` en `.env.local` et ajoutez votre clé :

```env
GEMINI_API_KEY=votre_cle_api_gemini
```

2. Installez les dépendances et lancez le serveur :

```bash
npm install
npm run dev
```

Ouvrez `http://localhost:3000`.

## Déploiement en production (Vercel recommandé)

1. Poussez ce dépôt sur GitHub / GitLab / Bitbucket (`.env.local` est déjà ignoré par `.gitignore`).
2. Importez le projet sur [Vercel](https://vercel.com/new) (framework détecté automatiquement : **Next.js**).
3. Ajoutez la variable d'environnement `GEMINI_API_KEY` dans **Settings → Environment Variables**.
4. Cliquez sur **Deploy** : votre site **SnapVente** est en ligne en HTTPS.
