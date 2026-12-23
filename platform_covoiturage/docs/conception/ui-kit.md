# UI Kit & Design System : Plateforme de Covoiturage au Maroc

## 1. Fondations Graphiques & Design Tokens (Tailwind CSS)

Le Design System utilise Tailwind CSS afin de garantir une interface moderne, responsive, accessible et cohérente sur l'ensemble de la plateforme.

L'identité visuelle repose sur trois valeurs : la confiance, la mobilité et la simplicité.

### A. Palette Chromatique

#### Couleurs principales

| Couleur | Tailwind CSS | Code HEX | Utilisation |
|---|---|---|---|
| Vert émeraude | `emerald-700` | `#047857` | Identité visuelle, boutons principaux et liens actifs |
| Vert foncé | `emerald-800` | `#065F46` | Survol des boutons principaux |
| Vert clair | `emerald-50` | `#ECFDF5` | Arrière-plans et éléments sélectionnés |
| Bleu nuit | `slate-900` | `#0F172A` | Titres, sidebar et footer |

#### Couleurs fonctionnelles

| Fonction | Tailwind CSS | Code HEX |
|---|---|---|
| Succès | `green-700` | `#15803D` |
| Information | `blue-700` | `#1D4ED8` |
| Avertissement | `amber-800` | `#92400E` |
| Erreur et danger | `red-700` | `#B91C1C` |

#### Couleurs neutres

| Élément | Tailwind CSS | Code HEX |
|---|---|---|
| Fond principal | `slate-50` | `#F8FAFC` |
| Cartes et formulaires | `white` | `#FFFFFF` |
| Bordures | `slate-200` | `#E2E8F0` |
| Titres | `slate-900` | `#0F172A` |
| Texte secondaire | `slate-600` | `#475569` |
| Métadonnées | `slate-500` | `#64748B` |

### B. Échelle Typographique

- **Famille de police :** Inter, sans-serif.
- **Police de secours :** Police système.

| Élément | Taille | Classes Tailwind |
|---|---:|---|
| Titre Hero | 48 px | `text-5xl font-bold` |
| Titre principal | 36 px | `text-4xl font-bold` |
| Titre de section | 24 px | `text-2xl font-bold` |
| Titre de carte | 20 px | `text-xl font-semibold` |
| Corps de texte | 16 px | `text-base font-normal` |
| Boutons et formulaires | 14 px | `text-sm font-medium` |
| Badges et métadonnées | 12 px | `text-xs font-semibold` |

Les tailles des titres sont adaptées aux petits écrans.

### C. Rayons de Courbure & Ombres

- `rounded-lg` (8 px) : boutons et champs de formulaire.
- `rounded-xl` (12 px) : cartes de trajet et conteneurs.
- `rounded-2xl` (16 px) : sections principales et modales.
- `rounded-full` : avatars et badges.
- `shadow-sm` : ombre légère des cartes.
- `hover:shadow-md` : élévation au survol.

### D. Espacements

Le système utilise une grille d'espacement basée sur des multiples de 4 px.

- `gap-2` : 8 px.
- `gap-3` : 12 px.
- `gap-4` : 16 px.
- `gap-6` : 24 px.
- `gap-8` : 32 px.
- `gap-12` : 48 px.

### E. Iconographie

La bibliothèque Lucide Icons est proposée pour garantir une iconographie homogène.

- `car-front` : véhicule et covoiturage.
- `map-pin` : départ et destination.
- `calendar` : date du trajet.
- `clock` : heure de départ.
- `users` : nombre de passagers.
- `shield-check` : conducteur vérifié.
- `search` : recherche.
- `bell` : notifications.
- `layout-dashboard` : administration.

---

## 2. Spécification des Composants d'Interface Réutilisables

### A. Boutons d'Action (Buttons)

#### Bouton primaire

- Usage : rechercher, réserver, confirmer ou créer une demande.
- Classes Tailwind :

```html
inline-flex items-center justify-center gap-2
px-5 py-3 bg-emerald-700 text-white
text-sm font-semibold rounded-lg
hover:bg-emerald-800
focus-visible:ring-2 focus-visible:ring-emerald-600
focus-visible:ring-offset-2 transition
```

#### Bouton secondaire (Outline)

- Usage : consulter les détails, modifier ou revenir.

```html
inline-flex items-center justify-center gap-2
px-5 py-3 border border-slate-300
bg-white text-slate-700 text-sm font-medium
rounded-lg hover:bg-slate-50
focus-visible:ring-2 focus-visible:ring-emerald-600
transition
```

#### Bouton de danger

- Usage : annuler un trajet, refuser une réservation ou suspendre un compte.

```html
px-5 py-3 bg-red-700 text-white
text-sm font-semibold rounded-lg
hover:bg-red-800
focus-visible:ring-2 focus-visible:ring-red-600
transition
```

#### Bouton désactivé

- Usage : action indisponible, formulaire en cours de traitement ou demande déjà acceptée.

```html
bg-slate-200 text-slate-600
cursor-not-allowed opacity-75
```

### B. Badges de Statut

Les badges permettent d'identifier rapidement l'état d'une demande, d'un trajet ou d'une réservation.

| Statut | Fond | Texte |
|---|---|---|
| En attente | `bg-amber-100` | `text-amber-800` |
| Confirmé / Accepté | `bg-emerald-100` | `text-emerald-800` |
| Refusé | `bg-red-100` | `text-red-800` |
| Annulé | `bg-rose-100` | `text-rose-800` |
| Expiré | `bg-slate-100` | `text-slate-700` |
| Terminé | `bg-blue-100` | `text-blue-800` |
| Conducteur vérifié | `bg-emerald-50` | `text-emerald-800` |
| Non vérifié | `bg-amber-100` | `text-amber-800` |
| Compte suspendu | `bg-red-100` | `text-red-800` |

Classes communes :

```html
inline-flex items-center gap-1
px-3 py-1 text-xs font-semibold rounded-full
```

Chaque badge comporte un libellé explicite afin de ne pas transmettre une information uniquement par la couleur.

### C. Champs de Formulaire & Recherche

Les champs sont utilisés pour l'authentification, la recherche, la création des demandes et la gestion des véhicules.

Composants :

- Champ de texte.
- Liste déroulante des villes.
- Sélecteur de date.
- Sélecteur d'heure.
- Champ numérique pour le prix.
- Sélecteur du nombre de places.
- Champ de téléchargement de documents.

Classes Tailwind :

```html
block w-full px-4 py-3
bg-white border border-slate-300
rounded-lg text-sm text-slate-900
placeholder:text-slate-500
focus:outline-none focus:ring-2
focus:ring-emerald-600 transition
```

États des champs :

- Normal : bordure grise.
- Focus : contour émeraude.
- Erreur : bordure rouge et message explicatif.
- Désactivé : fond gris et interaction bloquée.

Chaque champ possède un label visible.

### D. Carte de Trajet (Trip Card)

#### Conteneur

```html
flex flex-col bg-white
border border-slate-200 rounded-xl
p-5 shadow-sm hover:shadow-md transition
```

#### Informations affichées

- Ville de départ et ville de destination.
- Date et heure du trajet.
- Lieu de rendez-vous convenu, selon les autorisations d'accès.
- Prix actuel en dirhams (DH).
- Nombre de places disponibles.
- Nom et avatar du conducteur.
- Badge de vérification du conducteur.
- Bouton « Voir les détails ».

Le prix est mis en évidence avec les classes :

```html
text-2xl font-bold text-emerald-700
```

### E. Carte de Demande de Trajet

Informations affichées :

- Informations utiles du passager.
- Départ et destination.
- Date et heure souhaitées.
- Lieu de rendez-vous proposé.
- Prix proposé.
- Statut de la demande.

Actions disponibles pour le conducteur :

- Accepter.
- Refuser.
- Proposer un autre prix.

Les actions deviennent indisponibles lorsque la demande est confirmée, annulée ou expirée.

### F. Carte de Réservation

Informations affichées :

- Trajet associé.
- Nombre de places réservées.
- Prix applicable.
- Statut de la réservation.
- Date et heure du départ.

Les actions sont affichées selon le rôle et le statut de la réservation.

### G. Modales & Notifications

Les modales permettent de confirmer les actions importantes :

- Annulation d'un trajet.
- Annulation d'une réservation.
- Acceptation d'une contre-proposition.
- Acceptation d'un nouveau tarif.
- Suspension d'un compte.

Classes du conteneur :

```html
bg-white rounded-2xl shadow-xl
p-6 w-full max-w-md
```

Les notifications internes utilisent les couleurs fonctionnelles pour distinguer les confirmations, avertissements et erreurs.

### H. Cartes Statistiques & Tableaux

Les cartes statistiques sont utilisées dans le dashboard administrateur.

```html
bg-white border border-slate-200
rounded-xl p-6 shadow-sm
```

Chaque carte contient :

- Une icône.
- Un libellé.
- Une valeur numérique.
- Un indicateur d'évolution lorsque les données sont disponibles.

Les tableaux permettent de consulter les utilisateurs, véhicules, trajets et réservations.

Ils disposent d'un en-tête clair, de séparateurs discrets, de badges de statut et d'actions adaptées aux autorisations.

---

## 3. Composants de Mise en Page & Navigation

### A. Barre de Navigation (Navbar)

- Fond blanc et bordure inférieure.
- Logo à gauche.
- Liens de navigation au centre.
- Authentification et espace utilisateur à droite.
- Menu hamburger sur mobile.

Classes Tailwind :

```html
sticky top-0 z-50
bg-white/95 backdrop-blur-md
border-b border-slate-200
```

### B. Hero Section

La section principale présente la proposition de valeur de la plateforme.

- Titre : « Voyagez ensemble, dépensez moins. »
- Sous-titre présentant la flexibilité, les économies et la confiance.
- Formulaire de recherche de trajet.
- Bouton de création d'une demande.
- Illustration liée à la mobilité et au covoiturage.

Le fond utilise une couleur claire avec des accents émeraude.

### C. Sidebar des Espaces Utilisateurs

La navigation latérale est adaptée au mode actif.

**Espace passager :**

- Tableau de bord.
- Mes demandes.
- Rechercher un trajet.
- Mes réservations.
- Mon profil.

**Espace conducteur :**

- Tableau de bord.
- Demandes disponibles.
- Mes trajets.
- Réservations reçues.
- Mon véhicule.
- Mon profil.

**Espace administrateur :**

- Tableau de bord.
- Utilisateurs.
- Vérification des conducteurs.
- Véhicules.
- Trajets.
- Réservations.
- Villes.
- Statistiques.

La sidebar utilise le bleu nuit (`bg-slate-900`) avec des textes clairs et un indicateur émeraude pour le lien actif.

### D. Pied de Page (Footer)

- Fond bleu nuit.
- Présentation de la plateforme.
- Liens rapides.
- Informations relatives à la sécurité.
- Mentions légales et politique de confidentialité.
- Copyright.

```html
bg-slate-900 text-slate-300
py-12 border-t border-slate-800
```

### E. Design Responsive

L'interface adopte une approche Mobile First.

| Écran | Breakpoint Tailwind | Disposition |
|---|---|---|
| Smartphone | Par défaut | 1 colonne |
| Tablette | `md` : 768 px | 2 colonnes |
| Ordinateur | `lg` : 1024 px | 3 colonnes |
| Grand écran | `xl` : 1280 px | Conteneur élargi |

Conteneur principal :

```html
max-w-7xl mx-auto px-4 sm:px-6 lg:px-8
```

Grille des cartes :

```html
grid grid-cols-1 md:grid-cols-2
lg:grid-cols-3 gap-6
```

---

## 4. Règles d'Accessibilité (WCAG AA)

- Respecter un contraste minimal de 4,5:1 pour les textes normaux et de 3:1 pour les grands textes.
- Utiliser des indicateurs de focus visibles sur les éléments interactifs.
- Associer chaque champ de formulaire à un label explicite.
- Ajouter un attribut `aria-label` aux boutons composés uniquement d'une icône.
- Ne pas transmettre une information uniquement par la couleur.
- Prévoir des messages d'erreur compréhensibles.
- Garantir la navigation au clavier.
- Prévoir des zones tactiles d'au moins 44 × 44 px pour les actions principales sur mobile.
- Fournir des textes alternatifs pour les images informatives.
- Limiter les animations non essentielles.
- Vérifier les contrastes et l'accessibilité lors de la réalisation de la maquette.

Ce Design System constitue la référence graphique pour les maquettes et les futures interfaces Laravel Blade de la plateforme.