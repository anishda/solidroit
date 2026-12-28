# Solidroit

Site statique collaboratif (Astro) : que faire en cas d'incident avec Ameli/CPAM/Cramif/CAF. Fiches par situation, sources légales, liens officiels, courriers types. **Information, pas conseil juridique.**

```sh
npm install
npm run dev          # http://localhost:4321
npm run build        # valide aussi le front-matter
npm run check:links  # vérifie les URLs (réseau requis)
```

- Contenu : `src/content/fiches`, `src/content/courriers` (schéma : `src/content.config.ts`).
- Contribuer : voir `CONTRIBUTING.md`.
- Tâches et notes projet : `keche.md`, suivi par [kechup](https://github.com/erogol/kechup) (consignes agents dans `AGENTS.md`).
- État actuel : 3 fiches pilotes et 2 modèles, tous en `brouillon` (aucune relecture humaine).

## Licences
Code : AGPL-3.0 (`LICENSE`). Contenu : CC BY-SA 4.0 (`CONTENT-LICENSE.md`).

## Mise en prod
Chaque fusion dans `main` se met en ligne seule sur le VPS :

1. `deploy.yml` construit l'image du site (`Dockerfile`) et la publie sur `ghcr.io/anishda/solidroit:deploy`. Si la construction échoue, rien n'est publié.
2. Sur le VPS, `pi-deploy` cherche une nouvelle image toutes les 5 minutes, l'installe et contrôle que le site répond. Sinon, il remet la version d'avant.

GitHub n'a ni secret ni accès au VPS. Le site n'est joignable que par Tailscale (`TAILSCALE_IP` dans le `.env` du VPS, port 18096), le temps de relire les fiches et de choisir un domaine.

```sh
docker build -t solidroit:current .   # essayer l'image en local
TAILSCALE_IP=127.0.0.1 docker compose up      # http://localhost:18096
```

Nom du site : variable `PUBLIC_SITE_NAME` à la construction (« Solidroit » par défaut).
