# Wenzy

Chaque semaine à Casablanca, des rendez-vous en petit groupe pour rencontrer de nouvelles personnes : des tables
autour d'un dîner, d'un café ou d'un brunch, une activité, et de temps en temps un événement.
**Your people are out there.**

## Le dépôt

- `apps/web` : le site (Next.js, React, TypeScript, Tailwind CSS) — public, espace membre, back-office `/admin`,
  espace organisateurs `/pro`.
- `packages/shared` : règles métier partagées et testées.
- `functions` : fonctions serveur Firebase. `firebase` : règles et index.
- `docs` : la documentation, en cinq documents → [docs/README.md](docs/README.md).

Une seule branche : **`main`**, publiée par Firebase App Hosting. L'historique des anciennes branches est dans
**`archive`**.

## Développement

```bash
npm install
npm run dev        # http://localhost:3000 (données de démonstration sans variables Firebase)
npm run test
cd apps/web && npm run lint && npx tsc --noEmit
```

Avant l'ouverture au public : [docs/4-a-faire.md](docs/4-a-faire.md).
