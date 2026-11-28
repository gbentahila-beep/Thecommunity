# 1 — Le produit Wenzy (état au 28 novembre 2026)

> Ce que fait le site aujourd'hui, côté membre et côté équipe. Les règles chiffrées viennent du code
> (`packages/shared`) : si une valeur change dans le code, ce document doit suivre.

## L'idée

Wenzy organise chaque semaine, à Casablanca, des rendez-vous en petit groupe pour rencontrer de nouvelles personnes,
sans rien avoir à organiser : on choisit son rendez-vous, l'équipe compose le groupe et réserve le lieu.
Signature : **« Your people are out there. »** Ouverture prévue ensuite à Rabat, Marrakech, Tanger et Agadir
(villes affichées « Bientôt »).

## Les trois formats

| Format | Ce que c'est | Rythme |
|---|---|---|
| **Tables** | Dîner, café, brunch (parfois déjeuner) à 4 à 6 personnes, dans un restaurant partenaire | Rendez-vous fixes : **Dîner du mercredi 20h30**, **Café du samedi 16h**, **Brunch du dimanche 12h30** |
| **Activités** | Une activité en groupe (running, céramique, padel, yoga, escape game…) | **Une par semaine** (le samedi, en rotation), parfois des dates en plus |
| **Événements** | Afterwork, soirées, éditions spéciales | **De temps en temps** |

- **Gammes des Tables** : Casual, Premium (chaque semaine) et **Exclusive le premier mercredi du mois**. La gamme fixe
  le type de lieu et le budget sur place ; on la choisit en réservant. Option « j'accepte la gamme voisine ».
- **Éditions spéciales** : Girls only, expatriés, nouveaux en ville (`SPECIAL_EDITIONS`).
- Les rendez-vous se créent depuis le back-office → Rendez-vous (6 semaines ouvertes à l'avance ; une date ouverte à
  la fois, deux avec le Pass).

## Le prix

- **35 DH en ligne** par place (`DEFAULT_WENZY_PRICE`, réglable) : c'est la réservation Wenzy.
- **Sur place, chacun règle son addition** (ou le prix de l'activité) directement au lieu partenaire. Le prix sur
  place est annoncé, ou donné en fourchette selon la gamme.
- **Abonnement** (page « Abonnement », offres réglables dans le back-office) :
  - **Carnet** : 3 sorties, 1 offerte, valable 3 mois (en ligne : 70 DH) ;
  - **Pass** : la place est incluse (0 DH en ligne), accès en avant-première, priorité sur la liste d'attente
    (en ligne : 1 mois 99 DH, 6 mois 449 DH) ;
  - Pass : **2 réservations à venir** au plus ; **2 absences en 90 jours → Pass suspendu 14 jours** ;
    **rétractation sous 7 jours** (moins les avantages utilisés). Paiement en une fois, sans renouvellement automatique.

## Le déroulé d'un rendez-vous (exemple : Dîner du mercredi)

1. **Réservation** jusqu'à la veille 20h30 : 35 DH en ligne, ou inclus avec le Pass. Complet ? Liste d'attente
   (une place libérée est proposée pendant **4 h**).
2. **La veille, 20h30** : les inscriptions ferment, l'équipe compose les tables (langues, âges, centres d'intérêt).
3. **La veille, 21h30** : le lieu, l'adresse et un aperçu de la table sont dévoilés (notification et e-mail).
   Pour les activités, le lieu est connu dès la réservation.
4. **30 minutes avant** : check-in « Je suis là », on découvre sa table et les prénoms ; le chat de la table s'ouvre.
5. **Sur place** : 4 à 6 personnes, chacun règle sa consommation.
6. **Après** : le chat reste ouvert **14 jours** ; avis ; « J'aimerais revoir… » (envie partagée, visible
   **60 jours**, seulement si elle est réciproque).

Annulation : remboursement selon les conditions affichées sur l'expérience (le plus souvent intégral jusqu'à 48 h
avant) ; on peut aussi déplacer sa place sur une autre date.

## Les pages du site

**Public** : Accueil (sections réglables dans le back-office), Découvrir (calendrier et formats), fiche d'un
rendez-vous, Comment ça marche, À propos, Abonnement, Avis, Blog (thèmes : City guide, Conversation, Amitié,
Comment fonctionne Wenzy), Centre d'aide et FAQ, Sécurité, Règles de la communauté, CGU, CGV, Confidentialité,
Contact, Kit presse, Devenir lieu partenaire, Devenir organisateur. Trois langues : français, anglais, arabe.

**Membre** (barre du bas sur téléphone : Accueil, Découvrir, Mon groupe, Réservations, Menu) : Bonjour + prochaine
expérience, Mes réservations et leur détail (lieu, table, check-in, reçu, signalement), Mon groupe (envies partagées,
groupes et chat), Mon profil, Préférences, Notifications, Historique et favoris, Mes factures.

**Organisateurs** : espace `/pro` (activités, dates, encaissements). **Équipe** : back-office `/admin`
(rendez-vous, modèles d'événements, sessions, réservations, demandes, programme du jour, attribution des tables,
partenaires, organisateurs, avis, signalements, paiements, remboursements, virements, abonnement, promos,
statistiques, vitrine et sections de l'accueil, paramètres).

## Règles de sécurité de la communauté

Lieux publics vérifiés, règles acceptées par tous avant de réserver, minimum partagé (prénom, photo ou Bab, centres
d'intérêt ; jamais de numéro ni de réseaux), signalement en un geste ; Wenzy n'est pas une application de rencontre
amoureuse. Dès 18 ans.
