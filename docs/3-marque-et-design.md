# 3 — Marque et direction artistique (état au 28 novembre 2026)

> La charte telle qu'elle est appliquée sur le site. Version illustrée (captures, couleurs, Babs) :
> [`docs/charte/index.html`](charte/index.html). Toute nouvelle page suit ces règles : le site doit rester
> homogène, sur téléphone comme sur ordinateur.

## L'identité

- **Nom** : Wenzy (en arabe : وينزي, orthographe à faire relire avant impression). Ancien nom abandonné : The Host Club.
- **Signature** : « Your people are out there. » (gardée en anglais).
- **Logo** : « wen » en noir, « zy » manuscrit en dégradé corail → violet. Fichiers prêts à l'emploi :
  `apps/web/public/presse/` (logos encre, crème, noir, icône, en SVG et PNG) et `apps/web/public/images/brand/`.
- **Direction artistique** : « Soleil de Casa » (piste A, validée le 28 novembre). Chaleureuse, conviviale, premium :
  Wenzy doit donner envie de sortir et de rencontrer des gens, pas ressembler à une application de réservation.

## Couleurs

| Rôle | Valeur | Usage |
|---|---|---|
| Base | crème clair `#FBF7F2` | Fond de toutes les pages |
| Voile | pêche `#FBECE9` → lilas `#F4ECFB` | Une section sur deux, en long fondu (jamais de ligne de coupure) |
| Encre | `#141414` | Textes, boutons secondaires, onglet actif |
| Dégradé de marque | corail `#FF6A4D` → violet `#C25BE8` | Bouton principal, mot clé d'un titre, numéros, coches, ronds d'icônes forts |
| Pêche | `#FFE3D8` | Ronds d'icônes, fond emboîté des photos |
| Lilas | `#EFE1FB` | Ronds d'icônes, fond emboîté des photos |
| Cartes | blanc | Toutes les cartes, sur la base comme sur le voile |

- **Bandeau pêche-lilas** (`#FFF4EE` → `#FBEEF6` → `#EFE5FF`) : bandeau de clôture, encadrés forts (« L'essentiel »,
  « Vous ne trouvez pas votre réponse ? »).
- **Panneau sécurité** : clair lilas-pêche avec cartes blanches. **Plus de fond noir.**
- Bouton principal : **texte encre sur le dégradé** (le blanc se lit mal sur le corail).

## Typographie

- **Titres** : Newsreader (serif). Titre de page 38 px (téléphone) / 56 px (ordinateur), titre de section 30 / 40 px.
- **Texte** : Inter. **Arabe** : Amiri (titres) et IBM Plex Sans Arabic (texte).
- **Manuscrit** : Caveat, seulement pour la signature du pied de page et la légende des Babs.
- **Alignement** : titres **centrés** sur les pages vitrines (accueil, sections de présentation), **à gauche** sur les
  pages de contenu (texte, blog, aide, espace membre). L'introduction suit toujours l'alignement de son titre.

## Éléments de signature

- **Photo du haut en forme libre** (accueil et pages vitrines : Comment ça marche, À propos, Abonnement, Avis) : elle
  part du coin haut droit et passe derrière le menu sur ordinateur ; bord ondulé sur téléphone. Composant `PageHero`.
- **Trait souligné** en dégradé sous le titre principal des en-têtes photo.
- **Étincelles corail** : **une seule par page, collée au dernier mot du titre principal** (composant `TitleSparks`).
  Jamais sur une photo, dans un coin vide ou dans un panneau.
- **Halos** pêche et lilas en haut des pages sans photo (pages de texte, blog, aide, espace membre, menus).
- **Bandeau de clôture** : la photo de groupe face à la mosquée Hassan II, **ciel retiré**, posée sur le bandeau
  pêche-lilas (accueil, Comment ça marche, À propos, Abonnement).
- **Photos emboîtées** : une photo posée sur un fond pêche ou lilas légèrement tourné, **réservée aux photos
  seules** (histoire d'À propos, cartes des formats, « Pourquoi venir », guide du blog, couverture d'article,
  connexion). Jamais sur les cartes de rendez-vous, Découvrir, la galerie ni la photo du haut.
- **Ronds d'icônes** pêche ou lilas (dégradé de la lumière en haut à gauche) ; en dégradé de marque pour les étapes.
- **Babs** : sept petits personnages (Wen, Toast, Sprint, Pixel, Doodle, Scout, Memo), un par univers, avec leurs
  humeurs. Ils remplissent les états vides et ponctuent quelques titres. Code : `components/brand/bab*.tsx`.

## Composants

- **Cartes** : blanches, très arrondies (24 à 28 px), ombre douce.
- **Carte de rendez-vous** (une seule pour tout le site) : photo, date, lieu, gamme, places libres, pastille d'état ;
  grille sur ordinateur, lignes sur téléphone ; les rendez-vous complets passent en noir et blanc.
- **Pastilles** : filtres, onglets, ville, calendrier (blanc cerclé, encre quand choisi).
- **Formats** : cartes photo pleine hauteur, nom en serif blanc ; défilement horizontal sur téléphone.
- **Badges des stores** : logo Apple / Google Play, « Bientôt sur » tant que l'application n'est pas publiée.
- **Animation** : à l'apparition, chaque bloc de section monte doucement en fondu au rythme du défilement ; rien
  n'est caché si l'appareil demande moins d'animations.
- **Pied de page** : du crème au lilas ; pastille « Suivez-nous sur Instagram » sous le logo ; signature manuscrite.

## Les mots

- Pas de point médian (« en solo », « inscrits »). Pas de ton niais.
- **« l'addition »** (pas « le repas ») pour ce qui se règle sur place. **« Abonnement »** pour la page des offres.
- Formats : **Tables** (dîner, café, brunch, parfois déjeuner), **Activités** (une par semaine), **Événements**
  (de temps en temps).
- On garde les vrais textes : la direction artistique change le style, jamais le contenu.
