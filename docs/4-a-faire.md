# 4 — À faire avant l'ouverture au public (état au 28 novembre 2026)

> Ce que seule l'équipe peut fournir ou faire. Cochez au fur et à mesure (`- [x]`).
> Ce document n'est pas un avis juridique ni fiscal : faites valider les étapes juridiques par un expert-comptable et
> un avocat.

**Légende** : 🔴 bloque l'ouverture au public · 🟠 nécessaire pour une fonction du site · 🟢 confort

## Tout de suite

- [x] 🔴 **Publication du site depuis `main`** (fait le 28 novembre) : console Firebase → App Hosting → le backend du site → Paramètres →
  branche de publication : remplacer `claude/dazzling-ramanujan-b80cb8` par **`main`**. (Les anciennes branches
  seront supprimées ensuite ; leur historique reste dans la branche `archive`.)
- [ ] 🟢 **Identifiant Instagram** : la pastille « Suivez-nous sur Instagram » devient un lien dès qu'il est renseigné
  (`apps/web/lib/site.ts`).

## Société, banque, paiement 🔴

Chemin critique : expert-comptable → société → compte bancaire professionnel → contrat de paiement → paiements réels.

- [ ] Expert-comptable : forme juridique (SARL conseillée), objet social, modèle d'encaissement (Wenzy encaisse
  35 DH ; l'addition est réglée sur place au partenaire), TVA des places et de l'abonnement, modèle de facture.
- [ ] Société créée : raison sociale, siège, RC, IF, ICE.
- [ ] Compte bancaire professionnel et RIB (virements).
- [ ] **Carte bancaire (CMI)** : contrat et identifiants du magasin ; secrets `CMI_CLIENT_ID` et `CMI_STORE_KEY` ;
  rôle « Cloud Functions Admin » au compte de déploiement ; `CMI_ENABLED=true` ; adresse de retour
  `https://europe-west1-<projet>.cloudfunctions.net/cmiCallback` ; essais en « Test CMI » puis passage en « Réel »
  (back-office → Paramètres → Paiement).

## Informations légales (affichées « à compléter » sur le site) 🔴

Fichier `apps/web/lib/legal-info.ts`, et back-office → Paramètres → Société pour l'IF et la TVA.

- [ ] Éditeur (raison sociale), adresse du siège, ICE, RC.
- [ ] E-mails : support, données personnelles, sécurité (et sécurité informatique pour les failles).
- [ ] Tant que raison sociale, siège et ICE manquent, les documents envoyés restent des « reçus ».

## Données personnelles — CNDP (loi 09-08) 🔴

Pas d'ouverture au public ni de vraies données clients avant les récépissés.

- [ ] Déclaration des traitements (numéro de récépissé).
- [ ] Autorisation de transfert hors du Maroc (hébergement Google en Belgique et aux Pays-Bas, e-mails Brevo en France).
- [ ] Allergies et régime (donnée de santé) : accord explicite et effacement 30 jours après l'expérience
  (à automatiser avant la production).

## Textes juridiques : relecture par un avocat 🔴

- [ ] CGU, CGV, Confidentialité, Sécurité, Règles de la communauté, conditions des activités physiques et des
  organisateurs.
- [ ] Points précis : rétractation de l'abonnement (7 jours, moins les avantages utilisés) ; annulations tardives et
  absences (Pass suspendu 14 jours après 2 absences en 90 jours) ; recours sous 7 jours après une suspension ;
  durées de conservation (compte 3 ans, journaux 12 mois, comptabilité 10 ans) ; droit à l'image ; codes promo et
  frais de service ; délai de traitement des signalements (48 h).
- [ ] Vérifier que le 112 aboutit aux secours depuis un portable au Maroc (affiché avec le 19, le 177 et le 15).

## Services à brancher 🟠

- [ ] **E-mails réels (Brevo)** : compte et domaine d'envoi authentifié (SPF, DKIM, DMARC de `wenzy.ma`) ; secret
  `BREVO_API_KEY` ; `BREVO_ENABLED=true` ; dans Firestore `settings/email` :
  `{ provider: "brevo", fromEmail: "bonjour@wenzy.ma", fromName: "Wenzy" }` ; e-mail de test.
- [ ] **Connexion Google** : console Firebase → Authentication → Google : activer ; domaine du site autorisé.
- [ ] **WhatsApp (place libérée)** : modèle `wenzy_place_liberee` à faire valider par Meta ; secret `WHATSAPP_TOKEN` ;
  `WHATSAPP_ENABLED=true`. En attendant, les messages partent à la main depuis la boîte d'envoi du back-office.
- [ ] **Notifications push** : clé « Web Push » (console Firebase → Cloud Messaging), puis branchement.
- [ ] **Domaine définitif** et adresses e-mail ; retirer `NEXT_PUBLIC_NOINDEX` à l'ouverture.
- [ ] Après la mise en ligne : lancer une fois `scripts/backfill-venue-geo.ts`.

## Contenu 🟠

- [ ] **Vraies photos** des lieux et des rendez-vous (droits et accord des personnes reconnaissables). Les photos
  actuelles sont provisoires, notamment : accroches des pages vitrines, « Découvrez votre table », connexion.
- [ ] Accord des personnes visibles sur la galerie d'À propos.
- [ ] **Liens de l'application** (App Store, Google Play) dès sa publication : les badges deviennent cliquables.
- [ ] Traductions : relecture de l'arabe (textes juridiques, aide, blog) ; titres et descriptions des expériences en
  anglais et en arabe dans le back-office.
- [ ] Relire les articles du centre d'aide, surtout côté partenaires ; décider qui traite les candidatures
  partenaires et en combien de temps.
