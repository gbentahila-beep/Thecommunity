# 2 — Technique (état au 28 novembre 2026)

## En bref

- **Site** : Next.js 16 (App Router, Turbopack), React 19, TypeScript, Tailwind CSS v4, next-intl (fr, en, ar),
  icônes lucide-react. Dossier `apps/web`.
- **Serveur** : Firebase — Auth, Firestore, Storage, Cloud Functions v2 (`functions/`), App Check.
  Logique métier partagée et testée dans `packages/shared` (prix, réservations, Pass, tables, avis…).
- **Le navigateur n'écrit rien de sensible** : places, prix, paiements, rôles et groupes passent par les fonctions
  serveur, dans des transactions Firestore.
- **Montants en centimes**, dates en UTC affichées à l'heure de Casablanca, textes localisés.

## Où est publié le site

| Quoi | Comment |
|---|---|
| Site | **Firebase App Hosting**, branché sur la branche GitHub **`main`** (réglage dans la console Firebase), environ 4 minutes après chaque envoi. Adresse d'essai : `thecommunity-web--the-community-36766.europe-west4.hosted.app` (non indexée). |
| Règles, index, fonctions, contenu de départ | GitHub Actions `deploy-dev.yml` à chaque envoi sur `main` (projet d'essai `the-community-36766`). |
| Réglages du site publié | `apps/web/apphosting.yaml` (bandeau démo désactivé, `NEXT_PUBLIC_NOINDEX=true` tant que le site est en essai). |

Une seule branche de travail : **`main`**. L'historique complet des anciennes branches est conservé dans la branche
**`archive`** (rien n'est perdu).

## Arborescence

```
apps/web/            site Next.js
  app/[locale]/      pages publiques et espace membre (espace/), paiement, réservation
  app/admin/         back-office de l'équipe
  app/pro/           espace organisateurs
  components/        composants (brand/ : marque, home/ : accueil, account/ : espace membre…)
  content/           textes longs : blog, aide, pages légales, presse
  messages/          traductions fr.json, en.json, ar.json
  lib/               accès aux données, authentification, formats
  public/images/     photos, illustrations, marque, modèles d'événements
packages/shared/     règles métier et constantes, avec leurs tests (Vitest)
functions/src/       fonctions serveur, par domaine (voir plus bas)
firebase/            règles Firestore et Storage, index, tests des règles
scripts/             amorçage (seed), super-admin, migrations ponctuelles
tests/e2e/           parcours de bout en bout (Playwright)
docs/                cette documentation
```

## Fonctions serveur (`functions/src`)

Par domaine : `reservations`, `requests` (demandes de participation), `waitlist`, `tables` (composition, révélation,
chat), `groups`, `meet` (envies partagées), `rendezvous` (génération des dates), `membership` (Pass, Carnet),
`payments` (virement, CMI), `refunds`, `invoices`, `reviews`, `notify` et `mail` (e-mails, modèles), `whatsapp`,
`organizers`, `commissions`, `proposals`, `pricing`, `catalog`, `experiences`, `account`, `admin`, `public`,
`maintenance`.

## Données (Firestore)

Principales collections : `users`, `experiences` (la fiche), `sessions` (les dates), `rendezvous`, `reservations`,
`bookingRequests`, `waitlist`, `seatLocks`, `groups` et `messages` (tables et chat), `meetWishes`, `connections`,
`reviews`, `reports`, `memberships`, `membershipPlans`, `carnets`, `payments`, `paymentEvents`, `refundRequests`,
`invoices`, `promoCodes`, `partners`, `partnerApplications`, `venueRequests`, `organizers`, `payouts`,
`commissionRules`, `commissionLedger`, `notifications`, `mail`, `whatsapp`, `favorites`, `newExperienceAlerts`,
`categories`, `cities`, `settings`, `statsDaily`, `auditLogs`, `dataRequests`.

**Expérience ≠ session** : la fiche (texte, photos, avis) est séparée de ses dates (places, réservations, tables).

## Rôles

Custom claims attribués uniquement côté serveur : `user`, `organizer`, `admin`, `superadmin`.

## Mode démo

Sans `NEXT_PUBLIC_FIREBASE_PROJECT_ID`, le site tourne sur des données de démonstration (`apps/web/lib/data/demo*`) :
utile en local. Le site en ligne lit les vraies données.

## Commandes

```bash
npm install
npm run dev                     # http://localhost:3000 (mode démo sans variables Firebase)
npm run test                    # tests de packages/shared (Vitest)
cd apps/web && npm run lint && npx tsc --noEmit
npm run emulators && npm run seed   # Firebase en local
```

## Secrets et réglages (jamais dans le chat ni dans le code)

Secrets Cloud : `BREVO_API_KEY` (e-mails), `CMI_CLIENT_ID` et `CMI_STORE_KEY` (carte bancaire), `WHATSAPP_TOKEN`.
Activation dans `functions/.env.<projet>` (`BREVO_ENABLED`, `CMI_ENABLED`, `WHATSAPP_ENABLED`).
Les étapes complètes sont dans [4 — À faire](4-a-faire.md).

## Repères dans le code

- Fonds, couleurs, classes de style : `apps/web/app/globals.css`.
- Marque (étincelles, trait souligné, formes de photo) : `apps/web/components/brand/doodles.tsx`.
- En-têtes : `PageHero` (pages vitrines), `PageHeader` et `StaticPage` (pages de texte).
- Sections de l'accueil réglables : `packages/shared/src/home.ts` (back-office → Accueil).
- Identifiant Instagram : `apps/web/lib/site.ts` (`INSTAGRAM_HANDLE`).
- Informations légales affichées : `apps/web/lib/legal-info.ts`.
- Les commentaires du code citent parfois d'anciens documents (« docs/22 », « docs/29 »…) : ils sont conservés dans
  la branche `archive`.
