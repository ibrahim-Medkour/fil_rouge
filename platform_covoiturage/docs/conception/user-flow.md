# User Flow : Plateforme de Covoiturage au Maroc

## 1. Objectifs & Acteurs du Flux

### Acteurs Cibles

- **Visiteur :** Découvre la plateforme et accède à l'inscription ou à la connexion.
- **Youssef (Passager) :** Souhaite organiser un déplacement économique, flexible et sécurisé.
- **Amine (Conducteur) :** Souhaite trouver des passagers et partager ses frais de déplacement.
- **Karim (Administrateur) :** Supervise les utilisateurs, les véhicules, les trajets et les réservations.

### Objectifs Majeurs du Parcours

1. Comprendre rapidement la proposition de valeur de la plateforme.
2. Créer un compte unique et accéder aux modes passager et conducteur.
3. Créer une demande de trajet personnalisée.
4. Faciliter la négociation du prix entre passager et conducteur.
5. Rechercher et réserver des places dans un trajet confirmé.
6. Gérer les réservations, les annulations et les changements de tarif.
7. Garantir la vérification des conducteurs et la supervision administrative.

---

## 2. Modélisation Arborescente du Parcours Utilisateur

### 2.1. Parcours général

```mermaid
flowchart TD
    A["Page d'accueil /"] --> B{"Action du visiteur"}
    B --> C["Découvrir la plateforme"]
    B --> D["Rechercher un trajet"]
    B --> E["Inscription / Connexion"]
    D --> F["Résultats de recherche"]
    F --> G["Détails du trajet"]
    G --> E
    E --> H{"Type d'accès"}
    H --> I["Espace utilisateur"]
    H --> J["Espace administrateur"]
    I --> K{"Mode utilisateur"}
    K --> L["Mode passager"]
    K --> M{"Conducteur vérifié ?"}
    M -- Oui --> N["Mode conducteur"]
    M -- Non --> O["Demande d'activation"]
    O --> P["Vérification administrative"]
    P -- Acceptée --> N
    P -- Refusée --> Q["Correction des documents"]
    Q --> O
```

### 2.2. Parcours du passager : création d'une demande

```mermaid
flowchart TD
    A["Espace passager"] --> B["Créer une demande"]
    B --> C["Départ et destination"]
    C --> D["Date, heure et lieu de rendez-vous"]
    D --> E["Calcul du prix indicatif"]
    E --> F["Proposer un prix"]
    F --> G["Publier la demande"]
    G --> H["Demande en attente"]
    H --> I{"Réponse des conducteurs"}
    I -- Acceptation directe --> J["Trajet confirmé"]
    I -- Contre-propositions --> K["Consulter les propositions"]
    I -- Refus individuel --> H
    I -- Aucune réponse avant le départ --> L["Demande expirée"]
    K --> M{"Choix du passager"}
    M -- Accepter une proposition --> J
    M -- Refuser --> H
    J --> N["Prix de référence confirmé"]
    N --> O["Trajet visible par les autres passagers"]
    O --> P["Suivre mon trajet"]
    H -- Annulation --> Q["Demande annulée"]
```

### 2.3. Parcours du passager : recherche et réservation

```mermaid
flowchart TD
    A["Rechercher un trajet"] --> B["Départ, destination et date"]
    B --> C{"Trajets disponibles ?"}
    C -- Non --> D["Aucun résultat"]
    D --> B
    C -- Oui --> E["Liste des trajets confirmés"]
    E --> F["Consulter les détails"]
    F --> G["Choisir le nombre de places"]
    G --> H{"Places suffisantes ?"}
    H -- Non --> E
    H -- Oui --> I["Consulter le tarif"]
    I --> J["Envoyer une réservation"]
    J --> K["Réservation en attente"]
    K --> L{"Décision du conducteur"}
    L -- Refusée --> M["Notification de refus"]
    L -- Acceptée --> N["Réservation confirmée"]
    N --> O["Actualisation des places"]
    O --> P["Actualisation du tarif applicable"]
    P --> Q["Suivre ma réservation"]
```

### 2.4. Parcours du conducteur

```mermaid
flowchart TD
    A["Espace conducteur"] --> B{"Compte vérifié ?"}
    B -- Non --> C["Renseigner le véhicule et les documents"]
    C --> D["Attendre la validation administrative"]
    D -- Acceptée --> E["Accéder au mode conducteur"]
    D -- Refusée --> C
    B -- Oui --> E
    E --> F["Consulter les demandes disponibles"]
    F --> G["Consulter les détails"]
    G --> H{"Décision du conducteur"}
    H -- Refuser --> F
    H -- Accepter --> I{"Demande encore disponible ?"}
    H -- Contre-proposition --> J["Proposer un autre prix"]
    J --> K{"Réponse du passager"}
    K -- Refusée --> F
    K -- Acceptée --> I
    I -- Non --> L["Demande indisponible"]
    L --> F
    I -- Oui --> M["Trajet confirmé"]
    M --> N["Consulter les réservations reçues"]
    N --> O{"Décision"}
    O -- Refuser --> P["Notifier le passager"]
    O -- Accepter --> Q{"Places suffisantes ?"}
    Q -- Non --> R["Acceptation impossible"]
    Q -- Oui --> S["Confirmer la réservation"]
    S --> T["Actualiser les places et le tarif"]
    T --> N
    P --> N
    R --> N
    M --> U["Effectuer le trajet"]
    U --> V["Marquer le trajet comme terminé"]
```

### 2.5. Parcours d'annulation d'une réservation

```mermaid
flowchart TD
    A["Mes réservations"] --> B["Sélectionner une réservation"]
    B --> C["Confirmer l'annulation"]
    C --> D{"Réservation acceptée ?"}
    D -- Non --> E["Annuler sans modifier les places"]
    D -- Oui --> F["Libérer les places"]
    F --> G["Recalculer le tarif applicable"]
    G --> H{"Augmentation du tarif ?"}
    H -- Non --> I["Actualiser le tarif"]
    H -- Oui --> J["Informer les passagers concernés"]
    J --> K{"Décision du passager"}
    K -- Accepter --> L["Maintenir la réservation"]
    K -- Refuser --> M["Annuler sans frais"]
    M --> F
```

### 2.6. Parcours d'annulation par le conducteur

```mermaid
flowchart TD
    A["Mes trajets confirmés"] --> B["Sélectionner un trajet"]
    B --> C["Confirmer l'annulation"]
    C --> D["Annuler le trajet"]
    D --> E["Annuler les réservations associées"]
    E --> F["Notifier les passagers"]
    F --> G{"Départ encore dans le futur ?"}
    G -- Oui --> H["Réactiver la demande originale"]
    H --> I["Demande disponible pour les conducteurs"]
    G -- Non --> J["Demande expirée"]
    I --> K["Conserver l'historique"]
    J --> K
```

### 2.7. Parcours de l'administrateur

```mermaid
flowchart TD
    A["Connexion administrateur"] --> B["Vérification des accès"]
    B --> C["Dashboard administrateur"]
    C --> D["Gestion des utilisateurs"]
    C --> E["Vérification des conducteurs"]
    C --> F["Consultation des véhicules"]
    C --> G["Consultation des trajets"]
    C --> H["Consultation des réservations"]
    C --> I["Consultation des statistiques"]
    C --> J["Gestion des villes"]
    D --> K["Suspendre ou réactiver un compte"]
    E --> L["Consulter les documents"]
    L --> M{"Documents conformes ?"}
    M -- Oui --> N["Activer le mode conducteur"]
    M -- Non --> O["Refuser avec un motif"]
    N --> P["Notifier l'utilisateur"]
    O --> P
```

---

## 3. Description Étape par Étape des Actions & Réponses Système

### Étape 1 : Atterrissage & En-tête de Navigation (Navbar)

- **Point d'entrée :** URL racine du site `/`.
- **Composants visibles :**
  - Logo de la plateforme.
  - Lien « Accueil ».
  - Lien « Rechercher un trajet ».
  - Bouton « Créer une demande ».
  - Boutons « Connexion » et « Inscription ».
- **Comportement Mobile :** Menu de navigation responsive accessible depuis un bouton hamburger.

### Étape 2 : Hero Section & Proposition de Valeur

- **Titre principal :** Voyagez autrement, partagez vos trajets au Maroc.
- **Sous-titre :** Organisez vos déplacements selon vos horaires, votre destination et votre budget.
- **Boutons d'action (CTA) :**
  - Rechercher un trajet.
  - Créer une demande.
- **Éléments de confiance :**
  - Conducteurs vérifiés.
  - Tarification transparente.
  - Réservation simplifiée.

### Étape 3 : Authentification & Sélection du Mode

- L'utilisateur crée un compte ou se connecte.
- Le mode passager est accessible après inscription.
- L'utilisateur peut demander l'activation du mode conducteur.
- Le système vérifie les autorisations avant chaque accès.
- L'administrateur dispose d'un espace distinct.

### Étape 4 : Création & Négociation d'une Demande

- Le passager renseigne :
  - La ville de départ.
  - La ville de destination.
  - La date et l'heure.
  - Le lieu de rendez-vous proposé.
  - Le prix proposé.
- Le système affiche un prix indicatif.
- Le passager publie sa demande.
- Les conducteurs peuvent accepter, refuser ou envoyer une contre-proposition.
- Une seule acceptation valide peut confirmer le trajet.
- Les autres propositions sont fermées après confirmation.
- Le lieu de rendez-vous est convenu entre le passager et le conducteur.

### Étape 5 : Recherche & Filtrage des Trajets

- Le passager renseigne ses critères de recherche.
- Le système affiche uniquement les trajets confirmés, futurs et disposant de places libres.
- Chaque carte de trajet présente :
  - La ville de départ et la destination.
  - La date et l'heure.
  - Le prix actuel.
  - Le nombre de places disponibles.
  - Les informations utiles du conducteur.
  - Un bouton « Voir les détails ».

### Étape 6 : Réservation & Gestion des Places

- Le passager sélectionne une ou plusieurs places.
- Le système vérifie la disponibilité et affiche le tarif applicable.
- La réservation est envoyée au conducteur.
- Les places ne sont décomptées qu'après acceptation.
- Une réservation de groupe est traitée dans son intégralité.
- Le système actualise les places et le tarif applicable.
- Le passager est informé de la décision.

### Étape 7 : Suivi & Annulation

- Le passager consulte ses demandes et ses réservations.
- Le conducteur consulte ses trajets confirmés.
- Chaque utilisateur peut effectuer les annulations autorisées.
- Le système libère les places concernées et recalcule le tarif si nécessaire.
- Une augmentation du tarif nécessite l'accord des passagers concernés.
- Si le conducteur annule avant le départ, la demande originale redevient disponible.
- Les anciennes opérations restent accessibles dans l'historique.

### Étape 8 : Administration & Supervision

- L'administrateur accède à son dashboard.
- Il vérifie les permis de conduire, cartes grises et assurances.
- Il accepte ou refuse les demandes d'activation.
- Il supervise les utilisateurs, véhicules, trajets et réservations.
- Il consulte les statistiques de la plateforme.
- Il ne crée pas de trajet et ne réserve pas de places à la place des utilisateurs.

---

## 4. Gestion des États Limites (Edge Cases)

### État Vide (Empty State)

- Si aucun trajet ne correspond à la recherche, afficher « Aucun trajet disponible ».
- Proposer de modifier les critères ou de créer une demande.
- Si aucune demande n'est disponible, informer le conducteur.

### État Écran Étroit (Mobile State)

- Afficher une carte de trajet par ligne.
- Adapter les formulaires aux écrans mobiles.
- Utiliser un menu de navigation rétractable.
- Conserver les actions principales facilement accessibles.

### État d'Erreur (Error State)

- Afficher un message explicite en cas d'erreur.
- Conserver les informations déjà saisies lorsque cela est possible.
- Proposer de réessayer ou de revenir à l'accueil.

### Acceptations Simultanées (Race Condition)

- Si plusieurs conducteurs acceptent la même demande simultanément, une seule acceptation doit réussir.
- Les autres conducteurs sont informés que la demande n'est plus disponible.
- Le bouton d'acceptation est désactivé après actualisation de l'état.
- Le serveur garantit l'unicité de la confirmation.

### Places Insuffisantes (Overbooking)

- Vérifier la capacité disponible au moment de l'acceptation.
- Refuser toute opération dépassant la capacité du véhicule.
- Garantir la cohérence des données lors des opérations simultanées.

### Demande Expirée

- Une demande non confirmée expire lorsque la date et l'heure de départ sont atteintes.
- Elle disparaît des demandes disponibles.
- Elle reste accessible dans l'historique du passager.

### Conducteur Non Vérifié

- Interdire l'accès aux fonctionnalités du mode conducteur.
- Afficher le statut de vérification.
- Permettre la correction des documents refusés.

### Modification du Tarif

- Informer les passagers concernés.
- Afficher clairement l'ancien et le nouveau montant.
- Permettre l'acceptation ou l'annulation sans frais en cas d'augmentation.

### Accès Non Autorisé

- Bloquer les actions non autorisées côté serveur.
- Protéger les documents et les informations personnelles.
- Rediriger l'utilisateur vers un espace approprié.